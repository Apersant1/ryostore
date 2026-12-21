## Upstream update: hakuspace

- [hakuimaku/hakuspace](https://github.com/hakuimaku/hakuspace): [ed1f5271d214 → 35f827950532](https://github.com/hakuimaku/hakuspace/compare/ed1f5271d21405351087d6c6fa3538f814a2daa7...35f827950532ccc6108affde7b711b20e27f9fc5)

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
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/ShellSettingsStore.qml: src/home/.config/quickshell/hakuspace/services/ShellSettingsStore.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)

### Adopted upstream files

- qml/hakuspace/services/agent-repo.sh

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
| scripts/core_metadata.py | outside port | shared | excluded: Installer, updater and packaging; the Ryoku store installs the item. |
| src/core/.hakuspace-core.json | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/.hakuspace-settings-owner.json | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/.hakuspace-settings-providers.json | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/.hakuspace-settings.json | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/classic/appbar_layer.py | outside port | bar | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/dock_icon_watch.py | outside port | dock | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/hikai_agent_ctl.py | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/hikai_agent_settings_ctl.py | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/hikai_settings_ctl.py | outside port | settings | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/core/hikai/sysstats_snapshot.sh | outside port | shared | excluded: Headless backend scripts behind upstream&#x27;s QML. Ryoku&#x27;s daemon and shell services supply the data, and the adapters under adapters/ call them; the item ships no scripts. |
| src/home/.config/quickshell/hakuspace/components/AgentPanel.qml | qml/hakuspace/components/AgentPanel.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/SettingsPanel.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/agent/AgentBackground.qml | qml/hakuspace/components/agent/AgentBackground.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/agent/AgentOutcomeDetails.qml | qml/hakuspace/components/agent/AgentOutcomeDetails.qml | shared | deleted upstream |
| src/home/.config/quickshell/hakuspace/components/agent/AgentSurface.qml | qml/hakuspace/components/agent/AgentSurface.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/agent/ChatText.js | qml/hakuspace/components/agent/ChatText.js | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarMenuContent.qml | qml/hakuspace/components/appbar/AppBarMenuContent.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/appbar/AppBarWindowCard.qml | qml/hakuspace/components/appbar/AppBarWindowCard.qml | bar | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dock/DockItem.qml | qml/hakuspace/components/dock/DockItem.qml | dock | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/settings/AgentSettingsPage.qml | qml/hakuspace/components/settings/AgentSettingsPage.qml | settings | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/settings/GeneralSettingsForm.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsCategoryPage.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/settings/SettingsSlider.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/windownav/QuickSwitcher.qml | qml/hakuspace/components/windownav/QuickSwitcher.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/windownav/WindowCard.qml | qml/hakuspace/components/windownav/WindowCard.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/windownav/WindowPreview.qml | qml/hakuspace/components/windownav/WindowPreview.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/config/Defaults.js | qml/hakuspace/config/Defaults.js | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/config/SettingsCatalog.js | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/services/AgentService.qml | qml/hakuspace/services/AgentService.qml | services | conflict |
| src/home/.config/quickshell/hakuspace/services/AgentSettingsStore.qml | qml/hakuspace/services/AgentSettingsStore.qml | settings, services | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/services/DockAppModel.js | qml/hakuspace/services/DockAppModel.js | dock, services | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/services/DockApps.qml | qml/hakuspace/services/DockApps.qml | dock, services | Ryoku adapter |
| src/home/.config/quickshell/hakuspace/services/SettingsCoordinator.qml | outside port | settings, services | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/services/ShellSettingsStore.qml | qml/hakuspace/services/ShellSettingsStore.qml | settings, services | Ryoku adapter |
| src/home/.config/quickshell/hakuspace/services/UiState.qml | qml/hakuspace/services/UiState.qml | services | conflict |
| src/home/.config/quickshell/hakuspace/services/WindowNavigatorModel.js | qml/hakuspace/services/WindowNavigatorModel.js | services | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/services/agent-repo.sh | qml/hakuspace/services/agent-repo.sh | services | adopted |
| tests/agent_fixture.qml | outside port | shared | outside port |
| tests/test_agent_settings_confirmation.py | outside port | settings | outside port |
| tests/test_settings_agent.py | outside port | settings | outside port |
| tests/test_settings_protocol.py | outside port | settings | outside port |
| tests/test_tensey_agent.py | outside port | shared | outside port |
| src/home/.config/quickshell/hakuspace/services/HyprlandWindowActions.qml | qml/hakuspace/services/HyprlandWindowActions.qml | services | conflict |

All 46 file changes are retained in `data/upstream/report.json`.

### Contributor credit

Upstream commits (original authors and links):

- [1eb9f896493c](https://github.com/hakuimaku/hakuspace/commit/1eb9f896493c3eeccc464fe9588fcca4013b5255) — hakuimaku: hikai(dock): improve app desktop entry and icon fallback resolution
- [e79aee4ae47a](https://github.com/hakuimaku/hakuspace/commit/e79aee4ae47a6365e3e94673e1f10d30b363be86) — hakuimaku: classic(appbar): improve desktop entry and icon fallback resolution
- [8b2b6fab62f6](https://github.com/hakuimaku/hakuspace/commit/8b2b6fab62f69a6487def78c650609c7549d4299) — hakuimaku: feat(hikai): integrate optional Tensey Agent from a user-managed checkout
- [5eda7d16165b](https://github.com/hakuimaku/hakuspace/commit/5eda7d16165bf5fa866f8e54110830647cc54da4) — hakuimaku: feat(hikai): refine Agent controls and add runtime telemetry
- [35f827950532](https://github.com/hakuimaku/hakuspace/commit/35f827950532ccc6108affde7b711b20e27f9fc5) — hakuimaku: feat(hikai): refine Agent chat and conversation workflows

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
