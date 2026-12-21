## Upstream update: nomarchy

- [basecamp/omarchy](https://github.com/basecamp/omarchy): [60e48dc4c39b → b138f8af841b](https://github.com/basecamp/omarchy/compare/60e48dc4c39b957f37abcb1ec4e3b816cb02bc4d...b138f8af841b95330e81515f4c502400e6f8df40)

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

- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-add: bin/omarchy-agent-account-add (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-menu-images: bin/omarchy-menu-images (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-models: bin/omarchy-models (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-theme-switcher: bin/omarchy-theme-switcher (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter data/default/omarchy/omarchy-menu.jsonc: default/omarchy/omarchy-menu.jsonc (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/nomarchy/Commons/Style.qml: shell/Commons/Style.qml (Ryoku adapter (protected in schema 1).)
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
| bin/omarchy-agent-account-add | bin/omarchy-agent-account-add | shared | Ryoku adapter |
| bin/omarchy-hyprland-window-close-all | outside port | shared | outside port |
| bin/omarchy-menu-images | bin/omarchy-menu-images | shared | Ryoku adapter |
| bin/omarchy-models | bin/omarchy-models | shared | Ryoku adapter |
| bin/omarchy-network-wifi-powersave | outside port | shared | outside port |
| bin/omarchy-tailscale-bridge | outside port | shared | outside port |
| bin/omarchy-theme-switcher | bin/omarchy-theme-switcher | shared | Ryoku adapter |
| bin/omarchy-tui-install | outside port | shared | outside port |
| bin/omarchy-tui-remove | outside port | shared | outside port |
| bin/omarchy-tui-remove-all | outside port | shared | outside port |
| bin/omarchy-voice | outside port | shared | outside port |
| bin/omarchy-webapp-install | outside port | shared | outside port |
| bin/omarchy-webapp-remove | outside port | shared | outside port |
| bin/omarchy-webapp-remove-all | outside port | shared | outside port |
| default/agents/skills/omarchy-make-game/template.html | outside port | shared | outside port |
| default/bash/fns/ssh-reconnect | outside port | shared | outside port |
| default/games/vibes-server.mjs | outside port | shared | outside port |
| default/games/vibes/cards/index.html | outside port | shared | outside port |
| default/games/vibes/checkmate/index.html | outside port | shared | outside port |
| default/games/vibes/death-wish/index.html | outside port | shared | outside port |
| default/games/vibes/neon-swarm/index.html | outside port | shared | outside port |
| default/hypr/bindings/utilities.lua | outside port | shared | outside port |
| default/i18n/ar/cli.json | outside port | shared | outside port |
| default/i18n/ar/keybindings.json | outside port | shared | outside port |
| default/i18n/ar/menu.json | data/default/i18n/ar/menu.json | shared | merged; local changes preserved |
| default/i18n/bg/cli.json | outside port | shared | outside port |
| default/i18n/bg/keybindings.json | outside port | shared | outside port |
| default/i18n/bg/menu.json | data/default/i18n/bg/menu.json | shared | merged; local changes preserved |
| default/i18n/bn/cli.json | outside port | shared | outside port |
| default/i18n/bn/keybindings.json | outside port | shared | outside port |
| default/i18n/bn/menu.json | data/default/i18n/bn/menu.json | shared | merged; local changes preserved |
| default/i18n/ca/cli.json | outside port | shared | outside port |
| default/i18n/ca/keybindings.json | outside port | shared | outside port |
| default/i18n/ca/menu.json | data/default/i18n/ca/menu.json | shared | merged; local changes preserved |
| default/i18n/cs/cli.json | outside port | shared | outside port |
| default/i18n/cs/keybindings.json | outside port | shared | outside port |
| default/i18n/cs/menu.json | data/default/i18n/cs/menu.json | shared | merged; local changes preserved |
| default/i18n/da/cli.json | outside port | shared | outside port |
| default/i18n/da/keybindings.json | outside port | shared | outside port |
| default/i18n/da/menu.json | data/default/i18n/da/menu.json | shared | merged; local changes preserved |
| default/i18n/de/cli.json | outside port | shared | outside port |
| default/i18n/de/keybindings.json | outside port | shared | outside port |
| default/i18n/de/menu.json | data/default/i18n/de/menu.json | shared | merged; local changes preserved |
| default/i18n/el/cli.json | outside port | shared | outside port |
| default/i18n/el/keybindings.json | outside port | shared | outside port |

All 311 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- default/hypr/bindings/utilities.lua: 67 added/changed, 0 removed/changed definitions, listed in the report.
- shell/plugins/bar/Bar.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- shell/plugins/image-picker/ImagePicker.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- shell/shell.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [bc71329e0b32](https://github.com/basecamp/omarchy/commit/bc71329e0b3206868eb04493504afdd78ba36868) — ThePrimeagen: Apply the theme picked in the terminal theme switcher (#23875)
- [0e68d4fc9ed8](https://github.com/basecamp/omarchy/commit/0e68d4fc9ed82fa72a229e6df9521f23cb70f506) — David Heinemeier Hansson: Enable battery-only Wi-Fi power save on Intel Panther Lake BE211 (8086:e440) (#23894)
- [a0b18be7c722](https://github.com/basecamp/omarchy/commit/a0b18be7c722188643b9c94ca4a76bc546a87855) — David Heinemeier Hansson: Wrap xdg-open so Antigravity sign-in uses the normal browser (#23892)
- [1bc13eab92e3](https://github.com/basecamp/omarchy/commit/1bc13eab92e3adeff5169de9f6781a31ce6b36f8) — ThePrimeagen: Print usage for -h and --help across webapp and TUI install/remove commands (#20950)
- [6662cd42be09](https://github.com/basecamp/omarchy/commit/6662cd42be095abad9d0a96fbb0a8bcd51a444cc) — ThePrimeagen: Allow theme deletion from the generic theme picker (#21143)
- [5827a9bc59d3](https://github.com/basecamp/omarchy/commit/5827a9bc59d372a9bb65ac1628d1f2127f98231a) — Omarchybot: Set up Omavoice the first time it starts (#23699)
- [d133b31ac0af](https://github.com/basecamp/omarchy/commit/d133b31ac0af80b0672c2fad82529ccf513383c0) — Omarchybot: Update translations (#23929)
- [a47227bf1ca1](https://github.com/basecamp/omarchy/commit/a47227bf1ca1e5b7724b42fe71faa54303d86451) — David Heinemeier Hansson: Open Tailscale bridge and account sign-in in the normal browser (#23925)
- [d1bc7be7e348](https://github.com/basecamp/omarchy/commit/d1bc7be7e34836e49d8fa85e0527cd64446aa2af) — David Heinemeier Hansson: Combine Tailscale bridge notifications into one (#23930)
- [2aee2f513598](https://github.com/basecamp/omarchy/commit/2aee2f513598f8e509d107839e3b510441b7bbb9) — Omarchybot: Update translations (#23940)
- [cc30f345e253](https://github.com/basecamp/omarchy/commit/cc30f345e253afb3f5abdf30844d22ab5813c5fd) — ThePrimeagen: Reject empty app names in require_plain_name (#23941)
- [cfaa38a7169e](https://github.com/basecamp/omarchy/commit/cfaa38a7169e68739651ddcfe1d422e81177254d) — ThePrimeagen: Let Escape and Q leave a game whose WebGL failed to start (#23942)
- [622bf390a77c](https://github.com/basecamp/omarchy/commit/622bf390a77c3b3e999712b6629b9f3c0965ca2f) — ThePrimeagen: Close shell overlays when closing all windows (#23943)
- [88171d0507e8](https://github.com/basecamp/omarchy/commit/88171d0507e8d63e6f3069ac84e434e41f6bf23d) — David Heinemeier Hansson: Enable Panel Self Refresh on the ASUS Zenbook A14 (UX3407NA) (#23954)
- [5e6f0e2deac6](https://github.com/basecamp/omarchy/commit/5e6f0e2deac6e0895a6f81d323c027e65a872025) — ThePrimeagen: Prevent async hyprctl probe from clobbering Style.reduceMotion in tests (#23966)
- [b138f8af841b](https://github.com/basecamp/omarchy/commit/b138f8af841b95330e81515f4c502400e6f8df40) — ThePrimeagen: Fix sudo-keepalive and ssh-reconnect shell test races (#23967)

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
