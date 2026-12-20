## Upstream update: hakuspace

- [hakuimaku/hakuspace](https://github.com/hakuimaku/hakuspace): [f8748eae4151 → ed1f5271d214](https://github.com/hakuimaku/hakuspace/compare/f8748eae41511ca8aea246ffdeb59996e14ebf1c...ed1f5271d21405351087d6c6fa3538f814a2daa7)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Conflicts to resolve

Resolve each file by hand, then run `tools/upstream.py resolve hakuspace <file>`.

- [ ] qml/hakuspace/services/AgentService.qml (src/home/.config/quickshell/hakuspace/services/AgentService.qml): not allowed by the store&#x27;s checks: repeating 200 ms Timer whose running (!!root.settingsPreview) is not bound to visibility or activity; gate it on visibility or activity, or list {&quot;item&quot;: &quot;subshells/hakuspace&quot;, &quot;check&quot;: &quot;timer&quot;, &quot;file&quot;: &quot;qml/hakuspace/services/AgentService.qml&quot;, &quot;key&quot;: &quot;Timer@​3&quot;} with a reason in tools/behaviour-allowlist.json (Timer Timer@​3)
- [ ] qml/hakuspace/services/UiState.qml (src/home/.config/quickshell/hakuspace/services/UiState.qml): overlapping upstream and local edits
- [ ] qml/hakuspace/services/ShellSettingsStore.qml (src/home/.config/quickshell/hakuspace/services/ShellSettingsStore.qml): the Ryoku adapter lacks what merged files now use: agentOpenTrigger (used by qml/hakuspace/components/agent/AgentTrigger.qml); barVisibilityMode (used by qml/hakuspace/components/LeftBar.qml, qml/hakuspace/components/Taskbar.qml, qml/hakuspace/components/TopBar.qml and more); hakuMenuAnimation (used by qml/hakuspace/components/hakumenu/HakuMenuAttachedFlare.qml); soundControls (used by qml/hakuspace/services/SoundEffects.qml); soundEnabled (used by qml/hakuspace/services/SoundEffects.qml); soundHover (us...
- [ ] qml/hakuspace/services/SysStats.qml (src/home/.config/quickshell/hakuspace/services/SysStats.qml): the Ryoku adapter lacks what merged files now use: hasCpu (used by qml/hakuspace/components/agent/AgentSurface.qml)
- [ ] qml/hakuspace/services/Theme.qml (src/home/.config/quickshell/hakuspace/services/Theme.qml): the Ryoku adapter lacks what merged files now use: agentPanelHeightRatio (used by qml/hakuspace/components/AgentPanel.qml); agentPanelMinHeight (used by qml/hakuspace/components/AgentPanel.qml); agentPanelMinWidth (used by qml/hakuspace/components/AgentPanel.qml); agentPanelWidthRatio (used by qml/hakuspace/components/AgentPanel.qml); agentTriggerHeight (used by qml/hakuspace/components/agent/AgentTrigger.qml); agentTriggerWidthRatio (used by qml/hakuspace/components/agent/AgentTrigger.qml)
- [ ] qml/hakuspace/components/NavigationPanel.qml (src/home/.config/quickshell/hakuspace/components/NavigationPanel.qml): overlapping upstream and local edits
- [ ] qml/hakuspace/components/sidebar/SidebarControlCenter.qml (src/home/.config/quickshell/hakuspace/components/hakumenu/ControlCenter.qml): overlapping upstream and local edits
- [ ] qml/hakuspace/services/HyprlandWindowActions.qml (src/home/.config/quickshell/hakuspace/services/HyprlandWindowActions.qml): not allowed by the store&#x27;s checks: calls hyprland directly (HYPRLAND_INSTANCE_SIGNATURE); declare requires.windowManager = &quot;hyprland&quot;, gate the part that reaches it on hyprland and list the file in its paths, use the Wm facade, or gate the call on the running compositor and list {&quot;item&quot;: &quot;subshells/hakuspace&quot;, &quot;check&quot;: &quot;compositor&quot;, &quot;file&quot;: &quot;qml/hakuspace/services/HyprlandWindowActions.qml&quot;, &quot;key&quot;: &quot;hyprland&quot;} with a reason in tools/behaviour-allowlist.json
- [ ] qml/hakuspace/services/WindowModeSettings.qml (src/home/.config/quickshell/hakuspace/services/WindowModeSettings.qml): not allowed by the store&#x27;s checks: calls hyprland directly (HYPRLAND_INSTANCE_SIGNATURE); declare requires.windowManager = &quot;hyprland&quot;, gate the part that reaches it on hyprland and list the file in its paths, use the Wm facade, or gate the call on the running compositor and list {&quot;item&quot;: &quot;subshells/hakuspace&quot;, &quot;check&quot;: &quot;compositor&quot;, &quot;file&quot;: &quot;qml/hakuspace/services/WindowModeSettings.qml&quot;, &quot;key&quot;: &quot;hyprland&quot;} with a reason in tools/behaviour-allowlist.json
- [ ] qml/hakuspace/services/DockApps.qml (src/home/.config/quickshell/hakuspace/services/DockApps.qml): the Ryoku adapter lacks what merged files now use: activateWindow (used by qml/hakuspace/services/AppBarPreviewService.qml); activeWindow (used by qml/hakuspace/services/AppBarPreviewService.qml); canMinimize (used by qml/hakuspace/components/appbar/AppBarMenuContent.qml, qml/hakuspace/components/appbar/AppBarWindowCard.qml); captureSource (used by qml/hakuspace/components/appbar/AppBarWindowCard.qml); closeWindow (used by qml/hakuspace/services/AppBarPreviewService.qml); cycleWindow (used by qml/hakuspa...

### Warnings

- Upstream changed the source of Ryoku adapter qml/hakuspace/services/PowerProfile.qml: src/home/.config/quickshell/hakuspace/services/PowerProfile.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/ShellSettingsStore.qml: src/home/.config/quickshell/hakuspace/services/ShellSettingsStore.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/Theme.qml: src/home/.config/quickshell/hakuspace/services/Theme.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/qmldir: src/home/.config/quickshell/hakuspace/services/qmldir (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)

### Adopted upstream files

- qml/hakuspace/components/settings/BluetoothSettingsPage.qml
- qml/hakuspace/components/settings/DisplaySettingsPage.qml
- qml/hakuspace/components/settings/SettingsAccentControl.qml
- qml/hakuspace/components/settings/SoundSettingsPage.qml
- qml/hakuspace/components/settings/WifiSettingsPage.qml
- qml/hakuspace/components/settings/WmSettingsPage.qml
- qml/hakuspace/services/BluetoothService.qml
- qml/hakuspace/services/NetworkService.qml
- qml/hakuspace/services/SystemAppearanceStore.qml

### Review and acceptance

- [ ] Verify independent/full/mixed entry loading and complete unload.
- [ ] Verify Settings palette and Ryoku/authored design modes.
- [ ] Review keybinding ports and announce remaps/exclusions.
- [ ] Capture changed UI and run version-matched resource measurements.
- [ ] Owner review; downloads stay paused until accepted.

### Ryoku platform shortcuts

Items never bind these chords; Ryoku routes them to the selected component.

| Shortcut | Ryoku command |
| --- | --- |
| SUPER+W | `ryogami wallpaper ui` |
| SUPER+V | `ryoku-shell clipboard` |
| SUPER+ESCAPE | `ryoku-shell quicksettings` |
| SUPER+COMMA | `ryoku-shell hub open` |
| SUPER+PERIOD | `ryoku-shell subshell-settings` |
| SUPER+SPACE | `ryoku-shell launcher` |
| SUPER+K | `ryoku-shell cheatsheet` |
| SUPER+TAB | `ryoku-shell overview` |
| SUPER+L | `ryoku-shell lock` |

The item’s `data/KEYBINDINGS.md` records each port, remap, exclusion and outstanding definition. Compositor keymaps are excluded automatically; only global shortcut and IPC definitions need a decision.

### Affected files and components

| Source | Port | Components | Result |
| --- | --- | --- | --- |
| README.md | outside port | shared | excluded: Upstream documentation and screenshots; README.md credits the project and links them. |
| src/core/.hakuspace-core.json | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/.hakuspace-settings-owner.json | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/.hakuspace-settings.json | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/appbar_preview.py | outside port | bar | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/theme_rofi.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/bluetooth_ctl.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/hikai_settings_ctl.py | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/network_ctl.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/lib/haku_state_migrate.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/accent_palette.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/appearance_ctl.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/appearance_settings.py | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/gen_style.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_minimize.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_titlebar_style.py | outside port | bar | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_window_policy.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/home/.config/hypr/config/config.lua | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/hypr/config/keybinding.lua | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/quickshell/hakuspace/components/AgentPanel.qml | qml/hakuspace/components/AgentPanel.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/DockBar.qml | qml/hakuspace/components/DockBar.qml | bar, dock | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/EphemeralSurfaces.qml | outside port | shared | excluded: Ryoku hosts each part from its own entry (qml/components/bar/hakuspace and qml/components/&lt;kind&gt;/&lt;id&gt;, with the floating utilities in qml/components/shared/Utilities.qml), so the upstream ShellRoot and its per-screen surface list are not loaded. |
| src/home/.config/quickshell/hakuspace/components/SettingsPanel.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/Taskbar.qml | qml/hakuspace/components/Taskbar.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/agent/AgentSurface.qml | qml/hakuspace/components/agent/AgentSurface.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/agent/AgentTrigger.qml | qml/hakuspace/components/agent/AgentTrigger.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarContent.qml | qml/hakuspace/components/appbar/AppBarContent.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/base/SafeZoneController.qml | qml/hakuspace/components/base/SafeZoneController.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardFlareSurface.qml | qml/hakuspace/components/dashboard/DashboardFlareSurface.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dock/DockFlareSurface.qml | qml/hakuspace/components/dock/DockFlareSurface.qml | dock | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/flare/FlareGeometry.js | qml/hakuspace/components/flare/FlareGeometry.js | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/flare/FlareSurface.qml | qml/hakuspace/components/flare/FlareSurface.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuAttachedFlare.qml | qml/hakuspace/components/hakumenu/HakuMenuAttachedFlare.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuRoot.qml | qml/hakuspace/components/hakumenu/HakuMenuRoot.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/settings/BluetoothSettingsPage.qml | qml/hakuspace/components/settings/BluetoothSettingsPage.qml | settings | adopted |
| src/home/.config/quickshell/hakuspace/components/settings/DisplaySettingsPage.qml | qml/hakuspace/components/settings/DisplaySettingsPage.qml | settings | adopted |
| src/home/.config/quickshell/hakuspace/components/settings/GeneralSettingsForm.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/IdleTimeline.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/PowerSessionSettingsPage.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsAccentControl.qml | qml/hakuspace/components/settings/SettingsAccentControl.qml | settings | adopted |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsActionButton.qml | qml/hakuspace/components/settings/SettingsActionButton.qml | settings | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsChoiceOptionContent.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsChoiceRow.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsDurationField.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsSidebar.qml | outside port | bar, settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |

All 73 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- src/home/.config/hypr/config/keybinding.lua: 74 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuRoot.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/ipc/UtilityIpc.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [dd972a78f96d](https://github.com/hakuimaku/hakuspace/commit/dd972a78f96d07aaabb1ed7cd8d97e688d0aa968) — hakuimaku: core(hyprland): expand floating windows when Hyprbar is hidden
- [64a6f71495d7](https://github.com/hakuimaku/hakuspace/commit/64a6f71495d7c52bd008a073d793f86454885a1a) — hakuimaku: core(appearance): add per-mode visual ecosystem toggle
- [aa83b73347c1](https://github.com/hakuimaku/hakuspace/commit/aa83b73347c1868655903a1bffd3ff0adb75d821) — hakuimaku: hikai: make settings and agent layers persistent across overlays
- [2ce018d63a8f](https://github.com/hakuimaku/hakuspace/commit/2ce018d63a8fdd135aa8a8b1c7945ee4459b5a20) — hakuimaku: hikai(settings): add wifi, bluetooth, sound, display and accent controls
- [f2ed2ab6c465](https://github.com/hakuimaku/hakuspace/commit/f2ed2ab6c465f09a6ed478e8f738f19b3e66eba0) — hakuimaku: test(settings): update expected preference schema value in schema backend test
- [cffa9441f5e6](https://github.com/hakuimaku/hakuspace/commit/cffa9441f5e67d6cd031a5c8911e50356d6ff9d9) — hakuimaku: core(appearance): add per-component visual ecosystem and manual theme setters
- [d0eb76cd7586](https://github.com/hakuimaku/hakuspace/commit/d0eb76cd7586ad6cd15d71fab6efd5f917189e25) — hakuimaku: classic(theme): add visual ecosystem component toggles to rofi menu
- [554133826523](https://github.com/hakuimaku/hakuspace/commit/554133826523a60e9a65d898a0717d594abe5b19) — hakuimaku: hikai(settings): add ecosystem and wm tabs, polish controls and dropdown token
- [dd2450dd0da4](https://github.com/hakuimaku/hakuspace/commit/dd2450dd0da4581953e5abd95abfaa05f42aabc3) — hakuimaku: hikai(hakumenu): add performance tab pin button to keep menu open on exit
- [c1249e63110f](https://github.com/hakuimaku/hakuspace/commit/c1249e63110f307162fcacc33e80c6298a4353a9) — hakuimaku: hyprland: enable blur xray and reduce haze passes and size
- [0c8feb3a73ab](https://github.com/hakuimaku/hakuspace/commit/0c8feb3a73ab63f2deec3e766dfde5e64c103e64) — hakuimaku: fix(tests): update expected preference schema value in SettingsProtocolTests
- [40e6473e97c6](https://github.com/hakuimaku/hakuspace/commit/40e6473e97c6bbd9863805e61b1d1d523347121c) — hakuimaku: hikai: scope workarea edge border and shadow to RoundedScreen
- [a98bf09fb4bd](https://github.com/hakuimaku/hakuspace/commit/a98bf09fb4bd549434b3e65d560e40bba764ae7f) — hakuimaku: hikai(notifications): show red notification dot on all status bars
- [e1a818314ea0](https://github.com/hakuimaku/hakuspace/commit/e1a818314ea02bc75058dd7ddace91498b05df7d) — hakuimaku: hikai(settings): add hyprbar color mode option in wm tab
- [703db9c0bbf3](https://github.com/hakuimaku/hakuspace/commit/703db9c0bbf364e38be4510d008b1ead62be2c2d) — hakuimaku: core(theme): cap HLS saturation by seed chroma
- [cf1ecc0b8299](https://github.com/hakuimaku/hakuspace/commit/cf1ecc0b8299271bbe594de0136aefc7ae2a0c44) — hakuimaku: core(hyprland): use neutral ink tokens for hikai titlebar text
- [db9f3cc244ec](https://github.com/hakuimaku/hakuspace/commit/db9f3cc244ec56dcd8be2e94c86dfa33646dd888) — hakuimaku: hikai(theme): update workarea border properties to use color values instead of opacity
- [c910553f32da](https://github.com/hakuimaku/hakuspace/commit/c910553f32dac8e134cf618294c75d1f8c917d7d) — hakuimaku: core(appearance): unify visual ecosystem settings across hikai and classic
- [d92bbcafa275](https://github.com/hakuimaku/hakuspace/commit/d92bbcafa275f37fb81106434069e1e1ddf7cff1) — hakuimaku: hyprland: darken hyprbar control buttons in light mode
- [ed1f5271d214](https://github.com/hakuimaku/hakuspace/commit/ed1f5271d21405351087d6c6fa3538f814a2daa7) — hakuimaku: README: add troubleshooting note for dark band issue with Hyprland windows

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
