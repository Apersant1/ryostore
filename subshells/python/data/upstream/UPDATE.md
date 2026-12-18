## Upstream update: python

- [ilyamiro/serpantinum](https://github.com/ilyamiro/serpantinum): [8d9c1e3cf716 → 1d66ea8a6c1a](https://github.com/ilyamiro/serpantinum/compare/8d9c1e3cf71621e6291d764cd2f2def939d98866...1d66ea8a6c1ad083c06436241842225063590608)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Conflicts to resolve

Resolve each file by hand, then run `tools/upstream.py resolve python <file>`.

- [ ] qml/assets/languages/de.json (src/assets/languages/de.json): overlapping upstream and local edits
- [ ] qml/assets/languages/en.json (src/assets/languages/en.json): overlapping upstream and local edits
- [ ] qml/assets/languages/es.json (src/assets/languages/es.json): overlapping upstream and local edits
- [ ] qml/assets/languages/fr.json (src/assets/languages/fr.json): overlapping upstream and local edits
- [ ] qml/assets/languages/it.json (src/assets/languages/it.json): overlapping upstream and local edits
- [ ] qml/assets/languages/nl.json (src/assets/languages/nl.json): overlapping upstream and local edits
- [ ] qml/assets/languages/pl.json (src/assets/languages/pl.json): overlapping upstream and local edits
- [ ] qml/assets/languages/pt.json (src/assets/languages/pt.json): overlapping upstream and local edits
- [ ] qml/assets/languages/ru.json (src/assets/languages/ru.json): overlapping upstream and local edits
- [ ] qml/assets/languages/ua.json (src/assets/languages/ua.json): overlapping upstream and local edits
- [ ] qml/bar/Bar.qml (src/quickshell/bar/Bar.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/bar/BarModuleRegistry.qml (src/quickshell/bar/BarModuleRegistry.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/bat/BatFace.qml (src/quickshell/bar/faces/bat/BatFace.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/focus/FocusFace.qml (src/quickshell/bar/faces/focus/FocusFace.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/info/InfoFace.qml (src/quickshell/bar/faces/info/InfoFace.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/kb/KbFace.qml (src/quickshell/bar/faces/kb/KbFace.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/media/MediaFace.qml (src/quickshell/bar/faces/media/MediaFace.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/vis/VisFace.qml (src/quickshell/bar/faces/vis/VisFace.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/vol/VolFace.qml (src/quickshell/bar/faces/vol/VolFace.qml): overlapping upstream and local edits
- [ ] qml/bar/faces/wifi/WifiFace.qml (src/quickshell/bar/faces/wifi/WifiFace.qml): overlapping upstream and local edits
- [ ] qml/calendar/CalendarPopup.qml (src/quickshell/calendar/CalendarPopup.qml): overlapping upstream and local edits
- [ ] qml/dock/PythonDock.qml (src/quickshell/dock/Dock.qml): overlapping upstream and local edits
- [ ] qml/guide/AboutTab.qml (src/quickshell/guide/AboutTab.qml): overlapping upstream and local edits
- [ ] qml/guide/GuidePopup.qml (src/quickshell/guide/GuidePopup.qml): overlapping upstream and local edits
- [ ] qml/guide/OnScreenDisplayTab.qml (src/quickshell/guide/OnScreenDisplayTab.qml): overlapping upstream and local edits
- [ ] qml/guide/bar/general/BarGeneralState.qml (src/quickshell/guide/bar/general/BarGeneralState.qml): overlapping upstream and local edits
- [ ] qml/guide/bar/modules/BarModuleStyleCard.qml (src/quickshell/guide/bar/modules/BarModuleStyleCard.qml): overlapping upstream and local edits
- [ ] qml/guide/general/GeneralLocationSection.qml (src/quickshell/guide/general/GeneralLocationSection.qml): overlapping upstream and local edits
- [ ] qml/guide/general/GeneralTab.qml (src/quickshell/guide/general/GeneralTab.qml): overlapping upstream and local edits
- [ ] qml/guide/notifications/NotificationPositionRow.qml (src/quickshell/guide/notifications/NotificationPositionRow.qml): overlapping upstream and local edits
- [ ] qml/guide/theme/ThemePresetsSection.qml (src/quickshell/guide/theme/ThemePresetsSection.qml): overlapping upstream and local edits
- [ ] qml/guide/theme/ThemeTab.qml (src/quickshell/guide/theme/ThemeTab.qml): overlapping upstream and local edits
- [ ] qml/guide/theme/ThemeTabState.qml (src/quickshell/guide/theme/ThemeTabState.qml): overlapping upstream and local edits
- [ ] qml/guide/wellbeing/WellbeingBottomPanel.qml (src/quickshell/guide/wellbeing/WellbeingBottomPanel.qml): overlapping upstream and local edits
- [ ] qml/guide/wellbeing/WellbeingMidRow.qml (src/quickshell/guide/wellbeing/WellbeingMidRow.qml): overlapping upstream and local edits
- [ ] qml/guide/wellbeing/WellbeingState.qml (src/quickshell/guide/wellbeing/WellbeingState.qml): overlapping upstream and local edits
- [ ] qml/media/MusicBottomHeader.qml (src/quickshell/media/MusicBottomHeader.qml): overlapping upstream and local edits
- [ ] qml/media/MusicCover.qml (src/quickshell/media/MusicCover.qml): overlapping upstream and local edits
- [ ] qml/media/MusicEqView.qml (src/quickshell/media/MusicEqView.qml): overlapping upstream and local edits
- [ ] qml/media/MusicEqualizerState.qml (src/quickshell/media/MusicEqualizerState.qml): overlapping upstream and local edits
- [ ] qml/media/art_fetch.sh (src/quickshell/media/art_fetch.sh): overlapping upstream and local edits
- [ ] qml/media/equalizer.sh (src/quickshell/media/equalizer.sh): overlapping upstream and local edits
- [ ] qml/network/NetworkCoreLayer.qml (src/quickshell/network/NetworkCoreLayer.qml): overlapping upstream and local edits
- [ ] qml/network/NetworkPopup.qml (src/quickshell/network/NetworkPopup.qml): overlapping upstream and local edits
- [ ] qml/notifications/Notification.qml (src/quickshell/notifications/Notification.qml): overlapping upstream and local edits
- [ ] qml/notifications/NotificationManager.qml (src/quickshell/notifications/NotificationManager.qml): overlapping upstream and local edits
- [ ] qml/notifications/styles/MaterialDecor.qml (src/quickshell/notifications/styles/MaterialDecor.qml): overlapping upstream and local edits
- [ ] qml/quickactions/actions/DrawAction.qml (src/quickshell/quickactions/actions/DrawAction.qml): overlapping upstream and local edits
- [ ] qml/reusables/behavior/Draggable.qml (src/quickshell/reusables/behavior/Draggable.qml): overlapping upstream and local edits
- [ ] qml/reusables/display/FlipIcon.qml (src/quickshell/reusables/display/FlipIcon.qml): overlapping upstream and local edits
- [ ] qml/reusables/display/GlassFill.qml (src/quickshell/reusables/display/GlassFill.qml): not allowed by the store&#x27;s checks: repeating 450 ms Timer whose running (!rt.ready &amp;&amp; rt.resolveAttempts &lt; 24) is not bound to visibility or activity; gate it on visibility or activity, or list {&quot;item&quot;: &quot;subshells/python&quot;, &quot;check&quot;: &quot;timer&quot;, &quot;file&quot;: &quot;qml/reusables/display/GlassFill.qml&quot;, &quot;key&quot;: &quot;Timer@​1&quot;} with a reason in tools/behaviour-allowlist.json (Timer Timer@​1)
- [ ] qml/reusables/display/MarqueeText.qml (src/quickshell/reusables/display/MarqueeText.qml): overlapping upstream and local edits
- [ ] qml/reusables/display/NotificationBox.qml (src/quickshell/reusables/display/NotificationBox.qml): overlapping upstream and local edits
- [ ] qml/reusables/display/WallpaperBlur.qml (src/quickshell/reusables/display/WallpaperBlur.qml): overlapping upstream and local edits
- [ ] qml/reusables/display/focustimer/FocusPomodoroPanel.qml (src/quickshell/reusables/display/focustimer/FocusPomodoroPanel.qml): overlapping upstream and local edits
- [ ] qml/reusables/guide/SettingsRow.qml (src/quickshell/reusables/guide/SettingsRow.qml): overlapping upstream and local edits
- [ ] qml/reusables/inputs/Dropdown.qml (src/quickshell/reusables/inputs/Dropdown.qml): overlapping upstream and local edits
- [ ] qml/reusables/inputs/Input.qml (src/quickshell/reusables/inputs/Input.qml): overlapping upstream and local edits
- [ ] qml/reusables/inputs/LyricsPicker.qml (src/quickshell/reusables/inputs/LyricsPicker.qml): overlapping upstream and local edits
- [ ] qml/reusables/inputs/NumberSelector.qml (src/quickshell/reusables/inputs/NumberSelector.qml): overlapping upstream and local edits
- All 102 conflicts are retained in `data/upstream/report.json`.

### To fix before this can merge

`build.py --check` fails until these are gone.

- [ ] subshells/python/qml/guide/display/DisplayWidgetsState.qml:159: &#x27;Qt.resolvedUrl(&quot;../../widgets/&quot; + v.file)&#x27; may load each of qml/widgets/faces/calendar/CalendarCookie.qml, qml/widgets/faces/calendar/CalendarFace.qml, qml/widgets/faces/calendar/CalendarFaceMonth.qml and 14 more, which part &#x27;bar&#x27;, &#x27;clipboard/python-clipboard&#x27;, &#x27;desktopWidgets/python&#x27;, &#x27;dock/python&#x27;, &#x27;launcher/python&#x27;, &#x27;notification/python-notifications&#x27;, &#x27;osd/python-osd&#x27;, &#x27;polkit/python-polkit&#x27;, &#x27;sidebar/python-syspanel&#x27;, &#x27;wallpaperPicker/...
- [ ] subshells/python/qml/guide/display/DisplayWidgetsState.qml:164: &#x27;Qt.resolvedUrl(&quot;../../widgets/faces/&quot; + cap + &quot;Face.qml&quot;)&#x27; may load each of qml/widgets/faces/calendar/CalendarFace.qml, qml/widgets/faces/uptime/UptimeFace.qml, qml/widgets/faces/wellbeing/WellbeingFace.qml, which part &#x27;bar&#x27;, &#x27;clipboard/python-clipboard&#x27;, &#x27;desktopWidgets/python&#x27;, &#x27;dock/python&#x27;, &#x27;launcher/python&#x27;, &#x27;notification/python-notifications&#x27;, &#x27;osd/python-osd&#x27;, &#x27;polkit/python-polkit&#x27;, &#x27;sidebar/python-syspanel&#x27;, &#x27;wallpaperPicker/pytho...
- [ ] subshells/python/qml/guide/display/SavePresetPopup.qml:117: &#x27;Qt.resolvedUrl(&quot;../../widgets/&quot; + v.file)&#x27; may load each of qml/widgets/faces/calendar/CalendarCookie.qml, qml/widgets/faces/calendar/CalendarFace.qml, qml/widgets/faces/calendar/CalendarFaceMonth.qml and 14 more, which part &#x27;bar&#x27;, &#x27;clipboard/python-clipboard&#x27;, &#x27;desktopWidgets/python&#x27;, &#x27;dock/python&#x27;, &#x27;launcher/python&#x27;, &#x27;notification/python-notifications&#x27;, &#x27;osd/python-osd&#x27;, &#x27;polkit/python-polkit&#x27;, &#x27;sidebar/python-syspanel&#x27;, &#x27;wallpaperPicker/pyth...
- [ ] subshells/python/qml/guide/display/SavePresetPopup.qml:122: &#x27;Qt.resolvedUrl(&quot;../../widgets/faces/&quot; + cap + &quot;Face.qml&quot;)&#x27; may load each of qml/widgets/faces/calendar/CalendarFace.qml, qml/widgets/faces/uptime/UptimeFace.qml, qml/widgets/faces/wellbeing/WellbeingFace.qml, which part &#x27;bar&#x27;, &#x27;clipboard/python-clipboard&#x27;, &#x27;desktopWidgets/python&#x27;, &#x27;dock/python&#x27;, &#x27;launcher/python&#x27;, &#x27;notification/python-notifications&#x27;, &#x27;osd/python-osd&#x27;, &#x27;polkit/python-polkit&#x27;, &#x27;sidebar/python-syspanel&#x27;, &#x27;wallpaperPicker/python-wa...

### Warnings

- Upstream changed the source of Ryoku adapter qml/panels/Host.qml: src/quickshell/Main.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/singletons/environment/Gamma.qml: src/quickshell/singletons/environment/Gamma.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/singletons/environment/Location.qml: src/quickshell/singletons/environment/Location.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/singletons/environment/Weather.qml: src/quickshell/singletons/environment/Weather.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/singletons/system/Brightness.qml: src/quickshell/singletons/system/Brightness.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/singletons/system/Compositor.qml: src/quickshell/singletons/system/Compositor.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/singletons/system/Config.qml: src/quickshell/singletons/system/Config.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/singletons/system/Updater.qml: src/quickshell/singletons/system/Updater.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/singletons/theme/ThemeBackend.qml: src/quickshell/singletons/theme/ThemeBackend.qml (Ryoku seam: keeps upstream&#x27;s members over Ryoku&#x27;s services.)
- Upstream changed the source of Ryoku adapter qml/scripts/system/power.sh: src/scripts/system/power.sh (Ryoku adapter (protected in schema 1).)
- Derive on upstream head failed: src/quickshell/widgets/WidgetRegistry.qml: types.visualizer: unrecognised key &#x27;defaultWidthRatio&#x27;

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
| CHANGELOG.md | outside port | shared | outside port |
| docs/FAQ.md | outside port | shared | outside port |
| flake.lock | outside port | shared | outside port |
| install/modules/deploy.sh | outside port | shared | outside port |
| install/tests/apptheme_test.py | outside port | shared | outside port |
| install/tests/deploy_config_test.sh | outside port | shared | outside port |
| install/tui.py | outside port | shared | outside port |
| nix/core.nix | outside port | shared | outside port |
| packaging/aur/serpantinum-git/PKGBUILD | outside port | shared | outside port |
| packaging/aur/serpantinum/PKGBUILD | outside port | shared | outside port |
| src/assets/languages/ar.json | qml/assets/languages/ar.json | shared | merged; local changes preserved |
| src/assets/languages/az.json | qml/assets/languages/az.json | shared | merged; local changes preserved |
| src/assets/languages/bg.json | qml/assets/languages/bg.json | shared | merged; local changes preserved |
| src/assets/languages/bn.json | qml/assets/languages/bn.json | shared | merged; local changes preserved |
| src/assets/languages/de.json | qml/assets/languages/de.json | shared | conflict |
| src/assets/languages/en.json | qml/assets/languages/en.json | shared | conflict |
| src/assets/languages/es.json | qml/assets/languages/es.json | shared | conflict |
| src/assets/languages/fa.json | qml/assets/languages/fa.json | shared | merged; local changes preserved |
| src/assets/languages/fr.json | qml/assets/languages/fr.json | shared | conflict |
| src/assets/languages/hi.json | qml/assets/languages/hi.json | shared | merged; local changes preserved |
| src/assets/languages/hr.json | qml/assets/languages/hr.json | shared | merged; local changes preserved |
| src/assets/languages/hy.json | qml/assets/languages/hy.json | shared | merged; local changes preserved |
| src/assets/languages/id.json | qml/assets/languages/id.json | shared | merged; local changes preserved |
| src/assets/languages/it.json | qml/assets/languages/it.json | shared | conflict |
| src/assets/languages/ja.json | qml/assets/languages/ja.json | shared | merged; local changes preserved |
| src/assets/languages/ko.json | qml/assets/languages/ko.json | shared | merged; local changes preserved |
| src/assets/languages/nl.json | qml/assets/languages/nl.json | shared | conflict |
| src/assets/languages/pl.json | qml/assets/languages/pl.json | shared | conflict |
| src/assets/languages/pt.json | qml/assets/languages/pt.json | shared | conflict |
| src/assets/languages/ru.json | qml/assets/languages/ru.json | shared | conflict |
| src/assets/languages/sr.json | qml/assets/languages/sr.json | shared | merged; local changes preserved |
| src/assets/languages/tr.json | qml/assets/languages/tr.json | shared | merged; local changes preserved |
| src/assets/languages/ua.json | qml/assets/languages/ua.json | shared | conflict |
| src/assets/languages/vi.json | qml/assets/languages/vi.json | shared | merged; local changes preserved |
| src/assets/languages/zh.json | qml/assets/languages/zh.json | shared | merged; local changes preserved |
| src/assets/languages/zh_tw.json | qml/assets/languages/zh_tw.json | shared | merged; local changes preserved |
| src/assets/matugen/apps/alacritty/alacritty.toml | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/foot/foot-legacy.ini | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/foot/foot.ini | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/ghostty/ghostty | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/kitty/kitty.conf | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/konsole/Serpantinum.colorscheme | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/rio/serpantinum.toml | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/vscode/colors.json | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |
| src/assets/matugen/apps/wezterm/serpantinum.toml | outside port | shared | excluded: Serpantinum&#x27;s app theming writes Matugen templates into other apps&#x27; configs; Ryoku&#x27;s palette bridge themes apps, so the app list, its popups and templates are not ported. |

All 234 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- src/quickshell/Main.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/bar/Bar.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/bar/faces/timedate/BadgeFace.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/bar/faces/workspaces/WorkspacesFace.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/calendar/CalendarPopup.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/DockTab.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/GuidePopup.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/bar/modules/BarModulesSettings.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/general/LocationInfo.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/notifications/NotificationsSoundSection.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/notifications/NotificationsTab.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/wellbeing/WellbeingState.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/media/MusicEqView.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/media/MusicEqualizerState.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/media/MusicPlayerState.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/media/MusicPopup.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/network/NetworkCardLayer.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/network/NetworkPopup.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/notifications/Notification.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/notifications/NotificationManager.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/popouts/SideMusicPopout.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/popouts/TrayBase.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/quickactions/Floating.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/quickactions/actions/Calculator.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/quickactions/actions/DrawAction.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/quickactions/actions/Notes.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/behavior/ScreenPositionSelector.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/display/NotificationBox.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/guide/SettingsRow.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/inputs/Dropdown.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/inputs/FilePicker.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/inputs/Input.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/inputs/Switch.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/reusables/inputs/TimeSelector.qml: 4 added/changed, 4 removed/changed definitions, listed in the report.
- src/quickshell/singletons/audio/Lyrics.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/audio/MprisController.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/audio/Sounds.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/environment/Gamma.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/system/AppMatcher.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/system/Config.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/system/FocusTimer.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/system/I18n.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/system/Updater.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/theme/ThemeBackend.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/singletons/widgetcontrols/OsdController.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/volume/VolumePopup.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/widgets/faces/clock/ClockFaceMaterialLumen.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/widgets/faces/github/GithubFace.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/widgets/faces/music/MusicFaceLyrics.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/widgets/faces/notes/NotesFace.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [cf66e3a8326a](https://github.com/ilyamiro/serpantinum/commit/cf66e3a8326ae3c5b6f787865c88747eed730b6c) — ilyamiro: fix(brightness): hide the slider when no display can be controlled
- [b9e7c9bd046b](https://github.com/ilyamiro/serpantinum/commit/b9e7c9bd046b0a58a76e86ed9ff0b7379503abde) — ilyamiro: fix(notifications): take over from mako, dunst and other standalone daemons while the shell runs
- [70b3a6d14330](https://github.com/ilyamiro/serpantinum/commit/70b3a6d14330db6af269db08700200fb621fd086) — ilyamiro: fix(install): keep the keyboard layouts in use when writing compositor configs
- [f4c34d63789d](https://github.com/ilyamiro/serpantinum/commit/f4c34d63789d4b4217cdb3e71fa61d0015cbc397) — ilyamiro: chore: pin serpantinum-core 0.12.0
- [71513f2e4fa5](https://github.com/ilyamiro/serpantinum/commit/71513f2e4fa5180a0f38d798d8b20f08ae6ea660) — ilyamiro: fix(suspend): wait for the lock screen and refuse to suspend if it never appears
- [6464ca82acb8](https://github.com/ilyamiro/serpantinum/commit/6464ca82acb89a992408e7d922a9b501e19eeeed) — ilyamiro: fix(screenshot): never overwrite captures taken in the same second and use a private temp file
- [44e34e354d19](https://github.com/ilyamiro/serpantinum/commit/44e34e354d197c81ab5e7d937f9651e851fe6b91) — ilyamiro: fix(shell): pass runtime values to shell commands as arguments instead of splicing them into scripts
- [ddffad1ee89a](https://github.com/ilyamiro/serpantinum/commit/ddffad1ee89ad8897af726847ef8fa18c548c235) — ilyamiro: fix(i18n): add 28 missing translation keys to every language and drop unused Serbian extras
- [a45b98fe0040](https://github.com/ilyamiro/serpantinum/commit/a45b98fe00406279df13c3262fcfb5f5810b7c1f) — ilyamiro: refactor(power): share one fallback chain between poweroff and reboot
- [f9294c18f383](https://github.com/ilyamiro/serpantinum/commit/f9294c18f383b9a46d5903806693dacd73b604d6) — ilyamiro: refactor(shell): build compositor output and network actions as argv and drop unused shell helpers
- [95351e9d19e2](https://github.com/ilyamiro/serpantinum/commit/95351e9d19e286be9477e685e384c0baf973f688) — ilyamiro: fix(scripts): catch specific exceptions and report unexpected failures instead of swallowing everything
- [f75da75d8644](https://github.com/ilyamiro/serpantinum/commit/f75da75d8644900eaec527c867940b4a4cf685a2) — ilyamiro: refactor(shell): drop typeof guards on singletons, log swallowed errors and play sounds without a shell
- [4b2aa73ba6ec](https://github.com/ilyamiro/serpantinum/commit/4b2aa73ba6ec1cf39f1deed0e33473ae413b48bd) — ilyamiro: fix(wallpaper): retry DDG requests that fail with a ValueError like before
- [f2eae69acaa5](https://github.com/ilyamiro/serpantinum/commit/f2eae69acaa52d8ebc363220c6df0821f3945433) — ilyamiro: fix(screenshot): fall back to the old temp path when mktemp is unavailable
- [d9ba9484867a](https://github.com/ilyamiro/serpantinum/commit/d9ba9484867a77888eec08afe3094a4e20131ad5) — ilyamiro: feat(whatsnew): add 2.7.4 release notes
- [1ef8f80b86c7](https://github.com/ilyamiro/serpantinum/commit/1ef8f80b86c7c11413aaea291e3cceaefe6d51bf) — ilyamiro: chore: release 2.7.4
- [b14d80dfcaf8](https://github.com/ilyamiro/serpantinum/commit/b14d80dfcaf8dccf0aa2c36815f9f84c9c56d1bf) — ilyamiro: fix(theme): give terminals the theme&#x27;s real ANSI hues instead of Material roles (#721)
- [dafea80c7ed8](https://github.com/ilyamiro/serpantinum/commit/dafea80c7ed842b15608f285de28719e4db2335a) — ilyamiro: fix(lock): scale text widgets by height so a wider battery label doesn&#x27;t shrink them
- [54689a450aea](https://github.com/ilyamiro/serpantinum/commit/54689a450aeaafc9f25d16ab9d41d576c8a6e9ea) — ilyamiro: fix(theme): fill in the empty Nightfox theme with its upstream palette
- [1d66ea8a6c1a](https://github.com/ilyamiro/serpantinum/commit/1d66ea8a6c1ad083c06436241842225063590608) — ilyamiro: chore: update flake.lock

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
