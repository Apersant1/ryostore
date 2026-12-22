## Upstream update: hakuspace

- [hakuimaku/hakuspace](https://github.com/hakuimaku/hakuspace): [35f827950532 → 562cdae4c45d](https://github.com/hakuimaku/hakuspace/compare/35f827950532ccc6108affde7b711b20e27f9fc5...562cdae4c45d918fa57276db0070256f5f1bc7ff)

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
- [ ] qml/hakuspace/components/actionmenu/pages/ThemeAccentPage.qml (src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ThemeAccentPage.qml): overlapping upstream and local edits
- [ ] qml/hakuspace/components/lock/LockSurface.qml (src/home/.config/quickshell/hakuspace/components/lock/LockSurface.qml): overlapping upstream and local edits

### Warnings

- Upstream changed the source of Ryoku adapter qml/hakuspace/components/actionmenu/pages/ThemeFontPage.qml: src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ThemeFontPage.qml (Ryoku seam: HakuSpace&#x27;s font family and size are the item&#x27;s own settings, so the Theme page&#x27;s font rows open them in Hub instead of listing fc-list&#x27;s fonts.)
- Upstream changed the source of Ryoku adapter qml/hakuspace/components/actionmenu/pages/ThemeFontSizePage.qml: src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ThemeFontSizePage.qml (Ryoku seam: HakuSpace&#x27;s font family and size are the item&#x27;s own settings, so the Theme page&#x27;s font rows open them in Hub instead of listing fc-list&#x27;s fonts.)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/Theme.qml: src/home/.config/quickshell/hakuspace/services/Theme.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)
- Upstream changed the source of Ryoku adapter qml/hakuspace/services/UserIdentity.qml: src/home/.config/quickshell/hakuspace/services/UserIdentity.qml (Ryoku seam: replaces the upstream file with Ryoku services (see its header comment).)

### Adopted upstream files

- qml/hakuspace/components/ui/Badge.qml
- qml/hakuspace/components/ui/Banner.qml
- qml/hakuspace/components/ui/Button.qml
- qml/hakuspace/components/ui/Card.qml
- qml/hakuspace/components/ui/Dropdown.qml
- qml/hakuspace/components/ui/README.md
- qml/hakuspace/components/ui/ScrollBar.qml
- qml/hakuspace/components/ui/SearchField.qml
- qml/hakuspace/components/ui/SegmentedControl.qml
- qml/hakuspace/components/ui/Slider.qml
- qml/hakuspace/components/ui/Switch.qml
- qml/hakuspace/components/ui/TextField.qml
- qml/hakuspace/components/ui/Tooltip.qml
- qml/hakuspace/components/ui/qmldir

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
| src/home/.config/quickshell/hakuspace/components/SettingsPanel.qml | outside port | settings | excluded: Upstream&#x27;s Settings panel and its script-backed stores. Ryoku Hub renders data/settings/hakuspace-settings.json, written from SettingsCatalog.js&#x27;s shell preferences. |
| src/home/.config/quickshell/hakuspace/components/TopModule.qml | qml/hakuspace/components/TopModule.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/actionmenu/ActionMenuButton.qml | qml/hakuspace/components/actionmenu/ActionMenuButton.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/actionmenu/ActionMenuPage.qml | qml/hakuspace/components/actionmenu/ActionMenuPage.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/actionmenu/ActionMenuScrollBar.qml | qml/hakuspace/components/actionmenu/ActionMenuScrollBar.qml | bar | deleted upstream |
| src/home/.config/quickshell/hakuspace/components/actionmenu/ActionMenuSurface.qml | qml/hakuspace/components/actionmenu/ActionMenuSurface.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/BackendPage.qml | outside port | shared | excluded: Action layer pages that drive upstream-only scripts: Classic/Hikai backend switching, login-shell switching, Waybar themes, niri animation config, accent/font/size theming, desktop shortcuts and recorder source listing. Ryoku&#x27;s Settings › Appearance › Style owns colours, light/dark and fonts; Ryoku owns compositor config. |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ClipboardPage.qml | qml/hakuspace/components/actionmenu/pages/ClipboardPage.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/EmojiPage.qml | outside port | shared | excluded: Reached only through upstream&#x27;s IPC (emoji_menu.sh) and reads rofi-emoji&#x27;s database; Ryoku&#x27;s clipboard history covers copying. |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ExitPage.qml | qml/hakuspace/components/actionmenu/pages/ExitPage.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/NiriAnimationOptionPage.qml | outside port | shared | excluded: Action layer pages that drive upstream-only scripts: Classic/Hikai backend switching, login-shell switching, Waybar themes, niri animation config, accent/font/size theming, desktop shortcuts and recorder source listing. Ryoku&#x27;s Settings › Appearance › Style owns colours, light/dark and fonts; Ryoku owns compositor config. |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/PowerPage.qml | qml/hakuspace/components/actionmenu/pages/PowerPage.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/RecordSourcePage.qml | outside port | shared | excluded: Action layer pages that drive upstream-only scripts: Classic/Hikai backend switching, login-shell switching, Waybar themes, niri animation config, accent/font/size theming, desktop shortcuts and recorder source listing. Ryoku&#x27;s Settings › Appearance › Style owns colours, light/dark and fonts; Ryoku owns compositor config. |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ShellPage.qml | outside port | shared | excluded: Action layer pages that drive upstream-only scripts: Classic/Hikai backend switching, login-shell switching, Waybar themes, niri animation config, accent/font/size theming, desktop shortcuts and recorder source listing. Ryoku&#x27;s Settings › Appearance › Style owns colours, light/dark and fonts; Ryoku owns compositor config. |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ThemeAccentPage.qml | qml/hakuspace/components/actionmenu/pages/ThemeAccentPage.qml | shared | conflict |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ThemeFontPage.qml | qml/hakuspace/components/actionmenu/pages/ThemeFontPage.qml | shared | Ryoku adapter |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ThemeFontSizePage.qml | qml/hakuspace/components/actionmenu/pages/ThemeFontSizePage.qml | shared | Ryoku adapter |
| src/home/.config/quickshell/hakuspace/components/actionmenu/pages/ThemeWaybarPage.qml | outside port | bar | excluded: Action layer pages that drive upstream-only scripts: Classic/Hikai backend switching, login-shell switching, Waybar themes, niri animation config, accent/font/size theming, desktop shortcuts and recorder source listing. Ryoku&#x27;s Settings › Appearance › Style owns colours, light/dark and fonts; Ryoku owns compositor config. |
| src/home/.config/quickshell/hakuspace/components/actionmenu/qmldir | qml/hakuspace/components/actionmenu/qmldir | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/agent/AgentSurface.qml | qml/hakuspace/components/agent/AgentSurface.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/base/HButton.qml | qml/hakuspace/components/base/HButton.qml | shared | deleted upstream |
| src/home/.config/quickshell/hakuspace/components/base/HPanel.qml | qml/hakuspace/components/base/HPanel.qml | shared | deleted upstream |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardAgendaCard.qml | qml/hakuspace/components/dashboard/DashboardAgendaCard.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardBioWidget.qml | qml/hakuspace/components/dashboard/DashboardBioWidget.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardClockCard.qml | qml/hakuspace/components/dashboard/DashboardClockCard.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardDeviceHubWidget.qml | qml/hakuspace/components/dashboard/DashboardDeviceHubWidget.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardMediaCard.qml | qml/hakuspace/components/dashboard/DashboardMediaCard.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/dashboard/DashboardProfileRail.qml | qml/hakuspace/components/dashboard/DashboardProfileRail.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/ControlCenter.qml | qml/hakuspace/components/hakumenu/ControlCenter.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/ControlSlider.qml | qml/hakuspace/components/hakumenu/ControlSlider.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/GeneralDivider.qml | qml/hakuspace/components/hakumenu/GeneralDivider.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/GeneralItemEditor.qml | qml/hakuspace/components/hakumenu/GeneralItemEditor.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/GeneralList.qml | qml/hakuspace/components/hakumenu/GeneralList.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuReturnControl.qml | qml/hakuspace/components/hakumenu/HakuMenuReturnControl.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuRoot.qml | qml/hakuspace/components/hakumenu/HakuMenuRoot.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/hakumenu/ThemeList.qml | qml/hakuspace/components/hakumenu/ThemeList.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/imageeditor/AvatarEditorOverlay.qml | outside port | shared | excluded: The image editor needs upstream&#x27;s ImageMagick backend (image_edit_ctl.py); Ryoku&#x27;s screenshot tools (Ryoshot) edit captures. |
| src/home/.config/quickshell/hakuspace/components/imageeditor/ImageEditorInspector.qml | outside port | shared | excluded: The image editor needs upstream&#x27;s ImageMagick backend (image_edit_ctl.py); Ryoku&#x27;s screenshot tools (Ryoshot) edit captures. |
| src/home/.config/quickshell/hakuspace/components/imageeditor/ImageEditorOverlay.qml | outside port | shared | excluded: The image editor needs upstream&#x27;s ImageMagick backend (image_edit_ctl.py); Ryoku&#x27;s screenshot tools (Ryoshot) edit captures. |
| src/home/.config/quickshell/hakuspace/components/imageeditor/ImageEditorToolbar.qml | outside port | bar | excluded: The image editor needs upstream&#x27;s ImageMagick backend (image_edit_ctl.py); Ryoku&#x27;s screenshot tools (Ryoshot) edit captures. |
| src/home/.config/quickshell/hakuspace/components/imageeditor/WallpaperEditorOverlay.qml | outside port | shared | excluded: The image editor needs upstream&#x27;s ImageMagick backend (image_edit_ctl.py); Ryoku&#x27;s screenshot tools (Ryoshot) edit captures. |
| src/home/.config/quickshell/hakuspace/components/lock/LockSurface.qml | qml/hakuspace/components/lock/LockSurface.qml | shared | conflict |
| src/home/.config/quickshell/hakuspace/components/motion/MorphButton.qml | qml/hakuspace/components/motion/MorphButton.qml | shared | merged; local changes preserved |
| src/home/.config/quickshell/hakuspace/components/motion/MorphIconButton.qml | qml/hakuspace/components/motion/MorphIconButton.qml | shared | deleted upstream |

All 102 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- src/home/.config/quickshell/hakuspace/components/hakumenu/HakuMenuRoot.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/home/.config/quickshell/hakuspace/components/wallpaper/WallpaperBrowser.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [b3c0eb1be985](https://github.com/hakuimaku/hakuspace/commit/b3c0eb1be985586ccf5c53a93b21caa93555815d) — hakuimaku: feat(hikai): show shared memory capacity and request usage
- [461634c8612e](https://github.com/hakuimaku/hakuspace/commit/461634c8612eeb2e397a5bd694c598c14945040a) — hakuimaku: feat(settings): add safety temperature warning seconds to settings
- [9d6c20f9a97c](https://github.com/hakuimaku/hakuspace/commit/9d6c20f9a97c0b7a4459c419f60fde0d34206b69) — hakuimaku: Show CPU thermal warnings and stop the Tensey model (#45)
- [711421e31972](https://github.com/hakuimaku/hakuspace/commit/711421e31972c5fe481d278e8b3bc5d7292e3baf) — hakuimaku: feat(hikai): integrate shared memory review and agent controls
- [d03bb05ea949](https://github.com/hakuimaku/hakuspace/commit/d03bb05ea949dace0019dceb738ed5444cbdb70e) — hakuimaku: hikai: consolidate shared UI kit and semantic theme tokens
- [74995d32964a](https://github.com/hakuimaku/hakuspace/commit/74995d32964ae39c8c1f86239244fc1efc5b2034) — hakuimaku: hikai: polish ink visual tokens, spacing, and live UI bugs
- [562cdae4c45d](https://github.com/hakuimaku/hakuspace/commit/562cdae4c45d918fa57276db0070256f5f1bc7ff) — hakuimaku: hikai: standardize slider dimensions and icon font tokens

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
