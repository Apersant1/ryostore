## Upstream update: hakuspace

- [hakuimaku/hakuspace](https://github.com/hakuimaku/hakuspace): [9b48bbc76706 → ac92aef823f1](https://github.com/hakuimaku/hakuspace/compare/9b48bbc767065fc08e6eb969f078cbb73e1c2f8d...ac92aef823f1e54854f447a4b00846f973a2926d)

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

### Warnings

- Upstream changed the source of Ryoku adapter qml/hakuspace/services/Cava.qml: src/home/.config/quickshell/hakuspace/services/Cava.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/DockApps.qml: src/home/.config/quickshell/hakuspace/services/DockApps.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/ShellSettingsStore.qml: src/home/.config/quickshell/hakuspace/services/ShellSettingsStore.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/Theme.qml: src/home/.config/quickshell/hakuspace/services/Theme.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/WindowNavigator.qml: src/home/.config/quickshell/hakuspace/services/WindowNavigator.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/qmldir: src/home/.config/quickshell/hakuspace/services/qmldir (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)

### Adopted upstream files

- qml/hakuspace/components/WorkareaTooltipHost.qml
- qml/hakuspace/components/base/FloatingTooltip.qml
- qml/hakuspace/components/settings/WindowManagementCard.qml
- qml/hakuspace/components/hakumenu/ControlCenter.qml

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
| .gitignore | outside port | shared | excluded: Repository metadata. |
| docs/core/hyprland-floating.md | outside port | shared | excluded: Upstream documentation and screenshots; README.md credits the project and links them. |
| docs/hikai.md | outside port | shared | excluded: Upstream documentation and screenshots; README.md credits the project and links them. |
| docs/vietnamese/hikai.md | outside port | shared | excluded: Upstream documentation and screenshots; README.md credits the project and links them. |
| rollback.sh | outside port | shared | excluded: Installer, updater and packaging; the Ryoku store installs the item. |
| src/core/.hakuspace-core.json | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/.hakuspace-settings-owner.json | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/.hakuspace-settings.json | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/appbar_layer.py | outside port | bar | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/hm_setting.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/window_mode_settings.py | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/hikai_settings_ctl.py | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/apply_style.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/gen_style.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_minimize.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_mode_ctl.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_mode_ctl.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_titlebar_style.py | outside port | bar | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_window_policy.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/session_start.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/home/.config/hypr/config/keybinding.lua | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/quickshell/hakuspace/components/DockBar.qml | qml/hakuspace/components/DockBar.qml | bar, dock | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/EphemeralSurfaces.qml | outside port | shared | excluded: Ryoku hosts each part from its own entry (qml/components/bar/hakuspace and qml/components/&lt;kind&gt;/&lt;id&gt;, with the floating utilities in qml/components/shared/Utilities.qml), so the upstream ShellRoot and its per-screen surface list are not loaded. |
| src/home/.config/quickshell/hakuspace/components/LeftBar.qml | qml/hakuspace/components/LeftBar.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/LevelOsdOverlay.qml | qml/hakuspace/components/LevelOsdOverlay.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/NavigationPanel.qml | qml/hakuspace/components/NavigationPanel.qml | shared | conflict |
| src/home/.config/quickshell/hakuspace/components/NotificationPopup.qml | outside port | shared | excluded: Upstream&#x27;s own popup stack. Ryoku keeps the notification server and the popup column; the hakuspace-notification contribution draws each banner with upstream&#x27;s NotificationCard. |
| src/home/.config/quickshell/hakuspace/components/NotificationPopupFlare.qml | outside port | shared | excluded: Upstream&#x27;s own popup stack. Ryoku keeps the notification server and the popup column; the hakuspace-notification contribution draws each banner with upstream&#x27;s NotificationCard. |
| src/home/.config/quickshell/hakuspace/components/RoundedScreen.qml | qml/hakuspace/components/RoundedScreen.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/Taskbar.qml | qml/hakuspace/components/Taskbar.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/TopBar.qml | qml/hakuspace/components/TopBar.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/WindowNavigatorOverlay.qml | qml/hakuspace/components/WindowNavigatorOverlay.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/WorkareaTooltipHost.qml | qml/hakuspace/components/WorkareaTooltipHost.qml | shared | adopted |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarContent.qml | qml/hakuspace/components/appbar/AppBarContent.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarTooltip.qml | qml/hakuspace/components/appbar/AppBarTooltip.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/bar/LeftStatusModules.qml | qml/hakuspace/components/bar/LeftStatusModules.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/bar/StatusModules.qml | qml/hakuspace/components/bar/StatusModules.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/bar/TrayMenuController.qml | qml/hakuspace/components/bar/TrayMenuController.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/base/FlarePanelWindow.qml | qml/hakuspace/components/base/FlarePanelWindow.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/base/FloatingTooltip.qml | qml/hakuspace/components/base/FloatingTooltip.qml | shared | adopted |
| src/home/.config/quickshell/hakuspace/components/base/TooltipLayer.qml | qml/hakuspace/components/base/TooltipLayer.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardBioWidget.qml | qml/hakuspace/components/dashboard/DashboardBioWidget.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardFlareSurface.qml | qml/hakuspace/components/dashboard/DashboardFlareSurface.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardTooltipLayer.qml | qml/hakuspace/components/dashboard/DashboardTooltipLayer.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dock/DockFlareSurface.qml | qml/hakuspace/components/dock/DockFlareSurface.qml | dock | merged; local changes preserved |

All 80 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- src/home/.config/hypr/config/keybinding.lua: 73 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/components/NavigationPanel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/components/wallpaper/WallpaperBrowser.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/services/WindowNavigator.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [728fb7cce1ed](https://github.com/hakuimaku/hakuspace/commit/728fb7cce1ede25c81090f58da6f33747efc5d8d) — hakuimaku: hikai: add workarea edge border and shadow for frame and flare surfaces
- [fd8613c6ef6c](https://github.com/hakuimaku/hakuspace/commit/fd8613c6ef6c6f18d96711d3ec28a362d7fd70ba) — hakuimaku: hikai: replace flare MultiEffect shadows with zero-FBO vector strokes
- [64292ac9dc1b](https://github.com/hakuimaku/hakuspace/commit/64292ac9dc1b015e77e9a72c8e7ee1450861724b) — hakuimaku: hikai: reduce idle surface footprint and standardize tooltip policy
- [20e1e66572df](https://github.com/hakuimaku/hakuspace/commit/20e1e66572dfdf95bd0f12d23b545daea411ac4a) — hakuimaku: feat(hyprland): add opt-in floating window mode
- [47ad4b2ab227](https://github.com/hakuimaku/hakuspace/commit/47ad4b2ab227263ba3b0c8786449d271880ee9de) — hakuimaku: hikai(theme): add window titlebar button color tokens
- [519b35c8238f](https://github.com/hakuimaku/hakuspace/commit/519b35c8238fbd621a52486242dea38315b20bc5) — hakuimaku: core(hyprland): refine floating mode titlebar, snap, maximize, and geometry
- [227a845996b3](https://github.com/hakuimaku/hakuspace/commit/227a845996b34147ff57bdc1f43cc09fee49730e) — hakuimaku: hikai(settings): remove routine autosave status messages
- [217d28fe054c](https://github.com/hakuimaku/hakuspace/commit/217d28fe054c097533b8cf7a54fa1eb1d62ac872) — hakuimaku: hikai(dock): expand dockbar full width on maximized windows
- [d62edd60c954](https://github.com/hakuimaku/hakuspace/commit/d62edd60c954ae4d5af1f3d0dd2000d20b2cc495) — hakuimaku: hikai(leftbar): align side flares and modules to bottom inset
- [b10afa4a034b](https://github.com/hakuimaku/hakuspace/commit/b10afa4a034b98d5301a8d3565c8997b32d6048b) — hakuimaku: hikai(navigator): speed up alt-tab focus and activation
- [5df8a2f7dc9e](https://github.com/hakuimaku/hakuspace/commit/5df8a2f7dc9ec10a25b76478ae51618a155117f2) — hakuimaku: hyprland: cache shell backend in window navigator keybind
- [c88bba461820](https://github.com/hakuimaku/hakuspace/commit/c88bba4618206aa9de98b8ceaead81c9c59b9a08) — hakuimaku: core(hyprland): add floating mode policy and titlebar unit tests
- [ac92aef823f1](https://github.com/hakuimaku/hakuspace/commit/ac92aef823f1e54854f447a4b00846f973a2926d) — hakuimaku: hikai(settings): update preference schema version in protocol test

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
