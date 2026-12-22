## Upstream update: nomarchy

- [basecamp/omarchy](https://github.com/basecamp/omarchy): [b138f8af841b → d7fd1fb6b761](https://github.com/basecamp/omarchy/compare/b138f8af841b95330e81515f4c502400e6f8df40...d7fd1fb6b7615d89fe3530184e0efed1b1141604)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Conflicts to resolve

Resolve each file by hand, then run `tools/upstream.py resolve nomarchy <file>`.

- [ ] data/default/input-methods/indicator.py (default/input-methods/indicator.py): overlapping upstream and local edits
- [ ] qml/nomarchy/Commons/Util.qml (shell/Commons/Util.qml): overlapping upstream and local edits
- [ ] qml/plugins/README.md (shell/plugins/README.md): overlapping upstream and local edits
- [ ] qml/plugins/agents/Panel.qml (shell/plugins/agents/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/bar/indicators/PasswordlessLogin.qml (shell/plugins/bar/indicators/PasswordlessLogin.qml): overlapping upstream and local edits
- [ ] qml/plugins/bar/indicators/PasswordlessSudo.qml (shell/plugins/bar/indicators/PasswordlessSudo.qml): overlapping upstream and local edits
- [ ] qml/plugins/bar/widgets/KeyboardLayout.qml (shell/plugins/bar/widgets/KeyboardLayout.qml): overlapping upstream and local edits
- [ ] qml/plugins/bar/widgets/SystemUpdate.qml (shell/plugins/bar/widgets/SystemUpdate.qml): add/delete conflicts with local contribution
- [ ] qml/plugins/clipboard/Clipboard.qml (shell/plugins/clipboard/Clipboard.qml): overlapping upstream and local edits
- [ ] qml/plugins/dock/Dock.qml (shell/plugins/dock/Dock.qml): overlapping upstream and local edits
- [ ] qml/plugins/dock/DockWindow.qml (shell/plugins/dock/DockWindow.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/bluetooth/Panel.qml (shell/plugins/panels/bluetooth/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/dropbox/Service.qml (shell/plugins/panels/dropbox/Service.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/fingerprint/Panel.qml (shell/plugins/panels/fingerprint/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/network/Panel.qml (shell/plugins/panels/network/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/power/Panel.qml (shell/plugins/panels/power/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/tailscale/Panel.qml (shell/plugins/panels/tailscale/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/tailscale/Service.qml (shell/plugins/panels/tailscale/Service.qml): overlapping upstream and local edits
- [ ] qml/plugins/panels/weather/Panel.qml (shell/plugins/panels/weather/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/services/battery/Service.qml (shell/plugins/services/battery/Service.qml): overlapping upstream and local edits
- [ ] qml/plugins/voice/effects/HaloEffect.qml (shell/plugins/voice/effects/HaloEffect.qml): not allowed by the store&#x27;s checks: QML module &#x27;nomarchy.plugins.voice.effects&#x27; is not a platform module, a folder under one of [shell] modules, or listed in requires.qmlModules
- [ ] qml/plugins/voice/effects/RibbonsEffect.qml (shell/plugins/voice/effects/RibbonsEffect.qml): not allowed by the store&#x27;s checks: QML module &#x27;nomarchy.plugins.voice.effects&#x27; is not a platform module, a folder under one of [shell] modules, or listed in requires.qmlModules
- [ ] qml/covers/StartupCover.qml (shell/startup-cover.qml): overlapping upstream and local edits
- [ ] qml/plugins/services/remote-session/Service.qml (shell/plugins/services/remote-session/Service.qml): not allowed by the store&#x27;s checks: calls hyprland directly (hyprctl); declare requires.windowManager = &quot;hyprland&quot;, gate the part that reaches it on hyprland and list the file in its paths, use the Wm facade, or gate the call on the running compositor and list {&quot;item&quot;: &quot;subshells/nomarchy&quot;, &quot;check&quot;: &quot;compositor&quot;, &quot;file&quot;: &quot;qml/plugins/services/remote-session/Service.qml&quot;, &quot;key&quot;: &quot;hyprland&quot;} with a reason in tools/behaviour-allowlist.json
- [ ] qml/nomarchy/Commons/PulseAudio.qml (shell/Commons/PulseAudio.qml): not allowed by the store&#x27;s checks: onExited restarts it through Timer reconnect with no condition but its exit status; gate it on visibility or activity, or list {&quot;item&quot;: &quot;subshells/nomarchy&quot;, &quot;check&quot;: &quot;process&quot;, &quot;file&quot;: &quot;qml/nomarchy/Commons/PulseAudio.qml&quot;, &quot;key&quot;: &quot;events&quot;} with a reason in tools/behaviour-allowlist.json (Process events)
- [ ] qml/plugins/panels/audio/Panel.qml (shell/plugins/panels/audio/Panel.qml): overlapping upstream and local edits
- [ ] qml/plugins/agents/README.md (shell/plugins/agents/README.md): overlapping upstream and local edits
- [ ] qml/plugins/image-picker/ImagePicker.qml (shell/plugins/image-picker/ImagePicker.qml): overlapping upstream and local edits

### Warnings

- Upstream changed the source of Ryoku adapter bin/omarchy-brightness-display: bin/omarchy-brightness-display (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-menu-select: bin/omarchy-menu-select (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-update: bin/omarchy-update (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/services/BrightnessKeys.qml: shell/services/BrightnessKeys.qml (Ryoku adapter (protected in schema 1).)
- Derive on upstream head failed: default/hypr/looknfeel.lua: unrecognised Lua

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
| bin/omarchy-brightness-display | bin/omarchy-brightness-display | shared | Ryoku adapter |
| bin/omarchy-menu-input | outside port | shared | outside port |
| bin/omarchy-menu-select | bin/omarchy-menu-select | shared | Ryoku adapter |
| bin/omarchy-tui-install | outside port | shared | outside port |
| bin/omarchy-update | bin/omarchy-update | shared | Ryoku adapter |
| bin/omarchy-update-keyring | outside port | shared | outside port |
| bin/omarchy-update-keyring-wkd-sync | outside port | shared | outside port |
| bin/omarchy-webapp-install | outside port | shared | outside port |
| default/i18n/translation-manifest.json | outside port | shared | outside port |
| etc/udev/rules.d/60-omarchy-io-scheduler.rules | outside port | shared | outside port |
| install/hardware/all.sh | outside port | shared | outside port |
| install/hardware/lenovo/fix-lenovo-yoga-slim-7-14q8y11-boot.sh | outside port | shared | outside port |
| install/hardware/lenovo/fix-lenovo-yoga-slim-7-14q8y11-sleep.sh | outside port | shared | outside port |
| install/hardware/lenovo/fix-lenovo-yoga-slim-7-14q8y11-speakers.sh | outside port | shared | outside port |
| install/helpers/logging.sh | outside port | shared | outside port |
| install/omarchy-other-aarch64.packages | outside port | shared | outside port |
| manual/34-monitors.md | outside port | shared | outside port |
| manual/ar/34-monitors.md | outside port | shared | outside port |
| manual/bg/34-monitors.md | outside port | shared | outside port |
| manual/bn/34-monitors.md | outside port | shared | outside port |
| manual/ca/34-monitors.md | outside port | shared | outside port |
| manual/cs/34-monitors.md | outside port | shared | outside port |
| manual/da/34-monitors.md | outside port | shared | outside port |
| manual/de/34-monitors.md | outside port | shared | outside port |
| manual/el/34-monitors.md | outside port | shared | outside port |
| manual/es-MX/34-monitors.md | outside port | shared | outside port |
| manual/et/34-monitors.md | outside port | shared | outside port |
| manual/fa/34-monitors.md | outside port | shared | outside port |
| manual/fi/34-monitors.md | outside port | shared | outside port |
| manual/fil/34-monitors.md | outside port | shared | outside port |
| manual/fr/34-monitors.md | outside port | shared | outside port |
| manual/ga/34-monitors.md | outside port | shared | outside port |
| manual/he/34-monitors.md | outside port | shared | outside port |
| manual/hi/34-monitors.md | outside port | shared | outside port |
| manual/hr/34-monitors.md | outside port | shared | outside port |
| manual/hu/34-monitors.md | outside port | shared | outside port |
| manual/id/34-monitors.md | outside port | shared | outside port |
| manual/is/34-monitors.md | outside port | shared | outside port |
| manual/it/34-monitors.md | outside port | shared | outside port |
| manual/ja/34-monitors.md | outside port | shared | outside port |
| manual/ko/34-monitors.md | outside port | shared | outside port |
| manual/lt/34-monitors.md | outside port | shared | outside port |
| manual/lv/34-monitors.md | outside port | shared | outside port |
| manual/ms/34-monitors.md | outside port | shared | outside port |
| manual/nl/34-monitors.md | outside port | shared | outside port |

All 83 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- bin/omarchy-menu-select: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [7701b5b50179](https://github.com/basecamp/omarchy/commit/7701b5b501794bee6d318a442febeb8c72290d0d) — ThePrimeagen: Reject non-numeric --width and --maxheight values in menu commands (#20843)
- [e82480ce1d01](https://github.com/basecamp/omarchy/commit/e82480ce1d015ccdde2efc087ebaba3c1c364cbb) — Omarchybot: Reject hidden or symlinked web app launchers (#24008)
- [4d9abe893904](https://github.com/basecamp/omarchy/commit/4d9abe893904c4145fd7f2a7f99479f9401629ef) — Emir Beganović: Repair untrusted Arch and Omarchy keyrings on update (#23616)
- [06c4b7aeb1ec](https://github.com/basecamp/omarchy/commit/06c4b7aeb1ec90ba05de04a92393fb48a7006331) — Andrés Villagrán: Scope Kyber I/O scheduler udev rule to non-rotational disks (#23302)
- [459500615918](https://github.com/basecamp/omarchy/commit/4595006159189b4a96e0fa6b6279343f6c1622a4) — Wes Grimes: Make brightness keys work on external displays with a kernel backlight (#14323)
- [d69d03744417](https://github.com/basecamp/omarchy/commit/d69d037444173c6ada50aa0ce821bd15d1da81e4) — Omarchybot: Update translations (#24112)
- [c31e3efb8acb](https://github.com/basecamp/omarchy/commit/c31e3efb8acbd53da6bddca2de20b24fe1b5edfb) — David Heinemeier Hansson: Give the Lenovo Yoga Slim 7 14Q8Y11 and Slim 7x Gen 11 working speakers and microphones (#24135)
- [d7fd1fb6b761](https://github.com/basecamp/omarchy/commit/d7fd1fb6b7615d89fe3530184e0efed1b1141604) — David Heinemeier Hansson: Enable PSR, USB runtime PM, and s2idle deep sleep on Lenovo Yoga Slim 7 14Q8Y11 (#24129)

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
