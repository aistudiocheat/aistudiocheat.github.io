---
title: "Panduan Menyusun Android App Bundle (AAB) dan Pengujian Internal di Google Play Console untuk Aplikasi AI"
date: "2026-12-25"
excerpt: "Pelajari panduan praktis mengatasi kendala teknis saat mengembangkan, mengamankan, atau merilis aplikasi Android berbasis Google AI Studio."
tags: ["Android", "Google AI Studio", "Gemini API", "DevOps"]
---

Perkembangan teknologi kecerdasan buatan (*Artificial Intelligence*) yang begitu pesat memicu pesatnya integrasi model AI ke dalam aplikasi *mobile*. Menggunakan **Google AI Studio** dan **Gemini API**, pengembang dapat memuat kemampuan pemrosesan bahasa alami (NLP), analisis visi, hingga *code generation* langsung di genggaman pengguna.

Namun, mengubah prototipe aplikasi AI yang berfungsi di *emulator* menjadi produk yang siap didistribusikan melalui Google Play Store memerlukan perlakuan DevOps Android yang presisi. Anda harus memastikan **API Key tersimpan aman**, ukuran aplikasi efisien melalui format **Android App Bundle (AAB)**, serta melakukan **Pengujian Internal (Internal Testing)** untuk memvalidasi performa *real-time*.

Artikel ini menyajikan panduan langkah demi langkah yang aman, terstruktur, dan teknis untuk menyiapkan aplikasi Android berbasis AI hingga siap diuji secara internal.

---

## Langkah 1: Mengamankan API Key Google AI Studio di Android

Kesalahan paling umum yang sering dilakukan pengembang pemula adalah menaruh *API Key* Gemini secara langsung (*hardcode*) di dalam kode Kotlin/Java. Tindakan ini sangat berbahaya karena kode dapat di-*decompile* menggunakan *reverse-engineering tools*.

Gunakan **Secrets Gradle Plugin for Android** untuk menyembunyikan kredensial API.

### 1. Tambahkan Plugin pada `build.gradle.kts` (Project Level)
```kotlin
// build.gradle.kts (Project)
plugins {
    id("com.google.android.libraries.mapsplatform.secrets-gradle-plugin") version "2.0.1" apply false
}
```

### 2. Terapkan Plugin pada `build.gradle.kts` (App Level)
```kotlin
// build.gradle.kts (Module: app)
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.android.libraries.mapsplatform.secrets-gradle-plugin")
}

android {
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.ai.app"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }
    
    buildFeatures {
        buildConfig = true
    }
}
```

### 3. Simpan Kredensial di `local.properties`
Tambahkan kunci Gemini API Anda ke dalam berkas `local.properties` yang berada di akar proyek (file ini otomatis diabaikan oleh Git):

```properties
GEMINI_API_KEY=AIzaSyYourActualSecureApiKeyFromGoogleAIStudio
```

### 4. Panggil API Key di dalam Kode Kotlin
Secara otomatis, plugin akan meregenerasi atribut tersebut ke dalam kelas `BuildConfig`:

```kotlin
import com.google.ai.client.generativeai.GenerativeModel

class AIService {
    private val apiKey = BuildConfig.GEMINI_API_KEY
    
    private val generativeModel = GenerativeModel(
        modelName = "gemini-1.5-flash",
        apiKey = apiKey
    )

    suspend fun generateResponse(prompt: String): String? {
        val response = generativeModel.generateContent(prompt)
        return response.text
    }
}
```

---

## Langkah 2: Optimasi ProGuard / R8 untuk SDK AI

Saat membuat rilis produksi, *compiler* R8 akan mengecilkan dan mengacak (*obfuscate*) kode. SDK AI seperti Google Gen AI Client atau HTTP Client (Retrofit/OkHttp) kerap mengalami *crash* akibat *parsing JSON/serialization* yang terganggu oleh pengacakan kode.

Tambahkan aturan ProGuard berikut pada file `app/proguard-rules.pro`:

```proguard
# Menjaga Data Class Serialization untuk Gemini AI SDK
-keepclassmembers class * {
    @com.google.gson.annotations.SerializedName <fields>;
}

# Menjaga model serialisasi KotlinX jika digunakan
-keepattributes *Annotation*, Signature, InnerClasses, EnclosingMethod
-keepclassmembers class * implements kotlinx.serialization.KSerializer {
    *** INSTANCE;
}

# Mencegah pengacakan kelas model internal Google AI
-keep class com.google.ai.client.generativeai.** { *; }
```

---

## Langkah 3: Membangun Signed Android App Bundle (AAB)

Google Play Store mewajibkan format **.aab** alih-alih **.apk**. AAB memungkinkan *Dynamic Delivery*, di mana Google Play men-generate APK yang dioptimalkan sesuai dengan arsitektur CPU dan resolusi layar perangkat pengguna.

### 1. Membuat Release Keystore
Buka terminal di Android Studio dan jalankan perintah berikut untuk membuat *keystore* digital:

```bash
keytool -genkey -v -keystore release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-ai-app-key
```

### 2. Mengonfigurasi Sign-in di `build.gradle.kts` (App Level)
```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file("release-key.jks")
            storePassword = System.getenv("KEYSTORE_PASSWORD") ?: "PasswordKeystoreAnda"
            keyAlias = "my-ai-app-key"
            keyPassword = System.getenv("KEY_PASSWORD") ?: "PasswordKeyAnda"
        }
    }

    buildTypes {
        release {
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

### 3. Kompilasi File AAB
Jalankan perintah Gradle berikut via terminal:

```bash
./gradlew bundleRelease
```

File AAB siap diunggah akan berada pada lokasi:
`app/build/outputs/bundle/release/app-release.aab`

---

## Langkah 4: Mengonfigurasi Pengujian Internal di Google Play Console

Pengujian Internal (*Internal Testing*) adalah jalur paling cepat untuk memvalidasi aplikasi kepada maksimal 100 orang penguji tanpa perlu melewati proses peninjauan (*review*) ketat dari tim Google Play.

### Langkah-Langkah Publikasi Internal Track:

1. **Masuk ke Google Play Console**: Pilih aplikasi Anda (atau buat aplikasi baru).
2. **Buka Menu Internal Testing**: Pada navigasi sebelah kiri, cari menu **Testing** > **Internal testing**.
3. **Buat Rilis Baru (*Create new release*)**:
   - Unggah berkas `app-release.aab` yang telah dicompile pada Langkah 3.
   - Isi **Release name** (contoh: `1.0.0-alpha01`).
   - Tuliskan **Release notes** singkat (misal: *"Integrasi awal Gemini API untuk fitur Chat AI"*).
4. **Kelola Daftar Penguji (Testers)**:
   - Pilih tab **Testers**.
   - Buat daftar email (*Email list*) yang berisi alamat Gmail para penguji internal.
   - Simpan perubahan.
5. **Simpan dan Rilis**: Klik **Save**, lalu **Review release**, dan klik **Start rollout to Internal testing**.

---

## Langkah 5: Penanganan SHA-256 Fingerprint untuk Gemini API Key

Saat mengunggah AAB ke Play Console, Google menerapkan fitur **Play App Signing**. Artinya, Google akan menandatangani ulang (*re-sign*) aplikasi Anda dengan *Key* produksi milik Play Store.

Jika Anda memberlakukan pembatasan Android App (*Android Restrictions*) pada API Key Google AI Studio berdasarkan SHA-256, **aplikasi akan gagal memanggil API (Error 403 / Unauthorized)** jika SHA-256 dari Play Console belum didaftarkan.

### Cara Mengatasi:

1. Buka **Google Play Console** > **Setup** > **App Integrity**.
2. Cari bagian **App signing key certificate**.
3. Salin kode **SHA-256 certificate fingerprint**.
4. Buka **Google Cloud Console** (proyek yang terikat dengan Google AI Studio Anda).
5. Masuk ke **APIs & Services** > **Credentials** > Edit API Key Anda.
6. Pada bagian **Application restrictions**, pilih **Android apps**.
7. Tambahkan *Package Name* aplikasi (`com.example.ai.app`) beserta **SHA-256** dari Play Console tersebut.

---

## Tantangan Nyata: Mengapa Integrasi AI ke Google Play Bisa Sangat Membingungkan?

Meskipun panduan di atas terlihat runtut, praktik langsung di lapangan sering kali menghadapi berbagai hambatan teknis yang kompleks dan menyita waktu. 

Beberapa kendala yang sangat sering ditemui oleh pengembang antara lain:
- **Konfigurasi Keamanan & Environment yang Rumit**: Mengintegrasikan SDK AI tanpa menderek ketergantungan library yang berbenturan (*dependency hell*) sering kali memicu *build error* yang sulit dilacak.
- **Masalah Pembuatan Signature & Play Integrity**: Perubahan SHA-256 akibat fitur Play App Signing membuat Gemini API sering mendadak menolak koneksi (*Response Code 403*) begitu aplikasi diunduh via Play Store, padahal berjalan lancar di *Local Machine*.
- **Kendala ProGuard/R8**: Obfuscation yang terlalu agresif kerap memicu *Runtime Crash* saat aplikasi melakukan *JSON Deserialization* dari respon AI yang bersifat *streaming*.
- **Aturan Kebijakan Play Store mengenai Konten AI**: Google Play Console memiliki aturan ketat terkait kebijakan privasi, transparansi penggunaan data untuk pelatihan AI, serta *User Generated Content (UGC)* yang dihasilkan oleh AI.

Bagi pengembang individual atau tim yang berfokus penuh pada pengembangan produk/fitur AI, mengurus seluk-beluk *DevOps*, arsitektur keamanan, sertifikat SHA-256, hingga kelayakan rilis rilis produksi Google Play Console sering kali menjadi hambatan besar yang memperlambat jadwal peluncuran aplikasi Anda ke pasar.

---

## Kesimpulan

Menyiapkan rilis aplikasi Android berbasis AI tidak hanya sekadar membuat kode antarmuka yang menarik, tetapi juga membangun infrastruktur rilis yang kokoh dan aman. Dengan menerapkan pengelolaan kredensial API yang tepat, mengoptimalkan aturan ProGuard, serta memanfaatkan jalur *Internal Testing* di Google Play Console, Anda dapat memastikan aplikasi AI Anda teruji dengan baik, efisien, dan aman dari peretasan kredensial sebelum dinikmati oleh publik luas.