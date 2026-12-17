## Upstream update: hakuspace

- [hakuimaku/hakuspace](https://github.com/hakuimaku/hakuspace): [1376199a7aa4 → 9b48bbc76706](https://github.com/hakuimaku/hakuspace/compare/1376199a7aa4dd641533b3344a33e61b59570e3d...9b48bbc767065fc08e6eb969f078cbb73e1c2f8d)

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

### Warnings

- Upstream changed the source of Ryoku adapter qml/hakuspace/services/Theme.qml: src/home/.config/quickshell/hakuspace/services/Theme.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)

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
| docs/management.md | outside port | shared | excluded: Upstream documentation and screenshots; README.md credits the project and links them. |
| docs/vietnamese/VN_management.md | outside port | shared | excluded: Upstream documentation and screenshots; README.md credits the project and links them. |
| src/core/hikai/hikai_settings_ctl.py | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/clipboard_ctl.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/record_ctl.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/shared/session_start.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/home/.config/hypr/config/autostart.lua | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/labwc/autostart | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/mango/autostart.conf | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/niri/autostart.kdl | outside port | shared | excluded: Compositor configuration and keymaps; Ryoku never installs an upstream keymap or compositor config. |
| src/home/.config/quickshell/hakuspace/components/NavigationPanel.qml | qml/hakuspace/components/NavigationPanel.qml | shared | conflict |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/RecordSourcePage.qml | outside port | shared | excluded: Action layer pages that drive upstream-only scripts: Classic/Hikai backend switching, login-shell switching, Waybar themes, niri animation config, accent/font/size theming, desktop shortcuts and recorder source listing. Ryoku&#x27;s Settings › Appearance › Style owns colours, light/dark and fonts; Ryoku owns compositor config. |
| src/home/.config/quickshell/hakuspace/components/hakumenu/ControlCenter.qml | qml/hakuspace/components/hakumenu/ControlCenter.qml | shared | conflict |
| src/home/.config/quickshell/hakuspace/components/hakumenu/ControlSlider.qml | qml/hakuspace/components/hakumenu/ControlSlider.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/ControlTooltip.qml | qml/hakuspace/components/hakumenu/ControlTooltip.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuAttachedFlare.qml | qml/hakuspace/components/hakumenu/HakuMenuAttachedFlare.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuContent.qml | qml/hakuspace/components/hakumenu/HakuMenuContent.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuGeometry.js | qml/hakuspace/components/hakumenu/HakuMenuGeometry.js | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuRoot.qml | qml/hakuspace/components/hakumenu/HakuMenuRoot.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/settings/HakuMenuAnimationPreview.qml | qml/hakuspace/components/settings/HakuMenuAnimationPreview.qml | settings | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/config/Design.qml | qml/hakuspace/config/Design.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/config/SettingsCatalog.js | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/config/UiCatalog.js | qml/hakuspace/config/UiCatalog.js | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/services/Theme.qml | qml/hakuspace/services/Theme.qml | services | Ryoku adapter |
| src/home/.config/quickshell/hakuspace/services/UiState.qml | qml/hakuspace/services/UiState.qml | services | conflict |
| tests/test_settings_visual.py | outside port | settings | outside port |

### Changed shortcut definitions

- src/home/.config/quickshell/hakuspace/components/NavigationPanel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuRoot.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [f7ed9d273fdc](https://github.com/hakuimaku/hakuspace/commit/f7ed9d273fdcbf289b5b1563812f095e5a056797) — hakuimaku: feat(hakumenu): move sidebar controls into the Hub tab
- [fc307d2cefe6](https://github.com/hakuimaku/hakuspace/commit/fc307d2cefe65a4381873618061ae52fb7a48ab3) — hakuimaku: core(record): include source labels, ports, and default state in json
- [df6a946e14d7](https://github.com/hakuimaku/hakuspace/commit/df6a946e14d742da8072f23e2c2bb6bfa10de4a6) — hakuimaku: hikai(record): display human-readable microphone labels and default state
- [9b48bbc76706](https://github.com/hakuimaku/hakuspace/commit/9b48bbc767065fc08e6eb969f078cbb73e1c2f8d) — hakuimaku: feat(session): unify autostart across compositors

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
