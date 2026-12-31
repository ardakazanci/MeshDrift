# MeshDrift: AGSL Shader Card in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/MeshDrift?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

An AGSL playground: a card with a flowing shader surface that tilts as you drag it. Holding it charges an explosion.

<img src="docs/preview.webp" width="280" alt="Shader card tilting as it is dragged">

## How it works

- The surface is an AGSL shader run by `RuntimeShader`, in [`MeshShaderSource.kt`](app/src/main/java/com/ardakazanci/mesh/MeshShaderSource.kt).
- A `withFrameNanos` loop updates the tilt, inertia and glow on every frame.
- Haptic feedback marks each step while the hold charges.

## Compatibility

The shader needs Android 13 (API 33). Older versions get a fallback layer without it.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later. To build from the terminal, use `./gradlew assembleDebug`.

To use the code in your own project, copy the files in [`mesh`](app/src/main/java/com/ardakazanci/mesh).

## License

[Apache License 2.0](LICENSE)
