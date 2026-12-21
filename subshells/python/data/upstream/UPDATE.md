## Upstream update: python

- [ilyamiro/serpantinum](https://github.com/ilyamiro/serpantinum): [98d5178f0efb → 3ab092c6be4e](https://github.com/ilyamiro/serpantinum/compare/98d5178f0efb9a4007ee8ef970572de144919ce6...3ab092c6be4ea9903a373b3ce5d7c97a35244fa3)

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
| install/requirements.json | outside port | shared | outside port |
| packaging/aur/serpantinum-git/PKGBUILD | outside port | shared | outside port |
| packaging/aur/serpantinum/PKGBUILD | outside port | shared | outside port |
| services/presets-worker/README.md | outside port | services | outside port |
| services/presets-worker/scripts/e2e-local.sh | outside port | services | outside port |
| services/presets-worker/src/github.ts | outside port | services | outside port |
| services/presets-worker/src/presets.ts | outside port | services | outside port |
| services/presets-worker/src/storage.ts | outside port | services | outside port |
| services/presets-worker/test/github.test.ts | outside port | services | outside port |
| src/quickshell/guide/bar/general/BarGeneralState.qml | qml/guide/bar/general/BarGeneralState.qml | bar, guide | conflict |
| src/quickshell/guide/bar/modules/BarModulesSettings.qml | qml/guide/bar/modules/BarModulesSettings.qml | bar, guide, settings | merged; local changes preserved |
| src/quickshell/guide/general/GeneralPresetsTab.qml | outside port | guide | excluded: Serpantinum&#x27;s settings presets and community preset exchange (its own preset servers); on Ryoku a look is a store preset applied through &#x27;ryoku-shell shells apply&#x27;, which the Theme tab already offers. |
| src/quickshell/lock/Lock.qml | outside port | shared | excluded: Ryoku&#x27;s lock screen owns locking (Super+L); Serpantinum&#x27;s lock, its intro effects and its lock redactor are not ported. |
| src/quickshell/lock/LockScreen.qml | outside port | shared | excluded: Ryoku&#x27;s lock screen owns locking (Super+L); Serpantinum&#x27;s lock, its intro effects and its lock redactor are not ported. |
| src/quickshell/singletons/system/CompositorStateBase.qml | outside port | shared | excluded: Compositor state comes from Ryoku&#x27;s Wm through the Compositor seam; upstream&#x27;s per-compositor event streams are not ported. |
| src/quickshell/singletons/system/MangoState.qml | outside port | shared | excluded: Not vendored in this baseline; see the reported diff before deciding to port it. |
| src/quickshell/singletons/system/NiriState.qml | outside port | shared | excluded: Not vendored in this baseline; see the reported diff before deciding to port it. |
| src/quickshell/singletons/system/SwayState.qml | outside port | shared | excluded: Compositor state comes from Ryoku&#x27;s Wm through the Compositor seam; upstream&#x27;s per-compositor event streams are not ported. |
| src/quickshell/singletons/system/UmbrielState.qml | outside port | shared | excluded: Compositor state comes from Ryoku&#x27;s Wm through the Compositor seam; upstream&#x27;s per-compositor event streams are not ported. |
| website/src/components/Presets/api.ts | outside port | shared | outside port |
| website/src/components/Presets/styles.module.css | outside port | shared | outside port |
| website/src/pages/presets/index.tsx | outside port | shared | outside port |
| website/src/pages/presets/upload.tsx | outside port | shared | outside port |
| website/src/pages/presets/view.tsx | outside port | shared | outside port |

### Changed shortcut definitions

- src/quickshell/guide/bar/general/BarGeneralState.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- src/quickshell/guide/bar/modules/BarModulesSettings.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [88f6d40371e1](https://github.com/ilyamiro/serpantinum/commit/88f6d40371e1b9df71e738ee28ad096461599dab) — ilyamiro: perf(lock): start PAM after the intro animation so its fork doesn&#x27;t stutter the lock animation
- [ca1bcdfe316f](https://github.com/ilyamiro/serpantinum/commit/ca1bcdfe316f9bc468ab23d9957fb663a80fe44b) — ilyamiro: chore(aur): bundle Ski 0.7.13
- [630fda4f6a16](https://github.com/ilyamiro/serpantinum/commit/630fda4f6a164efec65a21a03d0f7522b4599c35) — ilyamiro: chore(install): require Ski 0.7.13
- [60193b055d38](https://github.com/ilyamiro/serpantinum/commit/60193b055d384c1bec31470b20e37881a961392b) — ilyamiro: chore(aur): bundle Ski 0.7.14
- [aba38ba3545b](https://github.com/ilyamiro/serpantinum/commit/aba38ba3545b48fec20838c7f1dfe3ba3dda388c) — ilyamiro: chore(install): require Ski 0.7.14
- [8e93a1ded83b](https://github.com/ilyamiro/serpantinum/commit/8e93a1ded83b01387989b8f87c89f72141b2ded0) — ilyamiro: fix(guide): save dragged menu buttons and sysmon stats as arrays so the order doesn&#x27;t reset
- [bf3541af7854](https://github.com/ilyamiro/serpantinum/commit/bf3541af7854e07e2059fe1bab36ede2f5e2ca46) — ilyamiro: fix(compositor): pass core state as JSON text so Qt 6.12 keeps Sway, Mango and Umbriel window lists
- [75875ddeeade](https://github.com/ilyamiro/serpantinum/commit/75875ddeeadeba86599aa21bb7fb4a47c9fb252f) — ilyamiro: fix(guide): keep the bar&#x27;s selected monitors on Qt 6.12 instead of resetting to all
- [67cd8e576b1d](https://github.com/ilyamiro/serpantinum/commit/67cd8e576b1df45904255ad24a79a9d023f46a14) — ilyamiro: fix(presets): apply system presets from the loaded list so Qt 6.12 keeps their widgets and lockscreen
- [3ab092c6be4e](https://github.com/ilyamiro/serpantinum/commit/3ab092c6be4ea9903a373b3ce5d7c97a35244fa3) — ilyamiro: feat(presets): delete user presets on ban and add admin ban UI

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
