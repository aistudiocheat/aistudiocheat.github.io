---
title: "Cara Mengatur Retrofit dan OkHttpClient untuk Handle Timeout Panjang pada Model Gemini Pro"
date: "2026-12-22"
excerpt: "Pelajari panduan praktis mengatasi kendala teknis saat mengembangkan, mengamankan, atau merilis aplikasi Android berbasis Google AI Studio."
tags: ["Android", "Google AI Studio", "Gemini API", "DevOps"]
---

Mengintegrasikan *Large Language Model* (LLM) seperti **Gemini Pro** ke dalam aplikasi Android menggunakan REST API memberikan tantangan tersendiri bagi pengembang. Berbeda dengan API RESTful konvensional yang merespons dalam hitungan milidetik, model AI sering kali membutuhkan waktu pemrosesan (*inference time*) yang jauh lebih lama—terutama saat memproses *prompt* kompleks, dokumen panjang, atau generasi konten berbasis multimodal.

Secara *default*, HTTP client di Android seperti **OkHttpClient** memiliki durasi *timeout* yang cukup ketat (biasanya 10 detik). Jika tidak disesuaikan, aplikasi Android Anda akan sering mengalami kendala `java.net.SocketTimeoutException` saat menunggu respons dari API Gemini.

Dalam artikel ini, kita akan membahas panduan komprehensif untuk mengonfigurasi **Retrofit** dan **OkHttpClient** agar mampu menangani *latency* tinggi dan *timeout* panjang dari model Gemini Pro secara efisien dan stabil.

---

## 1. Menambahkan Dependensi yang Dibutuhkan

Pastikan proyek Android Anda sudah dikonfigurasi dengan dependensi Retrofit dan OkHttp versi terbaru pada berkas `build.gradle.kts` (Module :app):

```kotlin
dependencies {
    // Retrofit untuk Networking
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-gson:2.11.0")

    // OkHttp & Logging Interceptor
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

    // Kotlin Coroutines (Rekomendasi untuk asynchronous calls)
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.0")
}
```

---

## 2. Mengonfigurasi OkHttpClient dengan Custom Timeout

Kunci utama penanganan *latency* Gemini Pro berada pada pembentukan instance `OkHttpClient`. Ada empat parameter *timeout* utama yang perlu diatur:

1. **`connectTimeout`**: Waktu maksimum untuk membangun koneksi TCP awal dengan server Google.
2. **`readTimeout`**: Waktu maksimum jeda antarpaket data saat membaca respons dari server (sangat krusial untuk pemrosesan AI).
3. **`writeTimeout`**: Waktu maksimum untuk mengirim data *payload* permintaan (*request body*) ke server.
4. **`callTimeout`**: Batas waktu total untuk seluruh siklus *HTTP call* (termasuk DNS lookup, koneksi, *write*, dan *read*).

Berikut adalah konfigurasi `OkHttpClient` yang dioptimalkan untuk Gemini Pro:

```kotlin
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import java.util.concurrent.TimeUnit

object NetworkModule {

    fun provideOkHttpClient(): OkHttpClient {
        // Interceptor untuk memantau request & response di Logcat (opsional untuk debugging)
        val loggingInterceptor = HttpLoggingInterceptor().apply {
            level = HttpLoggingInterceptor.Level.BODY
        }

        return OkHttpClient.Builder()
            // Mengatur waktu koneksi awal (30 detik)
            .connectTimeout(30, TimeUnit.SECONDS)
            
            // Waktu baca ditingkatkan hingga 120 detik (2 menit) untuk akomodasi LLM
            .readTimeout(120, TimeUnit.SECONDS)
            
            // Waktu tulis data (misal: mengunggah gambar/file ke Gemini Pro Vision)
            .writeTimeout(60, TimeUnit.SECONDS)
            
            // Batas waktu total satu siklus HTTP request lengkap
            .callTimeout(180, TimeUnit.SECONDS)
            
            .addInterceptor(loggingInterceptor)
            .retryOnConnectionFailure(true) // Otomatis mencoba ulang jika koneksi terputus tiba-tiba
            .build()
    }
}
```

---

## 3. Menghubungkan OkHttpClient ke Retrofit Builder

Setelah `OkHttpClient` disiapkan, Anda dapat menyuntikkannya ke dalam instance `Retrofit`.

```kotlin
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory

object RetrofitClient {
    private const val BASE_URL = "https://generativelanguage.googleapis.com/"

    val instance: Retrofit by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            // Menggunakan OkHttpClient yang sudah dikonfigurasi timeout-nya
            .client(NetworkModule.provideOkHttpClient())
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }
}
```

---

## 4. Mendefinisikan Interface API Gemini Pro

Buat interface Retrofit untuk memanggil endpoint generasi konten dari Gemini API. Gunakan *suspend function* agar kompatibel dengan Kotlin Coroutines.

```kotlin
import retrofit2.Response
import retrofit2.http.Body
import retrofit2.http.POST
import retrofit2.http.Query

// Model Request & Response Sederhana
data class GeminiRequest(val contents: List<Content>)
data class Content(val parts: List<Part>)
data class Part(val text: String)

data class GeminiResponse(val candidates: List<Candidate>?)
data class Candidate(val content: Content?)

interface GeminiApiService {
    @POST("v1beta/models/gemini-pro:generateContent")
    suspend fun generateContent(
        @Query("key") apiKey: String,
        @Body request: GeminiRequest
    ): Response<GeminiResponse>
}
```

---

## 5. Mengimplementasikan Safe API Call dan Handling Exception

Saat melakukan *network call* dengan *timeout* panjang, sangat penting untuk menangani `SocketTimeoutException` dan `UnknownHostException` secara elegan di tingkat antarmuka pengguna (UI).

```kotlin
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.net.SocketTimeoutException
import java.net.UnknownHostException

class GeminiRepository(private val apiService: GeminiApiService) {

    suspend fun askGemini(apiKey: String, promptText: String): Result<String> {
        return withContext(Dispatchers.IO) {
            try {
                val request = GeminiRequest(
                    contents = listOf(Content(parts = listOf(Part(text = promptText))))
                )
                
                val response = apiService.generateContent(apiKey, request)

                if (response.isSuccessful) {
                    val resultText = response.body()
                        ?.candidates?.firstOrNull()
                        ?.content?.parts?.firstOrNull()?.text
                    
                    if (resultText != null) {
                        Result.success(resultText)
                    } else {
                        Result.failure(Exception("Respons kosong dari model."))
                    }
                } else {
                    Result.failure(Exception("Error Code: ${response.code()} - ${response.message()}"))
                }
            } catch (e: SocketTimeoutException) {
                // Menangani kondisi jika durasi pemrosesan melebihi batas waktu yang ditentukan
                Result.failure(Exception("Waktu tunggu habis. Pemrosesan prompt membutuhkan waktu terlalu lama. Silakan coba lagi."))
            } catch (e: UnknownHostException) {
                Result.failure(Exception("Tidak ada koneksi internet. Periksa jaringan Anda."))
            } catch (e: Exception) {
                Result.failure(e)
            }
        }
    }
}
```

---

## Akselerasi Proyek AI Android Anda ke Tingkat Produksi

Mengatur *timeout* pada Retrofit dan OkHttpClient adalah salah satu langkah teknis penting ketika Anda mulai mengintegrasikan kemampuan AI ke dalam aplikasi Android. Namun, perjalanan dari sebatas membuat *prototype* sederhana di **Google AI Studio** hingga berhasil merilis aplikasi berbasis AI yang **siap pakai di lingkungan produksi (production-ready)** membutuhkan perhatian ekstra pada detail arsitektur dan aspek keamanan.

Bagi pengembang pemula maupun tim yang belum terbiasa dengan ekosistem integrasi AI lanjutan, proses ini sering kali menjadi rumit dan membingungkan. Berbagai kendala teknis dapat memperlambat rilis aplikasi Anda, seperti:

* **Penyimpanan API Key yang Aman:** Menghindari kebocoran *API Key* Google AI Studio dari *decompilation* APK menggunakan teknik pengamanan NDK/C++ atau arsitektur *Backend-for-Frontend* (BFF).
* **Streaming Response (SSE):** Mengimplementasikan fitur *Server-Sent Events* agar teks balasan dari Gemini muncul bertahap kata demi kata (seperti ChatGPT) tanpa harus menunggu seluruh respons selesai.
* **Manajemen Token & Cost Control:** Membatasi ukuran *prompt* dan mengelola cache agar pemakaian biaya API tidak membengkak.
* **Integrasi DevOps & CI/CD Pipeline:** Menyiapkan pengujian otomatis (*automated testing*), pengujian kinerja jaringan (*network resilience test*), serta pengiriman aplikasi secara aman melalui pipeline DevOps yang terstruktur.

Jika kendala teknis pada pengamanan API, optimasi jaringan, dan arsitektur produk terasa terlalu kompleks untuk ditangani sendiri, berkolaborasi dengan ahli Android DevOps dan Software Engineer yang berpengalaman dapat menjadi jalan pintas terbaik untuk memastikan aplikasi Anda aman, responsif, dan siap bersaing di pasar.

---

## Kesimpulan

Mengonfigurasi `OkHttpClient` dengan nilai `readTimeout` dan `callTimeout` yang lebih panjang (misalnya 120 hingga 180 detik) adalah langkah wajib saat membangun aplikasi Android yang terhubung dengan **Gemini Pro**. Pastikan Anda selalu mengombinasikan konfigurasi koneksi ini dengan *exception handling* yang baik untuk menjaga kenyamanan pengguna (*user experience*) saat jaringan lambat atau saat model sedang memproses data dalam jumlah besar.