# mytop-system: interface sketch

Status: sketch for review (mytop-project/tracker#960 step 1.0, library list row `lib-system`). No code yet. Names are proposals.

Scope per #960: power, displays, audio routing, notifications and quick settings behind one API with a backend per system. The library holds interfaces and models; every backend that needs a platform type is a separate marked module.

## What droidtop does today (Android implementations, at develop c469d67b8)

| Area | Where | Android API behind it |
|---|---|---|
| Power policy | `runtime-common` `runtime/power/` (`PowerController`, `PowerPolicy`, `StandardPowerLayer`) | prefs, per-game rules (`PowerChoice`, `PowerLevel`); pure policy plus a privileged layer |
| Battery | `systemstatus/BatterySampler.kt` (`BatteryReading`, `BatteryEstimator`), `BatterySaver.kt` | `BatteryManager` broadcast; `Settings.Global` low-power write |
| Status snapshot | `SystemStatus.kt` (`SystemStatusSnapshot`, `flow`) | `ConnectivityManager` callbacks, battery intent |
| Volume | `VolumeControl.kt`, `SystemControls.volumeRange` | `AudioManager`, kid-cap ceiling |
| Notifications | `NotificationsStore.kt`, `CompanionNotificationModel.kt`, `DndCategories.kt` | `NotificationListenerService` grant, `NotificationManager` |
| Displays | `display/` (`SecondScreenOrchestrator`, `CompanionSurfaceLifetime`), `app/CompanionDisplays.kt` | `DisplayManager`, Presentation |
| Performance | `PerformanceMonitor.kt`, `PerformanceOverlayModel.kt` | `/proc`, GPU files |
| Privacy toggles, game mode, restricted settings | `PrivacyAccess.kt`, `GameModeControl.kt`, `RestrictedSettings.kt` | `GameManager`, `AppOps` |
| Wake lock | `library-core` `GameWakeLock.kt` | `PowerManager` |
| Network state | `net-core` `DownloadPolicy.kt`, `MeteredGrants.kt` | `ConnectivityManager` |

Platform-free pieces that can move first: `BatteryEstimator`, `BatteryReading`, `PerformanceOverlayModel`, `PowerPolicy` rules.

## Proposed contract (one interface per area)

```
interface PowerService     { profiles(): List<PowerProfile>; active: Flow<PowerProfile>; set(p); inhibit(reason): Inhibition; battery: Flow<BatteryReading>; sleep/ suspend actions: Capability-checked }
interface DisplayService   { outputs: Flow<List<Output>>; apply(layout): Result; brightness(output): Level? }
interface AudioService     { sinks: Flow<List<Sink>>; volume(sink); setVolume; defaultSink; ceiling(policy) }
interface NotificationService { posted: Flow<Notification>; dismiss; reply; doNotDisturb }
interface NetworkService   { state: Flow<NetworkState>; metered: Boolean; wifi/bluetooth toggles }
```

Every method that a system cannot do reports `Capability.Unsupported` instead of throwing, because a handheld, a phone and a desktop differ. Calls that touch disk, D-Bus or binder run off the UI thread (handheld rule).

## Linux backends and what to read upstream (Plasma 6.8.4, read-only at `mytop-plasma/upstream`)

| Area | Upstream | What it tells us |
|---|---|---|
| Power | `powerdevil/daemon/dbus/`: `org.kde.Solid.PowerManagement`, `.PolicyAgent` (inhibition), `org.freedesktop.PowerManagement(.Inhibit)`, `org.freedesktop.ScreenSaver`, `net.hadess.PowerProfiles`, `org.freedesktop.UPower(.Device,.KbdBacklight)`, `org.kde.ScreenBrightness(.Display)` | The session D-Bus surface for profiles, inhibit and brightness. Prefer `net.hadess.PowerProfiles` and UPower directly; use KDE interfaces only for what they add (brightness, policy agent) |
| Displays | `libkscreen/` (`src`, `backends`) | Output model (`Output`, `Mode`, `Config`) and the Wayland backend used by KWin; Carabiner needs its own backend behind the same model (owned by the compositor lane) |
| Audio | `plasma-pa/src` (PulseAudio / PipeWire model, sink and stream roles, volume ceiling) | Model of sinks and streams; the session uses PipeWire's pulse server |
| Network | `plasma-nm/libs` (`availabledevices`, `connectionicon`, `enabledconnections`) | NetworkManager state and device model for `NetworkService` |
| Bluetooth | `bluedevil/src/{kded,interfaces}` over `org.kde.bluezqt` | BlueZ device and adapter model |
| Notifications | not in the imported set (plasma-workspace `notifications`) | org.freedesktop.Notifications server; plasma-workspace is another lane's repo |

Open questions: whether the Linux backends are Kotlin/JVM over D-Bus, or reach the Rust agent; who owns the Carabiner output backend; whether `net.hadess.PowerProfiles` is available on the Bazzite target.
