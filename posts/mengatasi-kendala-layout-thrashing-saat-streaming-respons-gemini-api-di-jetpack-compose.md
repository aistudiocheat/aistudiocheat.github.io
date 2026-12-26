---
title: "Mengatasi Kendala Layout Thrashing saat Streaming Respons Gemini API di Jetpack Compose"
date: "2026-12-26"
excerpt: "Pelajari panduan praktis mengatasi kendala teknis saat mengembangkan, mengamankan, atau merilis aplikasi Android berbasis Google AI Studio."
tags: ["Android", "Google AI Studio", "Gemini API", "DevOps"]
---

Fitur *real-time text streaming* dari Gemini API memberikan pengalaman pengguna (UX) yang sangat responsif, mirip seperti melihat seseorang mengetik pesan secara langsung. Namun, dalam ekosistem **Jetpack Compose**, mengalirkan *token* teks dari server dengan frekuensi sangat tinggi (bisa puluhan hingga ratusan kali per detik) sering kali memicu masalah performa serius yang dikenal sebagai **Layout Thrashing** atau *Recomposition Overhead*.

Artikel ini akan mengupas secara mendalam mengapa masalah ini terjadi di Jetpack Compose dan bagaimana langkah teknis untuk mengoptimalkannya agar antarmuka aplikasi Anda tetap mulus di 60/120 FPS.

---

## Memahami Masalah: Mengapa Streaming Memicu Layout Thrashing?

Di Jetpack Compose, UI bersifat deklaratif dan merespons perubahan *state*. Ketika Anda menerima *stream* dari Gemini API via `generateContentStream()`, setiap *chunk* teks yang masuk umumnya langsung di-emit ke UI *State*.

```
Gemini API Stream ──> State Update (tiap ~10ms) ──> Recomposition ──> Relayout ──> Redraw
```

Jika *State* diperbarui setiap 10-20 milidetik:
1. **Rekomposisi Berlebihan:** Komponen `Text` atau `MarkdownText` dipaksa melakukan rekomposisi berulang kali dalam waktu yang sangat singkat.
2. **Layout Phase Re-measurement:** Setiap kali teks bertambah, sistem harus mengukur ulang dimensi (`height` dan `width`) dari elemen teks serta container induknya (seperti `LazyColumn`).
3. **Dropped Frames (Jank):** Beban kerja Main Thread membengkak, menyebabkan animasi tersendat dan responsivitas aplikasi menurun drastis.

---

## Solusi Step-by-Step: Mengoptimalkan Streaming Gemini API

Untuk mengatasi masalah ini, kita perlu menerapkan strategi **Throttling/Buffering pada Kotlin Flow** dan **Isolation of Recomposition** pada Jetpack Compose.

### Langkah 1: Menerapkan Buffer dan Throttling pada Flow di ViewModel

Langkah pertama adalah mencegah *State* di-update pada setiap *token* yang masuk. Kita dapat mengelompokkan (*chunking*) update teks berdasarkan interval waktu tertentu (misalnya setiap 50-100 milidetik).

Berikut adalah implementasi pada `ViewModel`:

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.google.ai.client.generativeai.GenerativeModel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.sample
import kotlinx.coroutines.launch

class ChatViewModel(
    private val generativeModel: GenerativeModel
) : ViewModel() {

    private val _uiState = MutableStateFlow<String>("")
    val uiState: StateFlow<String> = _uiState.asStateFlow()

    fun streamResponse(prompt: String) {
        viewModelScope.launch {
            val stringBuilder = StringBuilder()
            
            generativeModel.generateContentStream(prompt)
                .collect { response ->
                    response.text?.let { chunk ->
                        stringBuilder.append(chunk)
                        // Update state sementara dalam akumulator internal
                        _uiState.value = stringBuilder.toString()
                    }
                }
        }
    }
}
```

> **Optimasi:** Untuk mencegah *re-render* berlebihan, gunakan operator `sample()` dari Kotlin Flow atau buat custom buffer jika ingin membatasi frekuensi emit ke UI layer maksimal 16ms-50ms sekali.

```kotlin
// Menggunakan sample() untuk membatasi UI update setiap 50 milidetik
fun streamResponseOptimized(prompt: String) {
    viewModelScope.launch {
        val stringBuilder = StringBuilder()
        
        generativeModel.generateContentStream(prompt)
            .sample(50) // Hanya memancarkan nilai terbaru setiap 50ms
            .collect { response ->
                response.text?.let { chunk ->
                    stringBuilder.append(chunk)
                    _uiState.value = stringBuilder.toString()
                }
            }
    }
}
```

---

### Langkah 2: Mengisolasi Scoping Rekomposisi di Jetpack Compose

Hindari membaca *stream state* di level paling atas (root composable). Bacalah *state* sespesifik mungkin di dalam *child composable* yang benar-benar membutuhkan teks tersebut.

#### Pendekatan yang Salah (Memicu Recomposition Seluruh Layar):

```kotlin
@Composable
fun ScreenWrong(viewModel: ChatViewModel = viewModel()) {
    // Membaca state di sini akan merekomposisi SELURUH ScreenWrong setiap kali teks bertambah
    val text by viewModel.uiState.collectAsState() 

    Column(modifier = Modifier.fillMaxSize()) {
        HeaderComponent() // Ikut ter-rekomposisi secara tidak perlu!
        Text(text = text)
    }
}
```

#### Pendekatan yang Benar (Isolasi State):

```kotlin
@Composable
fun ScreenCorrect(viewModel: ChatViewModel = viewModel()) {
    Column(modifier = Modifier.fillMaxSize()) {
        HeaderComponent() // Aman dari rekomposisi
        
        // Komponen teks diisolasi
        StreamingTextContent(
            textFlow = viewModel.uiState
        )
    }
}

@Composable
fun StreamingTextContent(textFlow: StateFlow<String>) {
    val text by textFlow.collectAsState()
    
    // Hanya komponen ini yang di-recompose saat stream masuk
    Text(
        text = text,
        style = MaterialTheme.typography.bodyLarge,
        modifier = Modifier.padding(16.dp)
    )
}
```

---

### Langkah 3: Mengoptimalkan LazyColumn dan Auto-Scroll

Jika Anda menggunakan `LazyColumn` untuk tampilan pesan *chat*, melakukan *auto-scroll* ke bagian paling bawah setiap kali *token* baru tiba dapat menghancurkan performa UI.

Gunakan strategi `DerivedStateOf` atau `rememberLazyListState` yang dikombinasikan dengan deteksi posisi scroll pengguna:

```kotlin
@Composable
fun ChatMessageList(
    messages: List<Message>,
    isStreaming: Boolean,
    modifier: Modifier = Modifier
) {
    val listState = rememberLazyListState()
    
    // Auto-scroll halus hanya ketika elemen baru muncul atau user berada di bawah
    LaunchedEffect(messages.lastOrNull()?.content?.length) {
        if (isStreaming && !listState.isScrollInProgress) {
            val lastIndex = messages.size - 1
            if (lastIndex >= 0) {
                listState.scrollToItem(lastIndex)
            }
        }
    }

    LazyColumn(
        state = listState,
        modifier = modifier
    ) {
        items(
            items = messages,
            key = { message -> message.id } // Wajib menggunakan stable key!
        ) { message ->
            MessageBubble(message = message)
        }
    }
}
```

---

## Dari Prototype ke Production: Tantangan yang Sering Diabaikan

Mengoptimalkan baris kode Jetpack Compose dan menangani *layout thrashing* saat streaming Gemini API hanyalah satu bagian kecil dari siklus pengembangan aplikasi berstandar industri. 

Bagi pengembang individual maupun tim yang baru pertama kali membawa proyek dari **Google AI Studio ke tahap Produksi**, proses ini sering kali menjadi sangat rumit dan membingungkan:

1. **Pengamanan API Key yang Kompleks:** Menyiapkan arsitektur backend perantara (Reverse Proxy) atau mengamankan API key di level Android Native (NDK/Secrets Gradle Plugin) agar tidak mudah di-*decompile* atau disalahgunakan pihak tak bertanggung jawab.
2. **Skalabilitas & DevOps Infrastructure:** Mengatur pipeline CI/CD yang stabil untuk pengujian otomatis, build variant, hingga penanganan *rate limiting* dan *fallback models* saat kuota Gemini API mencapai batasnya.
3. **Optimasi Performa Komprehensif:** Mengintegrasikan *Baseline Profiles* dan *R8/ProGuard* agar performa aplikasi berbasis Jetpack Compose tetap secepat kode native C++.

Mengonfigurasi seluruh aspek teknis ini secara mandiri membutuhkan waktu, trial-and-error, serta pemahaman DevOps Android tingkat lanjut. Jika tidak ditangani secara benar sejak awal, aplikasi berbasis Gemini API yang dirilis rentan mengalami masalah keamanan, biaya API yang membengkak, hingga ulasan buruk dari pengguna di Play Store karena aplikasi yang lambat.

---

## Kesimpulan

Layout Thrashing saat streaming Gemini API terjadi akibat frekuensi pembaruan *state* yang terlalu rapat dengan siklus render UI Compose. Dengan mengimplementasikan **flow buffering/sampling**, **isolasi rekomposisi**, serta **scroll behavior yang tepat**, aplikasi Android Anda dapat menampilkan balasan AI dengan sangat mulus tanpa mengorbankan *frame rate*.

Pastikan Anda juga memperhatikan arsitektur keseluruhan aplikasi saat beralih dari sekadar *prototype* di Google AI Studio menuju sistem aplikasi Android berstandar produksi yang aman dan terintegrasi dengan baik.