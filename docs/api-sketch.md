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

## Revision 2: Linux backend notes read from the Plasma 6.8.4 sources

Read from `mytop-plasma/upstream` and from `docs/kwin-dependency-audit.md` on plasma-workspace `review/kwin-dependency-audit` (row ids G1 to G11 are that document's). Evidence level: read from source only, nothing compiled or run.

| Area | What the source shows | Consequence for the backend |
|---|---|---|
| Power | powerdevil's daemon talks to `org.freedesktop.UPower` (7 call sites), `org.freedesktop.login1`, `org.freedesktop.PowerManagement(.Inhibit)`, `org.freedesktop.ScreenSaver`, `org.kde.Solid.PowerManagement(.PolicyAgent)` and `org.kde.ScreenBrightness(.Display)` (`daemon/dbus/*.xml`). It depends on `KIdleTime` (idle actions), DDCUtil and Wayland client (external-brightness) | Backend target: UPower and logind for state and actions, `net.hadess.PowerProfiles` for profiles (its XML is bundled), `org.kde.ScreenBrightness` for brightness. Running powerdevil itself under Carabiner is possible, but its DPMS action needs `org_kde_kwin_dpms`, which Carabiner lacks (audit, libkscreen row, H) |
| Idle and lock | `org.freedesktop.ScreenSaver` and idle auto-lock have no host without KWin (audit G5); Carabiner already offers `ext-idle-notify` and `idle-inhibit` | `PowerService.inhibit` maps to idle-inhibit on Wayland and to the `org.freedesktop.ScreenSaver`/`PowerManagement.Inhibit` D-Bus for apps. The service that hosts `org.freedesktop.ScreenSaver` is a Carabiner-side gap, not a library job |
| Displays | libkscreen's only real backend is `kde_output_device_v2` plus `kde_output_management_v2`; Carabiner has neither and is driven by the `~/.config/mytop/output-layout` file (audit G1, blocker for four monitors) | `DisplayService` must have two backends: Carabiner's (file today, a control protocol later) and a KWin/wlroots one (`zwlr_output_management_v1`). The model (outputs, modes, scale, transform, primary, priority) is libkscreen's `Output`/`Config` |
| Tablet and form factor | `org.kde.KWin.TabletModeManager` (`libkscreen/backends/kwayland/waylandconfig.cpp:59-70`) is the only source; absent means "not tablet" (G3) | `DisplayService` or a new `FormFactorService` exposes `tabletModeAvailable` and `tabletMode`; Carabiner needs a source (docked/handheld signal) |
| Audio | plasma-pa's model is built on `KF6PulseAudioQt` (a Qt wrapper around libpulse; PipeWire serves the pulse protocol) and libcanberra for sounds | `AudioService` backend: libpulse protocol directly (sinks, sources, streams, default device, volume) from JVM or Rust; do not depend on Qt. plasma-pa's `preferreddevice.cpp` and `devicerenamemodel.cpp` show the policy a shell wants (preferred device per role, renamed devices) |
| Network | plasma-nm's libs (`availabledevices`, `connectionicon`, `enabledconnections`) are built on `NetworkManagerQt`, which wraps `org.freedesktop.NetworkManager` | `NetworkService` backend: NetworkManager D-Bus directly; ModemManager for cellular on Lilac |
| Bluetooth | bluedevil's `kded` uses `BluezQt` (a wrapper of `org.bluez`) with its own pairing agent (`bluezagent.cpp`) | `NetworkService`/Bluetooth backend: BlueZ D-Bus; the pairing agent is a UI-bound piece the shell must provide |
| On-screen keyboard | KWin's `/VirtualKeyboard` D-Bus is the only host (audit G8); `plasma-keyboard` is among the imported upstreams | Belongs to `mytop-keyboard`, not here; listed so nobody adds it to `mytop-system` |
| Input devices | KWin's `org.kde.KWin.InputDeviceManager` is the only Wayland backend of the mouse, touchpad and tablet KCMs (audit G11) | Out of scope for the first `mytop-system`; a candidate `InputDeviceService` if Carabiner exposes libinput settings |

Decisions this changes: the open question about whether the Linux backends should be JVM, Rust or D-Bus-only is narrowed. Every area above is reachable through D-Bus or the pulse protocol without Qt or KDE libraries, so a Kotlin/JVM or Rust backend needs none of the Qt wrappers. What it cannot avoid is a Carabiner-side control path for displays, form factor and idle/lock (G1, G3, G5).
