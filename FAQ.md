# FAQ

### Can I test it in the Android emulator?

No. Wi-Fi Direct does not work in the emulator. You need two physical devices.

### Which Android version is required?

The app's `minSdk` is 21 (Android 5.0) and `targetSdk` is 34. The README says Android 6.0 or newer; that is a safe floor because runtime permissions for location start there.

### Why does the app ask for location?

Android requires location permission for Wi-Fi Direct peer and group information. The manifest also declares `NEARBY_WIFI_DEVICES` for Android 13 and later. The main screen has a button to request the permissions and one that shows the current location in Google Maps.

### How do the phones find each other?

The app does not run its own peer discovery. Pair the phones in the system Wi-Fi Direct settings (the **Wi-Fi Direct Settings** button opens them), then use the send and receive screens.

### The sender says the client IP is not available.

When the sending phone is the group owner, it needs the other phone's IP, which arrives over the control port 8888. Open the receiver screen on the other phone first so the IP exchange can happen, or send from the client side instead.

### Where do received files go?

To the public Downloads folder. If a file with the same name already exists, the receiver treats it as a partial download and appends from its current size, so delete old copies before sending a different file with the same name.

### Why did my transfer stop on low battery?

At 20% battery or less the battery receiver removes the Wi-Fi Direct group, which ends any connection. The README describes this as a warning, but the code disconnects.

### What is the `WifiP2P` folder?

A separate reference project by leavesCZY (MIT), with its own package `github.leavesczy.wifip2p`. It is not part of the app build in `WifiDirect/`.

### Is there a deployment pipeline?

No. There is no CI or store release; the APKs in the repository root are the distributed builds.
