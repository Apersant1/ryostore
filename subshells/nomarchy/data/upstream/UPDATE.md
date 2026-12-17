## Upstream update: nomarchy

- [basecamp/omarchy](https://github.com/basecamp/omarchy): [d815d7bcb95b → 0a5bc4f10a34](https://github.com/basecamp/omarchy/compare/d815d7bcb95b1631a2a7545b6619d6b6f4cccb0d...0a5bc4f10a3437b84b7739766c876c3cf923c907)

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

### Warnings

- Upstream changed the source of Ryoku adapter bin/omarchy: bin/omarchy (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-tailscale-send: bin/omarchy-tailscale-send (Ryoku adapter (protected in schema 1).)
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
| bin/omarchy | bin/omarchy | shared | Ryoku adapter |
| bin/omarchy-agent-computer | outside port | shared | outside port |
| bin/omarchy-agent-look-theme | outside port | shared | outside port |
| bin/omarchy-channel-set | outside port | shared | outside port |
| bin/omarchy-refresh-pacman | outside port | shared | outside port |
| bin/omarchy-tailscale-send | bin/omarchy-tailscale-send | shared | Ryoku adapter |
| bin/omarchy-update-pkg-prune | outside port | shared | outside port |
| default/agents/skills/omarchy-computer/SKILL.md | outside port | shared | outside port |
| default/bash/fns/herdr | outside port | shared | outside port |
| default/bash/fns/tmux | outside port | shared | outside port |
| default/computer/omarchy_computer/a11y.py | outside port | shared | outside port |
| default/computer/omarchy_computer/accessibility_events.py | outside port | shared | outside port |
| default/computer/omarchy_computer/cli.py | outside port | shared | outside port |
| default/computer/omarchy_computer/keyboard.py | outside port | shared | outside port |
| default/computer/omarchy_computer/text.py | outside port | shared | outside port |
| default/computer/omarchy_computer/watch.py | outside port | shared | outside port |
| default/computer/pi-watch.ts | outside port | shared | outside port |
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

All 82 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- shell/plugins/panels/tailscale/Panel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [20d202f62078](https://github.com/basecamp/omarchy/commit/20d202f620780e4c3daad1a22d3a43abd6413434) — Omarchybot: Report missing theme preview output filename as usage
- [bc23225a6fd6](https://github.com/basecamp/omarchy/commit/bc23225a6fd665197b4893472734cb6a82ee4b33) — Omabot: Run a sequence of actions in one desktop window
- [3d7d85dbacd9](https://github.com/basecamp/omarchy/commit/3d7d85dbacd93bcbd335e446f24d4c70bce50c62) — Omabot: Preserve desktop mode and report partially completed sequences
- [6770fbfec030](https://github.com/basecamp/omarchy/commit/6770fbfec030107f32f3e70e09f351c15fa7cb26) — Omabot: Preflight desktop sequences and guard each window action
- [92741ae20ee6](https://github.com/basecamp/omarchy/commit/92741ae20ee6e4777d3a18bb8b0acc86dd8ae424) — Omabot: Restore piped input and guard sequence press fallbacks
- [336ddb3534ec](https://github.com/basecamp/omarchy/commit/336ddb3534ece00e7234007163324cbcbc965a32) — Omabot: Keep sequence keys in their pinned window
- [bb654d5eb588](https://github.com/basecamp/omarchy/commit/bb654d5eb5889a5128ccaef1f5ae3fc782293130) — ThePrimeagen: Allow bare invocation when a command&#x27;s first alternative is optional
- [a0ee7e9a783f](https://github.com/basecamp/omarchy/commit/a0ee7e9a783f74a7efaa75fe8c85fb8e7b0223d5) — ThePrimeagen: Reject a third argument in tdl, tdlm, hdl and hdlm
- [3138a5bb5715](https://github.com/basecamp/omarchy/commit/3138a5bb5715f5f2b7665ed1d3b48c16ac0cfc6c) — ThePrimeagen: Require exactly one channel argument in omarchy-channel-set
- [b36c54ede4fd](https://github.com/basecamp/omarchy/commit/b36c54ede4fd2aaa67c91e644452f4920cf0bff4) — ThePrimeagen: Refuse Tailscale sends cleanly when the tailscale CLI is missing
- [fd6848166ffb](https://github.com/basecamp/omarchy/commit/fd6848166ffbdbdf6e90d9fff5838523cd088d85) — ThePrimeagen: Reject extra arguments to omarchy refresh pacman
- [f4a154927226](https://github.com/basecamp/omarchy/commit/f4a154927226b9283315300bb5a5dff1620c4d22) — ThePrimeagen: Reject extra arguments in omarchy-update-pkg-prune
- [9e445dc5ce8e](https://github.com/basecamp/omarchy/commit/9e445dc5ce8e3cc319d85c8298894c0b6e0d407b) — Omarchybot: Reuse the sudo fixture in the prune regression test
- [f3fbe0ffedd9](https://github.com/basecamp/omarchy/commit/f3fbe0ffedd940253548d06384cb8ef001000b1f) — Omabot: Merge quattro to preserve screenshot mapping and guard sequence actions
- [6a19474df6ce](https://github.com/basecamp/omarchy/commit/6a19474df6ce35842f1ce0f1d7fc581f525aec98) — Omabot: Stream desktop changes with agent computer watch
- [750b86b0d968](https://github.com/basecamp/omarchy/commit/750b86b0d9683bd65174f84ed2409413efc785cf) — Omabot: Focus text fields before falling back to a click
- [759e716e71a3](https://github.com/basecamp/omarchy/commit/759e716e71a3eb57f0ac5db12cd94b09f9776959) — Omarchybot: Keep the click fallback when accessibility focus does not stick
- [64ab09095b3c](https://github.com/basecamp/omarchy/commit/64ab09095b3c328f1a99884ba6e021810108b362) — Omabot: Feed desktop watch events into a local Pi turn
- [47e52fdf5d15](https://github.com/basecamp/omarchy/commit/47e52fdf5d1508245a01aec94baf93e8bb693b66) — ThePrimeagen: Merge pull request #22362 from omacom/fix/issue-22356
- [f01772f8183a](https://github.com/basecamp/omarchy/commit/f01772f8183a7b1f0610568878c093355ef0f9bb) — ThePrimeagen: Merge pull request #19482 from ThePrimeagen/fix/38d3d482-ca08-482a-88d1-d68c951995cc
- [471aa3489b87](https://github.com/basecamp/omarchy/commit/471aa3489b870ac19f5fbf2ceb2f4346b663f53b) — ThePrimeagen: Merge pull request #20949 from ThePrimeagen/fix/d019efde-18af-444c-98c8-f74478a2e85f
- [a2719a84bade](https://github.com/basecamp/omarchy/commit/a2719a84badee622eba2c07c9dc253f05c522fa6) — ThePrimeagen: Merge pull request #20951 from ThePrimeagen/fix/2c4b927f-101b-469d-b1f9-ad4c3f3c064a
- [b34d0f9a9e0a](https://github.com/basecamp/omarchy/commit/b34d0f9a9e0a5ccabe824e8eeffcd17fb22314b8) — ThePrimeagen: Merge pull request #21141 from ThePrimeagen/fix/a94d4ae4-3172-4613-a4b2-59f9f3490dc6
- [308f72900811](https://github.com/basecamp/omarchy/commit/308f729008116cf2ffa4fc2b822124152df0606a) — Omarchybot: Update translations (#23470)
- [5157a3101e98](https://github.com/basecamp/omarchy/commit/5157a3101e9863c7e40113e5ae2c6bc64111049f) — ThePrimeagen: Merge pull request #20838 from ThePrimeagen/fix/54fac12c-c1b3-46cb-802b-4efe9efe45c3
- [c9b595124ab4](https://github.com/basecamp/omarchy/commit/c9b595124ab496cd0211e2593ecc34ef4fcf7079) — Omabot: Resolve every sequence key before acting
- [0a1bcd176b68](https://github.com/basecamp/omarchy/commit/0a1bcd176b6861974e1a12d13396dc43a734174d) — Omabot: Scope desktop watch events to the mapped frame
- [4437068bc26d](https://github.com/basecamp/omarchy/commit/4437068bc26d7f77ce8e48d885b2cc7851341842) — Omabot: Merge commit &#x27;0a1bcd176b&#x27; into HEAD
- [3b648d8b6c35](https://github.com/basecamp/omarchy/commit/3b648d8b6c3575d5704e373a47e9f564fb2ea309) — Omabot: Warn when the Pi desktop watcher is killed
- [a705941fa090](https://github.com/basecamp/omarchy/commit/a705941fa09072b215de92f7a5b250c4cafcada7) — Omabot: Preflight sequence input for the target’s keyboard path
- [29239a5bd910](https://github.com/basecamp/omarchy/commit/29239a5bd91041f408aa17ce07e92cb4f918c2bb) — ThePrimeagen: Merge pull request #20839 from ThePrimeagen/fix/460c91ff-739d-40a4-8d48-19698ffe3ca9
- [27afb43ea105](https://github.com/basecamp/omarchy/commit/27afb43ea10556cea39271680214b733006b94e4) — Omarchybot: Merge pull request #23416 from omacom/skydive-chromium-focus
- [f7d18ca7ceba](https://github.com/basecamp/omarchy/commit/f7d18ca7cebad83f2e3b3d115d1fab4c9f3a5310) — Omarchybot: Merge pull request #23414 from omacom/skydive-computer-watch
- [b67e36d6a329](https://github.com/basecamp/omarchy/commit/b67e36d6a32916c265ea60723971219ae68ceac4) — Omarchybot: Merge pull request #23422 from omacom/skydive-pi-watch
- [842fde31637b](https://github.com/basecamp/omarchy/commit/842fde31637b99db8a9c571ff54a18205819f3c5) — Omabot: Keep sequence guards with Chromium focus-first fill
- [0ce2787f2ba6](https://github.com/basecamp/omarchy/commit/0ce2787f2ba638e6f6a09ed2ebca1d4646b03508) — Omarchybot: Merge pull request #23386 from omacom/computer-amazing-desktop-sequence
- [0a5bc4f10a34](https://github.com/basecamp/omarchy/commit/0a5bc4f10a3437b84b7739766c876c3cf923c907) — David Heinemeier Hansson: Keep tailscale connection rows the same height while switching (#23515)

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
