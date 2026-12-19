## Upstream update: nomarchy

- [basecamp/omarchy](https://github.com/basecamp/omarchy): [b7e2b6069b5c → 9623d416d69c](https://github.com/basecamp/omarchy/compare/b7e2b6069b5c3aba1d474ce1a6b86db57fb2612e...9623d416d69cca1d4c3429ab9a5e3a58e4eb9f17)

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

### Warnings

- Upstream changed the source of Ryoku adapter bin/omarchy-theme-remove: bin/omarchy-theme-remove (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter data/default/omarchy/omarchy-menu.jsonc: default/omarchy/omarchy-menu.jsonc (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/Host.qml: shell/shell.qml (Ryoku adapter (protected in schema 1).)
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
| bin/omarchy-tailscale-bridge | outside port | shared | outside port |
| bin/omarchy-theme-remove | bin/omarchy-theme-remove | shared | Ryoku adapter |
| default/omarchy/omarchy-menu.jsonc | data/default/omarchy/omarchy-menu.jsonc | shared | Ryoku adapter |
| install/hardware/all.sh | outside port | shared | outside port |
| install/hardware/qualcomm/sleep-wakeups.sh | outside port | shared | outside port |
| migrations/1797591414.sh | outside port | shared | outside port |
| shell/plugins/dock/Dock.qml | qml/plugins/dock/Dock.qml | dock | conflict |
| shell/plugins/osd/Osd.qml | qml/plugins/osd/Osd.qml | shared | merged; local changes preserved |
| shell/plugins/panels/tailscale/Panel.qml | qml/plugins/panels/tailscale/Panel.qml | shared | conflict |
| shell/plugins/panels/tailscale/Service.qml | qml/plugins/panels/tailscale/Service.qml | shared | conflict |
| shell/shell.qml | qml/Host.qml | shared | Ryoku adapter |
| test/shell.d/dock-test.sh | outside port | dock | outside port |
| test/shell.d/ollama-apple-install-test.sh | outside port | shared | outside port |
| test/shell.d/qualcomm-sleep-wakeups-test.sh | outside port | shared | outside port |
| test/shell.d/shell-ipc-test.sh | outside port | shared | outside port |
| test/shell.d/tailscale-test.sh | outside port | shared | outside port |
| test/shell.d/theme-install-guards-test.sh | outside port | shared | outside port |
| shell/Commons/PulseAudio.qml | qml/nomarchy/Commons/PulseAudio.qml | shared | conflict |
| shell/plugins/services/remote-session/Service.qml | qml/plugins/services/remote-session/Service.qml | services | conflict |
| shell/plugins/voice/effects/HaloEffect.qml | qml/plugins/voice/effects/HaloEffect.qml | shared | conflict |
| shell/plugins/voice/effects/RibbonsEffect.qml | qml/plugins/voice/effects/RibbonsEffect.qml | shared | conflict |

### Changed shortcut definitions

- shell/plugins/panels/tailscale/Panel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- shell/shell.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [33c5f9487dcf](https://github.com/basecamp/omarchy/commit/33c5f9487dcf7f8e795eea907718084c6e98230b) — Naeem Malik: feat(ollama): pick ollama-vulkan on Apple Silicon Macs
- [676c76f060fb](https://github.com/basecamp/omarchy/commit/676c76f060fb2af5d37555e1ffc7708cbbdab39c) — Naeem Malik: test(ollama): isolate PATH in Apple install test
- [3c1bf53482ae](https://github.com/basecamp/omarchy/commit/3c1bf53482ae70a7faaac2846899f5e227a0c7c5) — Omarchybot: Drop unused stat setup from the Ollama install test
- [7412676c53b5](https://github.com/basecamp/omarchy/commit/7412676c53b5336198e68dd789fb5d3ac1b7d36e) — David Heinemeier Hansson: Disable spurious PCIe Wi-Fi and ADSP GLINK sleep wakeups across Qualcomm laptops (#23634)
- [8c31a0dee981](https://github.com/basecamp/omarchy/commit/8c31a0dee981bf08fc5e1be055cb5dded17bff59) — ThePrimeagen: Switch away from the current theme before removing it (#19493)
- [0f51a87d296c](https://github.com/basecamp/omarchy/commit/0f51a87d296cc63c7ff83ebe4f4bc6fe67dc559b) — ThePrimeagen: Make the root menu and dock app grid mutually exclusive (#20844)
- [be4bf5620ad6](https://github.com/basecamp/omarchy/commit/be4bf5620ad69ca132a78f13349dca96d231567a) — ThePrimeagen: Report invalid OSD payloads instead of claiming success (#20846)
- [12aab4e9ccaf](https://github.com/basecamp/omarchy/commit/12aab4e9ccaf62b907d13be356c881f7afa251e9) — David Heinemeier Hansson: Let a failed bridge sign-in be retried instead of locking the button (#23560)
- [9623d416d69c](https://github.com/basecamp/omarchy/commit/9623d416d69cca1d4c3429ab9a5e3a58e4eb9f17) — Marcelo Alcantara: Merge pull request #22268 from malik-na/ollama-vulkan-apple

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
