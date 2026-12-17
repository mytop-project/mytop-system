# mytop-system API (draft 0.1.0)

Status: draft, written 2026-12-17 under proposal R4 (tracker `coordination/research/2026-12-17-kde-qubes-footprint`).
Builds on `docs/api-sketch.md`. This file is the checked-in API spec of the library; it changes in the same commit as the
code that implements it. No code exists yet. Names are proposals until the first backend lands.

The contract is **language-neutral**: operations, types, events, errors and capabilities. Each system implements it in its
own language (Android: Kotlin; Linux and mobile Linux: C, with Rust only for parsing untrusted input, per the native
runtime direction). A C ABI header is added with the first Linux backend, not before. No JVM is required off Android.

## 1. Rules (apply to every operation)

1. **Capabilities, not exceptions.** Every operation is reported `supported`, `unsupported(reason)` or
   `needs(permission, how)`. A handheld, a phone and a desktop differ; asking is always safe.
2. **Never a switch that silently does nothing.** A write returns what actually changed, read back from the system. When
   the system did not follow, the result says so and, where one exists, names the system's own screen to send the person to
   (tracker #581).
3. **Plain reasons.** `unsupported` and failures carry a short sentence a person can read, plus a stable machine code.
4. **One write path per setting.** Every surface (quick settings, settings pages, plugins, shortcuts) goes through the
   same operation. No surface writes the system directly.
5. **Permission class.** Each write names a class: `normal`, `risky` (system settings, privileged helper) or `private`
   (reads other apps' data). Plugins reach every operation here only through the plugin Host APIs (section 6), where the
   broker applies the plugin's grant, quota and audit entry. This library does not decide a plugin's grants.
6. **Stable ids.** Outputs and devices are keyed by a stable id that survives reconnects and reboots (Android
   `Display.getUniqueId`; Linux EDID make/model/serial or connector name when none).
7. **No blocking on the UI thread.** Anything that touches disk, D-Bus, binder or a helper is asynchronous and cancellable.
8. **Events are level-triggered.** A subscriber first receives the current value, then changes.
9. **Compartment honesty.** Where an operation could expose host state to an environment, the backend reports the scope it
   answers for (this session, the host). It never answers for a scope it cannot see.

## 2. Types

| Type | Fields |
| --- | --- |
| `Level` | fraction 0.0 to 1.0 (backends map to their own range; Android main screen 0..255) |
| `Capability<T>` | `supported`, `unsupported{code, reason}`, `needs{permission, how}` |
| `BatteryState` | `level` 0..100 or null (no battery), `charging`, `saver`, `timeRemaining` or null (matches plugin API `power.state`) |
| `PowerLevel` | `SAVER`, `STANDARD`, `PERFORMANCE`, `MAX` (OniiDroid `PowerLevel`) |
| `PowerChoice` | `Auto` or `Fixed(PowerLevel)` |
| `PowerRule` | `scope` (`GAME`, `CORE`, `EMULATOR`, `PLATFORM`), `key`, `choice` (first rule that names a level wins, most specific scope first) |
| `HeatReading` | `headroom` or null, `status` 0..6 or null, `batteryC` or null, `risePerMinute` or null, `known` |
| `Output` | `id` (stable), `name`, `kind` (`internal`, `external`, `virtual`, `remote`), `widthPx`, `heightPx`, `nativeWidthPx`, `nativeHeightPx`, `refreshHz`, `scale`, `transform`, `enabled`, `primary`, `xdpi`, `ydpi`, `modes[]` |
| `Layout` | ordered list of `{outputId, x, y, mode, scale, transform, enabled, primary}` |
| `Sink` / `Source` | `id`, `name`, `kind` (`speaker`, `headphones`, `hdmi`, `bluetooth`, `usb`, `virtual`), `volume` (`Level`), `muted`, `isDefault`, `ceiling` |
| `Notification` | `id`, `appId`, `title`, `body`, `time`, `actions[]`, `replyable`, `category`, `scope` |
| `QuickSetting` | `id`, `label`, `aliases[]`, `kind` (`toggle`, `slider`, `action`), `state`, `available` (`Capability`) |
| `NetState` | `online`, `metered`, `kind`, `wifi{enabled,ssid}`, `bluetooth{enabled}`, `airplane` |
| `FormFactor` | `tabletAvailable`, `tabletEngaged`, `profile` (`desktop`, `touch`, `docked`), `rotationLocked` |

## 3. Services and operations

Each operation shows: name, result, write class, and the event stream it pairs with.

### PowerService
- `battery() -> BatteryState`; event `battery`.
- `saver() -> bool`, `setSaver(on) -> Result`; write class `risky` on Android (helper), `normal` on Linux (power profile).
  Read back; on failure return the system's own screen.
- `profiles() -> PowerLevel[]` supported on this system; `activeProfile() -> PowerLevel`; `setProfile(level) -> Result`.
- `policy`: `rules() -> PowerRule[]`, `setRule(rule)`, `auto() -> bool`, `setAuto(on)`, `personalCap() -> PowerLevel?`,
  `decide(target) -> PowerDecision` (pure; the resolver and governor are platform-free and move here first).
- `heat() -> HeatReading`; event `heat`.
- `inhibit(reason, what) -> Inhibition`, `release(inhibition)`; `what` is `idle`, `sleep` or `lock`.
- `suspend()`, `hibernate()`, `shutdown()`, `restart()`: each `Capability`-checked, class `normal`.

### DisplayService
- `outputs() -> Output[]`; event `outputs` (hotplug, mode change).
- `layout() -> Layout`, `applyLayout(Layout) -> Result` (atomic: all or none; read back).
- `setMode(outputId, mode)`, `setScale(outputId, scale)`, `setTransform(outputId, transform)`,
  `setEnabled(outputId, on)`, `setPrimary(outputId)`.
- `brightness(outputId) -> Level?`, `setBrightness(outputId, Level) -> Result`; class `risky` on Android main screen
  ("modify system settings"). External monitors: `unsupported` until a backend exists (DDC/CI).
- `power(outputId) -> on|off`, `setPower(outputId, on)`; the Android secondary screen's "off" is lowest backlight with
  the window still drawn, and is reported as `emulated`.
- `refreshRate(outputId)`, `setRefreshRate(outputId, mode)`; class `risky`.
- `nightLight() -> {enabled, mode, tempK}`, `setNightLight(...)`. Linux backend: Carabiner `org.kde.KWin.NightLight`.
- `formFactor() -> FormFactor`; event `formFactor`. (Linux: Carabiner `mytop_form_factor_v1`; read-only here, the override
  is a setting owned by the session.)

### AudioService
- `sinks() / sources() -> Sink[] / Source[]`; event `audio`.
- `setVolume(id, Level)`, `setMuted(id, on)`, `setDefault(id)`; `ceiling(policy)` (kid cap) is enforced inside the write.
- `streams() -> Stream[]` and `moveStream(streamId, sinkId)` (routing).
- `handOff` (Android only, `unsupported` elsewhere): holders close every output stream before another app takes the
  audio route and reopen afterwards (`AudioHandOff`).

### NotificationService
- `posted` event stream; `list() -> Notification[]`; `dismiss(id)`; `reply(id, text)` where `replyable`.
- `post(Notification)` for our own programs; `doNotDisturb() -> {on, until, allow[]}`, `setDoNotDisturb(...)`.
- Reading other apps' notifications is class `private` and needs the platform's grant (Android notification listener).

### QuickSettingsService
- `catalog() -> QuickSetting[]` (data, so Android, Lavender's panel and Lilac's drawer render the same list),
  `set(id, value) -> Result`. Items come from the other services; the catalog only names and orders them.
  Lilac today has one QML plugin per item (`lilac-workspace/quicksettings`); this replaces the per-item logic, not the QML.

### NetworkService
- `state() -> NetState`; event `network`; `setWifi(on)`, `setBluetooth(on)`, `setAirplane(on)`, `setMetered(...)`.

## 4. Backends (what exists today, so nothing is invented)

| Service | Android (OniiDroid today) | Linux and mobile Linux |
| --- | --- | --- |
| Power: battery, saver | `runtime-common` `systemstatus/BatterySampler`, `BatterySaver` (helper `settings put global low_power`); plugin API `HostPowerApis` (`power.state`) | UPower, logind, `net.hadess.PowerProfiles`; Power Devil `org.kde.Solid.PowerManagement` |
| Power: policy | `runtime-common` `power/PowerPolicy` (pure), `PowerController`, `StandardPowerLayer` | Policy and resolver are the same code (platform-free); layer applies Power Devil profile |
| Heat | `PowerController.heat` (thermal headroom, status, battery temperature) | hwmon and thermal zones |
| Inhibit | `GameWakeLock` | Carabiner `org.freedesktop.ScreenSaver` host (done, 114.1) and `org.kde.Solid.PowerManagement.PolicyAgent` |
| Displays: outputs and layout | `runtime-common` `DisplayOutput`, `DisplayOutputRepository`; `host-bridge` `DesktopOutputs`, `OutputLayout` | Carabiner `output_management.c` (`kde_output_management_v2`, done) and the `~/.config/mytop/output-layout` file |
| Brightness | `DisplayControls` (`SCREEN_BRIGHTNESS`; companion window brightness) | Power Devil brightness control (laptop panel); external monitors missing (gap W23) |
| Output power | `DisplayControls` off = lowest backlight (emulated) | Carabiner DPMS `org_kde_kwin_dpms` (done, 114.1) |
| Refresh rate | `DisplayControls.setRefreshRate` (helper, Android 13+) | Carabiner output modes |
| Night light | none | Carabiner `nightlight.c` (partial, 142.1) |
| Form factor | none (posture is Android's) | Carabiner `form_factor.c` / `org.kde.KWin.TabletModeManager` facade (done) |
| Audio | `VolumeControl`, `SystemControls.volumeRange`, `AudioHandOff` | PipeWire through the pulse protocol (libpulse); `wpctl` is already a session dependency |
| Notifications | `NotificationsStore`, `CompanionNotificationModel`, `DndCategories`, `NotificationReply` | `org.freedesktop.Notifications` served by plasmashell; DND via Plasma's notification manager (to verify) |
| Quick settings | `CatalogItem` rows (`BatterySaver.item`, Quick Menu) | `lilac-workspace/quicksettings` plugins; Lavender panel |
| Network | `net-core` `DownloadPolicy`, `MeteredGrants`, `SystemStatus` | NetworkManager D-Bus; BlueZ D-Bus |

Everything in the Linux column is reachable over D-Bus, a Wayland protocol or the pulse protocol. Backends are therefore
native C clients; nothing needs Qt or the JVM. Compositor-owned pieces (outputs, DPMS, night light, form factor) stay in
Carabiner; this library holds the client and the contract, and Carabiner holds the spec of its own facade
(`carabiner/docs`, to be added with the facade work).

## 5. What moves first (platform-free, no backend needed)

`PowerPolicy` (resolver, governor, rules), `BatteryEstimator`, `BatteryReading`, `PerformanceOverlayModel`, `Layout` and
`Output` models, `QuickSetting` catalog model. They carry their own tests and move in the change that deletes the
OniiDroid copy ("replace in place").

## 6. Plugin API alignment (decided by Mech, 2026-12-17)

Lavender-specific control does not get its own path, and it is not only the Application Interface API. OniiDroid's plugin
API (`oniidroid` `docs/plugin-api.md`) has several plugin kinds (`native_bundle`, `python`, `flutter_embed`,
`app_interface`), one contract for all of them, and one Host API catalogue; "we use the same specs for everything". So
every service here is exposed to plugins as a Host API in that catalogue, on every platform, through the broker.

| Service here | Host API group (catalogue id) | Permission (section 4.1) | State of the plugin spec |
| --- | --- | --- | --- |
| PowerService.state, keepAwake | D7 `power.get_state`, `power.keep_awake`, events `power.low`, `power.charging` | `power.state`, `power.keep_awake` | `get_state` built; the rest to align |
| DisplayService.outputs, events | D8 `display.list`, events `display.added/removed` | `display.info` | not built; needs `outputs` fields from section 2 |
| DisplayService brightness, layout writes | D8 `display.set` | `display.control` (dangerous) | not built; layout, mode, scale, power and night light are **not in D8 yet** |
| AudioService routes and volume | D9 `audio.routes`, `audio.set_route`, `audio.volume` | `audio.control` | not built |
| NetworkService state, links | D1 `net.get_state`, D12 `net.get_links` | `net.state`, `net.sockets` | built; add `net.changed` |
| Bluetooth | D13 `bt.devices`, `bt.connect` | `bt.devices` | not built |
| NotificationService | `notify` | `notify` | built on Android |
| QuickSettingsService | facets (`ui.status_tile`, section 1.10 facet targets) | per facet | catalog is data, see below |

What the plugin spec needs (to be expanded, same contract, no second spec):

1. D8 grows from brightness to the display contract here: modes, scale, transform, enable, primary, layout apply (atomic),
   output power, refresh rate, night light. Each write is `display.control`; layout apply is its own risk line.
2. D8 and D9 are marked per platform, not "Android only": where a platform lacks a control the call returns
   `UNSUPPORTED` with the plain reason (rule 1), as today.
3. Desktop-only or Lavender-only controls (compartment and secure-mode indicators, form-factor override) are Host APIs of
   the `app_interface` kind or `native_bundle` kind like any other, declared in the same catalogue, never a side channel.
4. A table in the plugin spec maps each Host API call to the operation here, so the two documents cannot drift.

Open: the exact new call names follow the plugin spec's naming rule (`<area>.<verb>_<object>`), so they are chosen when
the plugin spec is edited, not here.

## 6a. Decided

| Point | Decision |
| --- | --- |
| Where Lavender-specific controls go | Through the full plugin API, all plugin kinds (section 6). Not a separate path. |
| Night light, brightness, output power | Contract here, implemented in Carabiner (`nightlight.c`, `dpms.c`). |
| Network and Bluetooth | Stay in this library for now. |
| Quick-settings catalog | Data (one catalog model, each surface renders it). |

## 6b. Display contract and what Carabiner and Lavender Settings are building

The parity session is building display management now. On 2026-12-17 Carabiner `develop` gained
`org.mytop.Carabiner.OpenSettings` (commit `a5c9618`): Lavender Settings is opened over a private connection that may
configure displays, and Lavender Settings `develop` (`d64ce83`) asks Carabiner to open it so the Display page can change
displays. Consequence for this spec: on Linux the write path for `applyLayout`, `setMode`, `setScale`, `setTransform`,
`setEnabled`, `setPrimary` is that private, compositor-granted connection plus `kde_output_management_v2`, not an open
D-Bus method. Reads stay on `kde_output_device_v2`. Plugins reach the writes only through D8 and the broker. This section
is kept in step with that work and is rechecked when either repo changes its display code.

## 7. Not verified

Android file names are from `oniidroid` `develop` on 2026-12-17 and were not compiled. The parity session's display work (section 6b) was read by commit message and stat only, not line by line. Linux service names come from the
sketch (read from Plasma 6.8.4 sources) and the Carabiner source; none was run. DND on Plasma and
`net.hadess.PowerProfiles` on Bazzite are unconfirmed.
