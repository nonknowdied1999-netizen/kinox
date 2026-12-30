# NEXOBOX — Android Project

Owner / CI signing identity: **Mr TK**

NEXOBOX is a native Kotlin Android application with an XML/ViewBinding interface, Retrofit/OkHttp networking, Room + DataStore persistence, and Media3 playback. The original application ID, namespace, version, source, resources and features are preserved.

## Project build configuration

| Item | Project setting |
|---|---|
| Android application module | `:app` |
| Namespace | `com.example` (kept to preserve existing generated `R`, `BuildConfig` and ViewBinding imports) |
| Application ID | `com.nexobox.app` |
| Version | `1` / `1.0.0` |
| Compile / Target SDK | API 37 / API 37 |
| Minimum SDK | API 24 |
| Android Gradle Plugin | 9.1.1 |
| Gradle Wrapper | 9.3.1 |
| Required Gradle runtime JDK | 17 |
| Java source / target | 11 |

AGP 9.1.1 supports API 37 and requires Gradle 9.3.1 and JDK 17. See the [official AGP 9.1 release notes](https://developer.android.com/build/releases/agp-9-1-0-release-notes) and [AGP/Gradle compatibility table](https://developer.android.com/build/releases/about-agp).

## Build APK with GitHub Actions

1. Extract this ZIP.
2. Create a new GitHub repository.
3. Upload the **contents** of this project folder to the repository root (so `settings.gradle.kts`, `gradlew`, `app/` and `.github/` are at the top level).
4. Commit and push to the `main` or `master` branch. The workflow starts automatically.
5. To run it manually, open the repository's **Actions** tab, choose **Android APK Build**, select **Run workflow**, then confirm.
6. Open the completed workflow run. Under **Artifacts**, download `NEXOBOX-debug-apks-*` and/or `NEXOBOX-release-apks-*`.

The workflow installs JDK 17 and Android SDK API 37, caches Gradle dependencies, discovers Android application modules, builds available Debug and Release variants, and uploads generated APKs. A run fails if Gradle fails or if no APK is generated.

## Signing model — read before publishing

- Debug builds use the Android Gradle Plugin's standard debug key.
- The GitHub workflow creates a fresh, temporary CI keystore on the hosted runner. The alias is `mr-tk-auto-build`; the certificate subject includes `CN=Mr TK`. V1, V2 and V3 signing are enabled where supported by the AGP.
- The workflow uploads two Release artifacts: `NEXOBOX-release-apks-*` (temporary CI-signed) and `NEXOBOX-release-unsigned-personal-signing-*` (unsigned, intended for signing with your own permanent key).
- The temporary CI keystore and its random password are not added to the repository or artifacts. They are not a permanent personal release key.
- **A temporary-CI-signed APK cannot be installed as an update over an app signed with a different key.** Because the CI key is regenerated on each run, different workflow runs also have different signing identities. Use the unsigned personal-signing artifact when you need your own permanent signing key.
- The local `assembleRelease` task is left unsigned when no CI signing environment variables are present. Never commit your personal keystore or passwords.

## Local build

Install Android Studio / Android SDK API 37 and JDK 17, then run:

```bash
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease
```

The local Release APK is unsigned unless `KEYSTORE_PATH`, `STORE_PASSWORD`, `KEY_PASSWORD` (and optionally `KEY_ALIAS`) are supplied securely. For the GitHub workflow, download the `release-unsigned-personal-signing` artifact if you intend to sign it with your permanent key.

## Secrets and API configuration

`.env.example` is a template. Copy it to `.env` only if you need the optional values documented there. `.env`, keystores and passwords are ignored by Git. A missing `google-services.json` is configured as a warning for this project; if you later add Firebase-dependent functionality, provide the matching Firebase configuration privately.

## Troubleshooting

- **Wrapper permission denied:** run `chmod +x gradlew` and commit the executable bit. This package already marks it executable.
- **SDK platform missing:** install Android SDK Platform 37 and Build Tools 36.0.0 in SDK Manager, or rerun the workflow.
- **Gradle/JDK mismatch:** use JDK 17 for Gradle/AGP 9.1.1.
- **Dependency download failure:** check network access to Google Maven, Maven Central and Gradle distribution services, then rerun the workflow.
- **Missing Firebase config:** the current project is set to warn if `google-services.json` is absent. If a future code change requires Firebase resources, add the correct project file securely.
- **No APK artifact:** open the workflow logs and locate the first Gradle error. The workflow intentionally fails rather than fabricating an APK.
- **Release install/update signature conflict:** uninstalling an existing app may remove its local data. For an app already distributed, use the same permanent signing key used for that app; do not rely on the temporary CI key.

## Validation status

The project structure and build configuration were statically inspected. The Gradle Wrapper distribution could not be downloaded in the audit environment because outbound DNS/network access to `services.gradle.org` was unavailable. Therefore a complete Gradle build and APK generation have **not** been tested here. GitHub Actions will perform the real build in its hosted environment.
