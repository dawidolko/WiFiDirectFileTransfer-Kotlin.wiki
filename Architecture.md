# Architecture

## Folder structure

```text
WiFiDirectFileTransfer-Kotlin/
├── WifiDirect/                         the app (Gradle project)
│   └── app/src/main/
│       ├── AndroidManifest.xml
│       ├── java/pl/dawidolko/wifidirect/
│       │   ├── SplashActivity.kt       launcher, moves on to MainActivity
│       │   ├── MainActivity.kt         permissions, location check, battery receiver
│       │   ├── WifiDirectActivity.kt   menu: send, receive, settings, trusted devices, history
│       │   ├── FileActivity/           FileSenderActivity, FileReceiverActivity, IpAddressCallback
│       │   ├── HistoryActivity/        HistoryActivity, HistoryItem, adapter, TransferHistoryManager
│       │   ├── TrustedDevicesActivity/ TrustedDevicesActivity, TrustedDevice, adapter
│       │   ├── receivers/              BatteryBroadcastReceiver
│       │   └── ui/theme/               Compose colours, theme, typography
│       └── res/layout/                 XML layouts for every activity
├── WifiP2P/                            reference project by leavesCZY (MIT)
├── app-debug.apk, app-release.apk      prebuilt APKs
├── img/, videos/                       screenshots and demo recording
└── .tools/docker/                      APK build image
```

The screens use XML layouts with AppCompat activities; Compose is only used for the theme files.

## Transfer protocol

Both sides use fixed ports from `FileSenderActivity` and `FileReceiverActivity`:

| Port | Purpose |
| --- | --- |
| 8778 | File data. The receiver opens a `ServerSocket` and the sender connects. |
| 8888 | Control channel. The receiver listens; a client sender connects to the group owner and sends its own IP, which the owner stores in SharedPreferences (`client_info`). |

The sender asks `WifiP2pManager.requestConnectionInfo` whether it is the group owner. If it is a client, it sends to the group owner address. If it is the group owner, it sends to the client IP that arrived over the control channel.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over S,R: Phones paired in system Wi-Fi Direct settings
    S->>R: control socket :8888 - client IP (when sender is a client)
    S->>R: data socket :8778 - "FILENAME:name|FILESIZE:n"
    R-->>S: "OFFSET:k" (bytes already on disk)
    S->>R: file bytes from offset k, 4 KB buffer
    R->>R: append to Downloads/name
    S->>S: save HistoryItem (sent)
    R->>R: save HistoryItem (received)
```

## Local storage

| SharedPreferences file | Content |
| --- | --- |
| `file_history` | List of `HistoryItem` (file name, timestamp, sent or received) as Gson JSON |
| `trusted_devices` | List of `TrustedDevice` as Gson JSON |
| `client_info` | Last client IP received on the control port |

<img src="https://raw.githubusercontent.com/dawidolko/WiFiDirectFileTransfer-Kotlin/main/img/img3.png" alt="The transfer history list" width="260">
<img src="https://raw.githubusercontent.com/dawidolko/WiFiDirectFileTransfer-Kotlin/main/img/img4.png" alt="Trusted device management" width="260">

## Battery receiver

`BatteryBroadcastReceiver` is registered in `MainActivity` for `ACTION_BATTERY_CHANGED`. At 20% or below it calls `removeGroup` on the Wi-Fi Direct channel and shows a toast asking the user to turn GPS off manually; apps cannot switch GPS off themselves.
