## Upstream update: nomarchy

- [basecamp/omarchy](https://github.com/basecamp/omarchy): [9623d416d69c → 60e48dc4c39b](https://github.com/basecamp/omarchy/compare/9623d416d69cca1d4c3429ab9a5e3a58e4eb9f17...60e48dc4c39b957f37abcb1ec4e3b816cb02bc4d)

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

- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-add: bin/omarchy-agent-account-add (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-state: bin/omarchy-agent-account-state (Ryoku adapter (protected in schema 1).)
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
| bin/omarchy-agent-account-state | bin/omarchy-agent-account-state | shared | Ryoku adapter |
| default/i18n/ar/cli.json | outside port | shared | outside port |
| default/i18n/bg/cli.json | outside port | shared | outside port |
| default/i18n/bn/cli.json | outside port | shared | outside port |
| default/i18n/ca/cli.json | outside port | shared | outside port |
| default/i18n/cs/cli.json | outside port | shared | outside port |
| default/i18n/da/cli.json | outside port | shared | outside port |
| default/i18n/de/cli.json | outside port | shared | outside port |
| default/i18n/el/cli.json | outside port | shared | outside port |
| default/i18n/en/cli.json | outside port | shared | outside port |
| default/i18n/es-MX/cli.json | outside port | shared | outside port |
| default/i18n/et/cli.json | outside port | shared | outside port |
| default/i18n/fa/cli.json | outside port | shared | outside port |
| default/i18n/fi/cli.json | outside port | shared | outside port |
| default/i18n/fil/cli.json | outside port | shared | outside port |
| default/i18n/fr/cli.json | outside port | shared | outside port |
| default/i18n/ga/cli.json | outside port | shared | outside port |
| default/i18n/he/cli.json | outside port | shared | outside port |
| default/i18n/hi/cli.json | outside port | shared | outside port |
| default/i18n/hr/cli.json | outside port | shared | outside port |
| default/i18n/hu/cli.json | outside port | shared | outside port |
| default/i18n/id/cli.json | outside port | shared | outside port |
| default/i18n/is/cli.json | outside port | shared | outside port |
| default/i18n/it/cli.json | outside port | shared | outside port |
| default/i18n/ja/cli.json | outside port | shared | outside port |
| default/i18n/ko/cli.json | outside port | shared | outside port |
| default/i18n/lt/cli.json | outside port | shared | outside port |
| default/i18n/lv/cli.json | outside port | shared | outside port |
| default/i18n/ms/cli.json | outside port | shared | outside port |
| default/i18n/nl/cli.json | outside port | shared | outside port |
| default/i18n/no/cli.json | outside port | shared | outside port |
| default/i18n/pl/cli.json | outside port | shared | outside port |
| default/i18n/pt-BR/cli.json | outside port | shared | outside port |
| default/i18n/pt/cli.json | outside port | shared | outside port |
| default/i18n/ro/cli.json | outside port | shared | outside port |
| default/i18n/ru/cli.json | outside port | shared | outside port |
| default/i18n/si/cli.json | outside port | shared | outside port |
| default/i18n/sk/cli.json | outside port | shared | outside port |
| default/i18n/sl/cli.json | outside port | shared | outside port |
| default/i18n/sr/cli.json | outside port | shared | outside port |
| default/i18n/sv/cli.json | outside port | shared | outside port |
| default/i18n/sw/cli.json | outside port | shared | outside port |
| default/i18n/ta/cli.json | outside port | shared | outside port |
| default/i18n/th/cli.json | outside port | shared | outside port |

All 66 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- shell/plugins/agents/Panel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [950c0ec740fa](https://github.com/basecamp/omarchy/commit/950c0ec740fa023cdb3b80f6a5c368bf39a17cb0) — Allan Clempe: Show the lock screen reacting the moment the fingerprint reader is touched (#19537)
- [e57e225d2179](https://github.com/basecamp/omarchy/commit/e57e225d2179a23f1d6ca14abb424a4a3310e528) — David Heinemeier Hansson: Use normal browser for Antigravity account sign-in (#23888)
- [60e48dc4c39b](https://github.com/basecamp/omarchy/commit/60e48dc4c39b957f37abcb1ec4e3b816cb02bc4d) — Omarchybot: Update translations (#23890)

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
