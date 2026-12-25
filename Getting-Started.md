# Getting Started

## Try the prebuilt APK

Install `app-release.apk` (or `app-debug.apk`) from the repository root on two Android phones that support Wi-Fi Direct, for example with:

```bash
adb install -r app-release.apk
```

Turn on Wi-Fi and grant the location permission on both phones.

## Prerequisites for building

- Android Studio, or a JDK 17 plus Android SDK platform 35 and build-tools 35.0.0 (what the Docker image installs)
- Two physical devices. Wi-Fi Direct is not available in the emulator.

## Build

```bash
git clone https://github.com/dawidolko/WiFiDirectFileTransfer-Kotlin.git
cd WiFiDirectFileTransfer-Kotlin/WifiDirect

./gradlew assembleDebug     # APK in app/build/outputs/apk/debug/
./gradlew installDebug      # install on a connected device
./gradlew assembleRelease   # release variant (unsigned unless you add a signing config)
```

On Windows use `gradlew.bat`. You can also open the `WifiDirect/` folder in Android Studio and run it on a device.

## Build with Docker

[`.tools/docker/`](https://github.com/dawidolko/WiFiDirectFileTransfer-Kotlin/tree/main/.tools/docker) has an image with JDK 17 and the Android SDK, meant only for building the APK:

```bash
cd .tools/docker
docker compose run --rm build                          # assembleDebug in WifiDirect/
docker compose run --rm build ./gradlew assembleRelease
docker compose run --rm -w /workspace/WifiP2P build ./gradlew assembleDebug   # reference module
```

The repository is mounted into the container, so the APK appears in `WifiDirect/app/build/outputs/apk/` on the host. A named volume keeps the Gradle cache.

## Tests

Only the Android Studio template tests exist (`ExampleUnitTest`, `ExampleInstrumentedTest`):

```bash
./gradlew test                 # unit tests
./gradlew connectedAndroidTest # instrumented tests, needs a device
```

## Using the app

1. Open the app on both phones and grant permissions on the main screen.
2. Go to the Wi-Fi Direct screen and use **Wi-Fi Direct Settings** to pair the phones in the system settings.
3. On one phone open **Receive File** and start receiving; on the other open **Send File** and pick a file.
4. The file lands in the receiver's Downloads folder and both phones add an entry to the history.

There is no hosted deployment; the app is distributed only as the APKs in the repository.

<img src="https://raw.githubusercontent.com/dawidolko/WiFiDirectFileTransfer-Kotlin/main/img/img1.png" alt="The main menu" width="260">
<img src="https://raw.githubusercontent.com/dawidolko/WiFiDirectFileTransfer-Kotlin/main/img/img2.png" alt="The Wi-Fi Direct connection screen" width="260">
<img src="https://raw.githubusercontent.com/dawidolko/WiFiDirectFileTransfer-Kotlin/main/img/img5.png" alt="The file receiver screen" width="260">
