---
title: "Cara Mengatur Retrofit dan OkHttpClient untuk Handle Timeout Panjang pada Model Gemini Pro"
date: "2026-12-30"
excerpt: "Pelajari panduan praktis mengatasi kendala teknis saat mengembangkan, mengamankan, atau merilis aplikasi Android berbasis Google AI Studio."
tags: ["Android", "Google AI Studio", "Gemini API", "DevOps"]
---

Model Generative AI seperti **Gemini Pro** dari Google AI Studio menawarkan kemampuan penalaran (*reasoning*) dan analisis *large context window* yang sangat ampuh. Namun, bagi pengembang aplikasi Android, karakteristik model Large Language Model (LLM) ini membawa tantangan tersendiri: **latensi respons yang bervariasi dan cenderung lama**.

Secara *default*, HTTP client populer di Android seperti **OkHttpClient** menetapkan batas waktu (*timeout*) sebesar 10 detik. Jika Gemini Pro membutuhkan waktu 20 hingga 40 detik untuk memproses *prompt* yang kompleks sebelum mengembalikan token pertama, aplikasi Android Anda akan secara otomatis melempar `java.net.SocketTimeoutException`.

Artikel ini akan membahas secara mendalam langkah-langkah mengonfigurasi **Retrofit** dan **OkHttpClient** agar tangguh menangani *request* berdurasi panjang pada model Gemini Pro secara efisien dan stabil.

---

## Memahami Mengapa Timeout Bawaan Tidak Cukup

Sebelum masuk ke kode, penting untuk memahami empat jenis *timeout* yang ada pada OkHttpClient:

1. **`connectTimeout`**: Batas waktu untuk membuat koneksi TCP dengan server (Google AI Studio Gateway).
2. **`writeTimeout`**: Batas waktu untuk mengirimkan *payload* data request (misalnya, teks prompt yang panjang atau gambar *multimodal*).
3. **`readTimeout`**: Batas waktu menunggu tiap paket data/token yang masuk dari server setelah koneksi terhubung.
4. **`callTimeout`**: Batas waktu total untuk menyelesaikan seluruh siklus HTTP request-response.

Untuk model Gemini Pro, parameter paling kritis yang harus ditingkatkan adalah **`readTimeout`** dan **`writeTimeout`**.

---

## Langkah 1: Konfigurasi Dependency Android

Pastikan proyek Android Anda sudah menggunakan versi terbaru dari Retrofit, OkHttp, dan Kotlin Coroutines. Tambahkan ke file `build.gradle.kts` (Module :app):

```kotlin
dependencies {
    // Retrofit & OkHttp
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-gson:2.11.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

    // Kotlin Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.0")
}
```

---

## Langkah 2: Membangun OkHttpClient Kustom dengan Extended Timeout

Langkah berikutnya adalah membuat instance `OkHttpClient` khusus dengan menyesuaikan nilai *timeout* sesuai kebutuhan pemrosesan Gemini Pro. 

Rekomendasi nilai *timeout* untuk Gemini Pro:
* **Connect Timeout**: 30 Detik
* **Read Timeout**: 120 Detik (2 Menit - ideal untuk prompt kompleks / multimodal)
* **Write Timeout**: 60 Detik

```kotlin
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import java.util.concurrent.TimeUnit

object NetworkModule {

    private fun provideLoggingInterceptor(): HttpLoggingInterceptor {
        return HttpLoggingInterceptor().apply {
            level = HttpLoggingInterceptor.Level.BODY
        }
    }

    fun provideOkHttpClient(): OkHttpClient {
        return OkHttpClient.Builder()
            // Mengatur Timeout Khusus Gemini Pro
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(120, TimeUnit.SECONDS) // Mencegah SocketTimeoutException saat AI berpikir
            .writeTimeout(60, TimeUnit.SECONDS) // Mengakomodasi upload prompt/gambar berukuran besar
            .callTimeout(180, TimeUnit.SECONDS) // Batas total durasi eksekusi request
            
            // Interceptor tambahan
            .addInterceptor(provideLoggingInterceptor())
            .retryOnConnectionFailure(true) // Otomatis mencoba kembali jika koneksi terputus tiba-tiba
            .build()
    }
}
```

---

## Langkah 3: Mengintegrasikan OkHttpClient ke Retrofit Instance

Setelah `OkHttpClient` terkonfigurasi dengan benar, hubungkan HTTP client tersebut ke builder Retrofit.

```kotlin
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory

object RetrofitClient {

    private const val BASE_URL = "https://generativelanguage.googleapis.com/"

    val instance: Retrofit by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(NetworkModule.provideOkHttpClient()) // Memasang OkHttpClient kustom
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }
}
```

---

## Langkah 4: Membuat Service Interface dan Error Handling Tangguh

Buat interface Retrofit untuk memanggil endpoint Gemini Pro. Gunakan fitur *suspend function* Kotlin Coroutines agar eksekusi jaringan berjalan secara *asynchronous* tanpa memblokir UI Thread.

```kotlin
import retrofit2.Response
import retrofit2.http.Body
import retrofit2.http.POST
import retrofit2.http.Query

// Model Data sederhana untuk Request & Response (Sesuai skema REST API Gemini)
data class GeminiRequest(val contents: List<Content>)
data class Content(val parts: List<Part>)
data class Part(val text: String)
data class GeminiResponse(val candidates: List<Candidate>?)
data class Candidate(val content: Content?)

interface GeminiApiService {
    @POST("v1beta/models/gemini-1.5-pro:generateContent")
    suspend fun generateContent(
        @Query("key") apiKey: String,
        @Body request: GeminiRequest
    ): Response<GeminiResponse>
}
```

### Penanganan Timeout dan Error di Layer Repository

Agar aplikasi tidak mengalami *crash* saat jaringan benar-benar terputus atau melebihi batas 120 detik, bungkus pemanggilan jaringan menggunakan blok `runCatching` atau `try-catch`:

```kotlin
import java.net.SocketTimeoutException
import java.io.IOException

class GeminiRepository(private val apiService: GeminiApiService) {

    suspend fun askGemini(apiKey: String, promptText: String): Result<String> {
        return runCatching {
            val request = GeminiRequest(
                contents = listOf(Content(parts = listOf(Part(text = promptText))))
            )
            
            val response = apiService.generateContent(apiKey, request)

            if (response.isSuccessful) {
                val reply = response.body()?.candidates?.firstOrNull()?.content?.parts?.firstOrNull()?.text
                reply ?: "Tidak ada respons dari model."
            } else {
                throw Exception("API Error: ${response.code()} - ${response.message()}")
            }
        }.recoverCatching { throwable ->
            when (throwable) {
                is SocketTimeoutException -> throw Exception("Proses membutuhkan waktu terlalu lama. Silakan coba lagi atau persingkat prompt Anda.")
                is IOException -> throw Exception("Gagal terhubung ke jaringan. Periksa koneksi internet Anda.")
                else -> throw Exception(throwable.message ?: "Terjadi kesalahan tidak terduga.")
            }
        }
    }
}
```

---

## Tantangan Nyata: Mengubah Prototype AI Menjadi Aplikasi Ready-Production

Mengonfigurasi *timeout* pada Retrofit dan OkHttpClient memang menyelesaikan masalah teknis awal terkait `SocketTimeoutException`. Namun, mengintegrasikan fitur Google AI Studio ke dalam aplikasi skala produksi (*production-ready*) menyimpan kerumitan yang jauh lebih luas bagi pengembang.

Bagi banyak *developer* atau tim yang baru memasuki ranah *Generative AI Mobile*, tantangan sebenarnya muncul ketika aplikasi mulai diuji oleh pengguna nyata:

1. **Keamanan API Key**: Mengisi *API Key* secara langsung di Android client sangat rentan terhadap *reverse engineering* (decompilation APK). Diperlukan arsitektur *Backend Proxy* atau implementasi *Firebase App Check* / *Secrets Gradle Plugin* yang benar.
2. **Manajemen Streaming Response (SSE)**: Untuk UX yang responsif seperti ChatGPT/Gemini Web, Anda harus mengimplementasikan *Server-Sent Events* (SSE) menggunakan `ResponseBody` streaming atau WebSocket di Retrofit, bukan sekadar *blocking JSON request*.
3. **Arsitektur DevOps & CI/CD**: Membangun *pipeline* otomatisasi pengujian, *securing environment variables*, hingga kepatuhan terhadap aturan privasi data pengguna pada Google Play Store saat memproses data AI.
4. **Optimasi Memory & Threading**: Menangani payload besar (seperti analisis video/gambar pada Gemini Multimodal) tanpa memicu *OutOfMemoryError* (OOM) di perangkat Android kelas spesifikasi menengah ke bawah.

Menyeimbangkan antara kecepatan pengembangan fitur, keamanan sistem, dan performa aplikasi kelas enterprise membutuhkan jam terbang tinggi serta pemahaman mendalam di ranah Android Engineering dan DevOps.

---

## Kesimpulan

Menyesuaikan parameter `readTimeout` dan `writeTimeout` pada `OkHttpClient` hingga 60-120 detik adalah solusi efektif untuk menangani latensi tinggi pada model **Gemini Pro**. Dengan penanganan error `SocketTimeoutException` yang tepat, aplikasi Anda tidak akan *crash* dan tetap memberikan *user feedback* yang informatif.

Pastikan Anda selalu memisahkan modul konfigurasi jaringan dan menerapkan pola arsitektur yang bersih (seperti Clean Architecture / MVVM) agar integrasi API AI di aplikasi Android Anda tetap terstruktur, aman, dan mudah dimaksimalkan di masa depan.