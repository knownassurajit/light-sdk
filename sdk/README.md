# SDK modules

The `sdk/` directory is a container project for several Gradle subprojects and
has no source tree of its own. The modules included by `settings.gradle.kts` are:

| Module | Role |
|---|---|
| [`:sdk:client`](client/) | SDK library used by tools. |
| [`:sdk:ui`](ui/) | Light UI components and theme. |
| [`:sdk:shared`](shared/) | Client/server shared models and contracts. |
| [`:sdk:server`](server/) | LightOS-side SDK service. |
| [`:sdk:emulator`](emulator/) | LightOS emulator app. |
| [`:sdk:digest`](digest/) | Digest utilities. |
| [`:sdk:trust`](trust/) | Trust statements, bundles, storage, and install policy. |
| [`:sdk:trust-apksig`](trust-apksig/) | APK source-stamp verification implementation. |
| [`:sdk:trust-android-validation`](trust-android-validation/) | Android validation harness for trust behavior. |

Run all Gradle tests from the repository root with `./gradlew test`.
