## Upstream update: hakuspace

- [hakuimaku/hakuspace](https://github.com/hakuimaku/hakuspace): [ac92aef823f1 → f8748eae4151](https://github.com/hakuimaku/hakuspace/compare/ac92aef823f1e54854f447a4b00846f973a2926d...f8748eae41511ca8aea246ffdeb59996e14ebf1c)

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

- Upstream changed the source of Ryoku adapter qml/hakuspace/services/DockApps.qml: src/home/.config/quickshell/hakuspace/services/DockApps.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/WindowNavigator.qml: src/home/.config/quickshell/hakuspace/services/WindowNavigator.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/qmldir: src/home/.config/quickshell/hakuspace/services/qmldir (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)

### Adopted upstream files

- qml/hakuspace/components/AppBarPreviewPanel.qml
- qml/hakuspace/components/appbar/AppBarPreviewStrip.qml
- qml/hakuspace/components/appbar/AppBarWindowCard.qml
- qml/hakuspace/services/AppBarPreviewService.qml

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
| src/core/classic/appbar_layer.py | outside port | bar | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/appbar_preview.py | outside port | bar | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/wlr_toplevel.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_minimize.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/hyprland_window_policy.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/home/.config/hypr/config/keybinding.lua | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/quickshell/hakuspace/components/AppBarPreviewPanel.qml | qml/hakuspace/components/AppBarPreviewPanel.qml | bar | adopted |
| src/home/.config/quickshell/hakuspace/components/DockBar.qml | qml/hakuspace/components/DockBar.qml | bar, dock | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/EphemeralSurfaces.qml | outside port | shared | excluded: Ryoku hosts each part from its own entry (qml/components/bar/hakuspace and qml/components/&lt;kind&gt;/&lt;id&gt;, with the floating utilities in qml/components/shared/Utilities.qml), so the upstream ShellRoot and its per-screen surface list are not loaded. |
| src/home/.config/quickshell/hakuspace/components/Taskbar.qml | qml/hakuspace/components/Taskbar.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/WindowNavigatorOverlay.qml | qml/hakuspace/components/WindowNavigatorOverlay.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarContent.qml | qml/hakuspace/components/appbar/AppBarContent.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarMenuContent.qml | qml/hakuspace/components/appbar/AppBarMenuContent.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarPreviewStrip.qml | qml/hakuspace/components/appbar/AppBarPreviewStrip.qml | bar | adopted |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarWindowCard.qml | qml/hakuspace/components/appbar/AppBarWindowCard.qml | bar | adopted |
| src/home/.config/quickshell/hakuspace/components/base/FlarePanelWindow.qml | qml/hakuspace/components/base/FlarePanelWindow.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dock/DockItem.qml | qml/hakuspace/components/dock/DockItem.qml | dock | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuTrigger.qml | qml/hakuspace/components/hakumenu/HakuMenuTrigger.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/windownav/QuickSwitcher.qml | qml/hakuspace/components/windownav/QuickSwitcher.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/windownav/WindowNavigatorGeometry.js | qml/hakuspace/components/windownav/WindowNavigatorGeometry.js | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/windownav/WindowPreview.qml | qml/hakuspace/components/windownav/WindowPreview.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/services/AppBarPreviewService.qml | qml/hakuspace/services/AppBarPreviewService.qml | bar, services | adopted |
| src/home/.config/quickshell/hakuspace/services/DockAppModel.js | qml/hakuspace/services/DockAppModel.js | dock, services | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/services/DockApps.qml | qml/hakuspace/services/DockApps.qml | dock, services | Ryoku adapter |
| src/home/.config/quickshell/hakuspace/services/UiState.qml | qml/hakuspace/services/UiState.qml | services | conflict |
| src/home/.config/quickshell/hakuspace/services/WM/HyprlandBackend.qml | outside port | services | excluded: Compositor backends that talk to Hyprland, niri, Mango and ext-workspace directly. Ryoku&#x27;s Wm facade feeds the WM adapter on every compositor. |
| src/home/.config/quickshell/hakuspace/services/WindowNavigator.qml | qml/hakuspace/services/WindowNavigator.qml | services | Ryoku adapter |
| src/home/.config/quickshell/hakuspace/services/WindowNavigatorModel.js | qml/hakuspace/services/WindowNavigatorModel.js | services | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/services/qmldir | qml/hakuspace/services/qmldir | services | Ryoku adapter |
| tests/test_hyprland_mode.py | outside port | shared | outside port |
| src/home/.config/quickshell/hakuspace/services/HyprlandWindowActions.qml | qml/hakuspace/services/HyprlandWindowActions.qml | services | conflict |
| src/home/.config/quickshell/hakuspace/services/WindowModeSettings.qml | qml/hakuspace/services/WindowModeSettings.qml | settings, services | conflict |

### Changed shortcut definitions

- src/home/.config/hypr/config/keybinding.lua: 74 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/services/WindowNavigator.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [716dc4a503c9](https://github.com/hakuimaku/hakuspace/commit/716dc4a503c95ceac2196400ac43b998e54d5c30) — hakuimaku: core(hyprland): keep titlebars on all floating windows and fix minimize button
- [967c9cb6059d](https://github.com/hakuimaku/hakuspace/commit/967c9cb6059d44e9bf0dc9e8b6d210ae5ddfe4e6) — hakuimaku: classic(appbar): add window preview popover, hover-to-peek and nav
- [33d1342424e1](https://github.com/hakuimaku/hakuspace/commit/33d1342424e16b4cf39e07b7d32cb50b40651a23) — hakuimaku: hikai(appbar): add floating window previews, hover-to-peek and nav
- [a96d68624cab](https://github.com/hakuimaku/hakuspace/commit/a96d68624cab66bfd68f81f28adb0e7e0012e08a) — hakuimaku: hikai(windownav): add thumbnails to alt-tab and flush textures
- [12c8a684966e](https://github.com/hakuimaku/hakuspace/commit/12c8a684966e6ece52ff0eb4715d5cdeb125a364) — hakuimaku: core(hyprland): add drag-to-edge snap and restore titlebar on refloat
- [be8402f764d6](https://github.com/hakuimaku/hakuspace/commit/be8402f764d6cf573ae1084c04665f636f4931fe) — hakuimaku: hikai(hakumenu): suppress top-edge trigger during window drags
- [8ea0825688d9](https://github.com/hakuimaku/hakuspace/commit/8ea0825688d91b82ee6ae4d225d34d3221290b3f) — hakuimaku: hikai(navigator): enlarge switcher grid and broaden alt release
- [3e7db6be282d](https://github.com/hakuimaku/hakuspace/commit/3e7db6be282dbe98776b04d303614d189e985198) — hakuimaku: hyprland: add titlebar toggle keybind and alt-release watchdog
- [d55abef8fb71](https://github.com/hakuimaku/hakuspace/commit/d55abef8fb711b181e8e10d59b257b4b3fcb7056) — hakuimaku: README: document hyprland floating mode features and keybinds
- [84ee66c3c9f4](https://github.com/hakuimaku/hakuspace/commit/84ee66c3c9f42e81cd652d909789a3b18d50dfc9) — hakuimaku: core(hyprland): suspend and restore sibling fullscreen on focus
- [c0effb522e53](https://github.com/hakuimaku/hakuspace/commit/c0effb522e53dad4a8f63b098c108a34bcd74cd2) — hakuimaku: hikai(windownav): preserve client fullscreen state on switch
- [f8748eae4151](https://github.com/hakuimaku/hakuspace/commit/f8748eae41511ca8aea246ffdeb59996e14ebf1c) — hakuimaku: hikai(dock): keep autohide dock compact when maximized

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
