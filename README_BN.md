# NEXOBOX — Android Project (বাংলা নির্দেশিকা)

**Owner / CI Signing Identity:** Mr TK

এটি একটি Native Kotlin Android অ্যাপ। XML/ViewBinding UI, Retrofit/OkHttp, Room Database, DataStore এবং Media3 Player ব্যবহার করা হয়েছে। মূল source code, design, resource, application ID এবং version অপরিবর্তিত রাখা হয়েছে।

## প্রজেক্টের Build তথ্য

| বিষয় | সেটিংস |
|---|---|
| Android Module | `:app` |
| Namespace | `com.example` (পুরোনো R, BuildConfig ও ViewBinding import ঠিক রাখতে রাখা হয়েছে) |
| Application ID | `com.nexobox.app` |
| Version | `1` / `1.0.0` |
| Compile SDK / Target SDK | API 37 / API 37 |
| Minimum SDK | API 24 |
| Android Gradle Plugin | 9.1.1 |
| Gradle Wrapper | 9.3.1 |
| Gradle চালানোর JDK | 17 |
| Java source / target | 11 |

AGP 9.1.1-এর জন্য Gradle 9.3.1 এবং JDK 17 উপযুক্ত; API 37 সমর্থিত।

## GitHub থেকে APK তৈরি করার নিয়ম

1. ZIP ফাইল Extract করো।
2. GitHub-এ একটি নতুন Repository তৈরি করো।
3. Extract করা Project folder-এর **ভেতরের সব ফাইল** Repository-এর Root-এ Upload করো। `settings.gradle.kts`, `gradlew`, `app/` এবং `.github/` সরাসরি Root-এ থাকতে হবে।
4. সব ফাইল Commit করে `main` অথবা `master` branch-এ Push করো।
5. GitHub Repository-এর **Actions** tab খোলো। `Android APK Build` workflow নির্বাচন করো।
6. নিজে Build চালাতে `Run workflow` চাপো। Push করলেও workflow নিজে থেকে চলবে।
7. Build শেষ হলে Workflow run খুলে **Artifacts** থেকে `NEXOBOX-debug-apks-*` অথবা `NEXOBOX-release-apks-*` Download করো।

Workflow নিজে JDK 17, Android SDK API 37 এবং Build Tools 36.0.0 সেট করবে। Android application module শনাক্ত করে Debug ও Release APK build করার চেষ্টা করবে। Build ব্যর্থ হলে বা APK তৈরি না হলে Workflow সফল দেখাবে না।

## APK Signing সম্পর্কে গুরুত্বপূর্ণ সতর্কতা

- Debug APK Android Gradle Plugin-এর সাধারণ Debug key দিয়ে sign হবে।
- GitHub Actions প্রতিটি Build-এর জন্য অস্থায়ী CI keystore তৈরি করবে। Alias: `mr-tk-auto-build`; Certificate-এ `CN=Mr TK` থাকবে। সমর্থিত হলে V1, V2 এবং V3 signing চালু থাকবে।
- Keystore ও password Repository-তে রাখা হবে না এবং Artifact-এও দেওয়া হবে না।
- **অস্থায়ী CI key দিয়ে sign করা APK, অন্য personal release key দিয়ে sign করা ইনস্টল করা অ্যাপের উপর Update হিসেবে বসবে না।**
- Public Release-এর জন্য একটি স্থায়ী Release Key নিরাপদে সংরক্ষণ করতে হবে এবং পরবর্তী প্রতিটি Release-এ একই Key ব্যবহার করতে হবে।
- GitHub CI Release APK অস্থায়ী Key দিয়ে sign হবে। Local Release build-এ CI signing তথ্য না থাকলে APK unsigned থাকবে (AGP-এর সমর্থন অনুযায়ী)।

## Local Build (ঐচ্ছিক)

Android Studio, Android SDK API 37 এবং JDK 17 থাকলে Terminal-এ চালাও:

```bash
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease
```

## সমস্যা হলে কী করবে

- **Gradle/JDK error:** JDK 17 ব্যবহার করো।
- **SDK missing:** Android Studio SDK Manager থেকে Android 37 ও Build Tools 36.0.0 ইনস্টল করো।
- **Dependency download error:** ইন্টারনেট ও Google Maven/Maven Central সংযোগ পরীক্ষা করে আবার Build চালাও।
- **Firebase config warning:** বর্তমান প্রজেক্টে `google-services.json` না থাকলে Warning দেওয়া হয়। ভবিষ্যতে Firebase resource দরকার হলে সঠিক Firebase config যোগ করতে হবে।
- **APK না পেলে:** Actions-এর Build log খুলে প্রথম Gradle error দেখো। Workflow কখনো ভুয়া APK তৈরি করে না।
- **Signature conflict:** Public Release-এর ক্ষেত্রে আগের Release-এর একই স্থায়ী Key ব্যবহার করতে হবে।

## Audit / Test Status

Project structure, Gradle configuration, Manifest, dependencies, wrapper files এবং source package references পরীক্ষা করা হয়েছে। এই Audit environment-এ `services.gradle.org`-এ DNS/network access না থাকায় Gradle distribution download করা যায়নি। তাই এখানে সম্পূর্ণ Gradle build বা APK generation test করা সম্ভব হয়নি। GitHub Actions-এর hosted runner-এ প্রকৃত Build হবে।
