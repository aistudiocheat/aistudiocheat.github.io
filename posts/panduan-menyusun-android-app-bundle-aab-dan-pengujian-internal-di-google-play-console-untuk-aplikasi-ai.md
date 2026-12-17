---
title: "Panduan Menyusun Android App Bundle (AAB) dan Pengujian Internal di Google Play Console untuk Aplikasi AI"
date: "2026-12-17"
excerpt: "Pelajari panduan praktis mengatasi kendala teknis saat mengembangkan, mengamankan, atau merilis aplikasi Android berbasis Google AI Studio."
tags: ["Android", "Google AI Studio", "Gemini API", "DevOps"]
---

Integrasi kecerdasan buatan (AI) seperti Gemini API melalui Google AI Studio ke dalam aplikasi Android membuka peluang inovasi yang sangat luas. Namun, mengubah prototipe aplikasi AI menjadi produk siap rilis di Google Play Store memerlukan pemahaman mendalam tentang pipeline *DevOps Android*. 

Proses ini tidak sekadar menekan tombol *Build*. Anda harus mengamankan kunci API (*API Key*), mengoptimalkan ukuran biner menggunakan format **Android App Bundle (AAB)**, mengonfigurasi aturan *obfuscation* (R8/Proguard), hingga mendistribusikannya secara aman melalui jalur **Pengujian Internal (Internal Testing)** di Google Play Console.

Artikel ini menyajikan panduan langkah demi langkah yang praktis dan solutif untuk membawa aplikasi AI Android Anda dari lingkungan pengembang ke tangan penguji tanpa mengorbankan keamanan atau performa.

---

## Langkah 1: Pengamanan Gemini API Key dan Konfigurasi Project

Salah satu kesalahan paling fatal dalam pengembangan aplikasi AI adalah melakukan *hardcode* API key di dalam kode sumber. Saat biner didekompilasi, API key dapat terekspos dan disalahgunakan oleh pihak yang tidak bertanggung jawab.

### Menggunakan Secrets Gradle Plugin
Pendekatan standar industri adalah menyimpan API key di file `local.properties` dan membacanya menggunakan **Secrets Gradle Plugin for Android**.

1. Tambahkan dependensi plugin pada file `build.gradle.kts` (Root Project):

```kotlin
plugins {
    id("com.google.android.libraries.mapsplatform.secrets-gradle-plugin") version "2.0.1" apply false
}
```

2. Terapkan plugin pada file `build.gradle.kts` (Module `:app`):

```kotlin
plugins {
    id("com.android.application")
    id("kotlin-android")
    id("com.google.android.libraries.mapsplatform.secrets-gradle-plugin")
}

android {
    namespace = "com.example.aiandroidapp"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.aiandroidapp"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }
}
```

3. Simpan API Key Anda di file `local.properties`:

```properties
GEMINI_API_KEY=AIzaSyYourSecretGeminiApiKeyHere12345
```

4. Akses API key di dalam kode Kotlin secara aman:

```kotlin
import com.google.ai.client.generativeai.GenerativeModel

class AIService {
    private val apiKey = BuildConfig.GEMINI_API_KEY
    
    private val generativeModel = GenerativeModel(
        modelName = "gemini-1.5-flash",
        apiKey = apiKey
    )

    suspend fun generateContent(prompt: String): String? {
        val response = generativeModel.generateContent(prompt)
        return response.text
    }
}
```

---

## Langkah 2: Konfigurasi ProGuard / R8 untuk SDK Google AI

Aplikasi AI sering kali mengandalkan pustaka serialisasi JSON (seperti `kotlinx.serialization` atau `Gson`) dan *networking library* (seperti `Retrofit` atau `Ktor`). Ketika Anda membuat rilis produksi, **R8 Shrinker** dapat merusak proses de-serialisasi data respons AI jika aturan ProGuard tidak dikonfigurasi dengan benar.

Tambahkan aturan berikut pada file `app/proguard-rules.pro`:

```proguard
# Menjaga Data Transfer Object (DTO) untuk AI Response
-keepattributes Signature
-keepattributes *Annotation*
-keepattributes EnclosingMethod

# Menjaga SDK Google AI & Client Networking
-keep class com.google.ai.client.generativeai.** { *; }
-keepclassmembers class * {
    @com.google.gson.annotations.SerializedName <fields>;
}

# Jika menggunakan kotlinx.serialization
-keepclassmembers class * {
    *** Companion;
}
-keepclasseswithmembers class * {
    kotlinx.serialization.KSerializer serializer();
}
```

---

## Langkah 3: Generate Signed Android App Bundle (AAB)

Google Play Store mewajibkan penggunaan format `.aab` alih-alih `.apk`. Format ini memungkinkan *Dynamic Delivery*, di mana Google Play menyajikan biner yang sudah dioptimalkan sesuai dengan arsitektur perangkat pengguna (ARM64, x86, dsb.).

### 1. Membuat Keystore Penandatanganan (Signing Key)
Jalankan perintah berikut di terminal Anda untuk membuat *keystore* produksi:

```bash
keytool -genkey -v -keystore release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-ai-app-alias
```

### 2. Mengonfigurasi Signing Configurations di Gradle
Edit file `app/build.gradle.kts` untuk membaca *keystore* secara otomatis saat proses *build*:

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file("release-key.jks")
            storePassword = System.getenv("KEYSTORE_PASSWORD") ?: "PasswordKeystoreAnda"
            keyAlias = "my-ai-app-alias"
            keyPassword = System.getenv("KEY_PASSWORD") ?: "PasswordKeyAnda"
        }
    }

    buildTypes {
        getByName("release") {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

### 3. Membangun Bundle (AAB)
Jalankan perintah Gradle melalui terminal:

```bash
./gradlew bundleRelease
```

File AAB siap pakai akan berada pada direktori:
`app/build/outputs/bundle/release/app-release.aab`

---

## Langkah 4: Menyiapkan Track Pengujian Internal (Internal Testing)

Track **Internal Testing** di Google Play Console adalah cara tercepat untuk mendistribusikan aplikasi kepada tim QA atau penguji internal (hingga 100 pengguna) tanpa melalui proses peninjauan (review) aplikasi yang ketat dari Google.

### Langkah Rilis di Google Play Console:
1. Masuk ke **[Google Play Console](https://play.google.com/console)**.
2. Pilih aplikasi Anda (atau buat aplikasi baru jika belum ada).
3. Pada menu navigasi sebelah kiri, buka bagian **Testing** > **Internal testing**.
4. Klik tab **Testers** dan buat *Email List* (Daftar Penguji Internal). Masukkan alamat email Google para penguji.
5. Pindah ke tab **Releases**, lalu klik **Create new release**.
6. Unggah file `app-release.aab` yang telah Anda *build* pada Langkah 3.
7. Isi nama rilis (*Release name*) dan catatan rilis (*Release notes*), misalnya: `"Versi 1.0.0-alpha - Pengujian integrasi Gemini API"`.
8. Klik **Save**, kemudian klik **Review release**, dan akhiri dengan **Start rollout to Internal testing**.

---

## Langkah 5: Sinkronisasi SHA-256 Fingerprint di Google Cloud Console

Sering kali aplikasi AI yang berfungsi dengan baik di emulator lokal mendadak mengalami *error* HTTP 403 (Forbidden) atau kegagalan otentikasi saat diuji melalui Google Play Console. Hal ini terjadi karena **Play App Signing** mengganti sertifikat penandatanganan aplikasi Anda dengan sertifikat milik Google.

### Solusi Identifikasi SHA-256:
1. Buka **Google Play Console** > **Setup** > **App Integrity**.
2. Cari bagian **App signing key certificate**.
3. Salin **SHA-256 fingerprint** yang tertera di sana.

```text
Contoh SHA-256: 
AA:BB:CC:DD:11:22:33:44:55:66:77:88:99:00:AA:BB:CC:DD:EE:FF:11:22:33:44:55:66:77:88:99:00:AA:BB
```

4. Buka **Google Cloud Console** > **APIs & Services** > **Credentials**.
5. Pilih *API Key* yang Anda gunakan untuk Google AI Studio / Gemini API.
6. Pada bagian **Application restrictions**, pilih **Android apps**.
7. Masukkan *Package Name* aplikasi Anda beserta **SHA-256 fingerprint** dari Google Play Console tadi.
8. Simpan perubahan.

---

## Kenyataan Teknis: Dari Prototipe AI Studio ke Produksi

Membangun demonstrasi aplikasi AI di lingkungan Google AI Studio atau ruang eksperimen lokal mungkin hanya membutuhkan waktu beberapa jam. Namun, mentransformasikannya menjadi aplikasi Android tingkat produksi adalah urusan teknis yang jauh berbeda.

Bagi banyak pengembang atau pengusaha yang baru memasuki ekosistem Android DevOps, alur kerja ini kerap mendatangkan tantangan rumit:
- Menangani konflik *library* native (NDK) saat mengintegrasikan model AI *on-device*.
- Menyelaraskan enkripsi *keystore*, aturan ProGuard/R8 agar kode tidak *crash* saat di-*shrink*.
- Mengonfigurasi arsitektur jaringan yang andal terhadap *latency* respon model LLM.
- Mengelola enkapsulasi API Key dan sinkronisasi Play Integrity agar terhindar dari pembajakan kuota API.

Kesalahan kecil pada konfigurasi Gradle atau *App Signing* dapat berakibat pada kegagalan *build*, kecacatan fungsi saat dijalankan pengguna, hingga potensi kebocoran anggaran API yang besar.

---

## Kesimpulan

Menyusun Android App Bundle (AAB) yang teroptimasi dan mendistribusikannya melalui Pengujian Internal Google Play Console adalah fondasi krusial bagi keberhasilan aplikasi AI Anda. Dengan menerapkan pengamanan API key yang ketat, aturan obfuscation yang tepat, dan sinkronisasi SHA-256 pada Play Integrity, Anda menjamin bahwa aplikasi tidak hanya canggih secara fitur, tetapi juga stabil, aman, dan siap bersaing di pasar global.