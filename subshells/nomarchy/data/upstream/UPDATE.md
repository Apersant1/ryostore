## Upstream update: nomarchy

- [basecamp/omarchy](https://github.com/basecamp/omarchy): [0a5bc4f10a34 → b7e2b6069b5c](https://github.com/basecamp/omarchy/compare/0a5bc4f10a3437b84b7739766c876c3cf923c907...b7e2b6069b5c3aba1d474ce1a6b86db57fb2612e)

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
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-list: bin/omarchy-agent-account-list (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-remove: bin/omarchy-agent-account-remove (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-rename: bin/omarchy-agent-account-rename (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-state: bin/omarchy-agent-account-state (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-account-use: bin/omarchy-agent-account-use (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-instructions: bin/omarchy-agent-instructions (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-agent-usage-update: bin/omarchy-agent-usage-update (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-menu-timezone: bin/omarchy-menu-timezone (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-models: bin/omarchy-models (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-tailscale-send: bin/omarchy-tailscale-send (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter bin/omarchy-theme-set-templates: bin/omarchy-theme-set-templates (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/services/AgentActionOverlay.qml: shell/services/AgentActionOverlay.qml (Ryoku adapter (protected in schema 1).)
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
| bin/omarchy-agent-account-list | bin/omarchy-agent-account-list | shared | Ryoku adapter |
| bin/omarchy-agent-account-remove | bin/omarchy-agent-account-remove | shared | Ryoku adapter |
| bin/omarchy-agent-account-rename | bin/omarchy-agent-account-rename | shared | Ryoku adapter |
| bin/omarchy-agent-account-state | bin/omarchy-agent-account-state | shared | Ryoku adapter |
| bin/omarchy-agent-account-threshold | outside port | shared | outside port |
| bin/omarchy-agent-account-transfer | outside port | shared | outside port |
| bin/omarchy-agent-account-use | bin/omarchy-agent-account-use | shared | Ryoku adapter |
| bin/omarchy-agent-browser | outside port | shared | outside port |
| bin/omarchy-agent-computer | outside port | shared | outside port |
| bin/omarchy-agent-instructions | bin/omarchy-agent-instructions | shared | Ryoku adapter |
| bin/omarchy-agent-usage-agy | outside port | shared | outside port |
| bin/omarchy-agent-usage-update | bin/omarchy-agent-usage-update | shared | Ryoku adapter |
| bin/omarchy-apply-timezone | outside port | shared | outside port |
| bin/omarchy-apply-wifi-country | outside port | shared | outside port |
| bin/omarchy-cmd-browser-handoff | outside port | shared | outside port |
| bin/omarchy-dev-theme-preview | outside port | shared | outside port |
| bin/omarchy-install-browser | outside port | shared | outside port |
| bin/omarchy-install-preinstalls | outside port | shared | outside port |
| bin/omarchy-menu-share | outside port | shared | outside port |
| bin/omarchy-menu-timezone | bin/omarchy-menu-timezone | shared | Ryoku adapter |
| bin/omarchy-models | bin/omarchy-models | shared | Ryoku adapter |
| bin/omarchy-network-suggest-timezone | outside port | shared | outside port |
| bin/omarchy-network-wifi | outside port | shared | outside port |
| bin/omarchy-provision-owner | outside port | shared | outside port |
| bin/omarchy-refresh-chromium | outside port | shared | outside port |
| bin/omarchy-refresh-pacman | outside port | shared | outside port |
| bin/omarchy-remove-preinstalls | outside port | shared | outside port |
| bin/omarchy-remove-service-tailscale | outside port | shared | outside port |
| bin/omarchy-tailscale-bridge | outside port | shared | outside port |
| bin/omarchy-tailscale-receive | outside port | shared | outside port |
| bin/omarchy-tailscale-send | bin/omarchy-tailscale-send | shared | Ryoku adapter |
| bin/omarchy-theme-dir | outside port | shared | outside port |
| bin/omarchy-theme-set-templates | bin/omarchy-theme-set-templates | shared | Ryoku adapter |
| bin/omarchy-upgrade-to-quattro | outside port | shared | outside port |
| default/agents/skills/omarchy-browser/SKILL.md | outside port | shared | outside port |
| default/agents/skills/omarchy-computer/SKILL.md | outside port | shared | outside port |
| default/agents/skills/omarchy/apps.md | outside port | shared | outside port |
| default/bash/fns/drives | outside port | shared | outside port |
| default/bash/fns/herdr | outside port | shared | outside port |
| default/bash/fns/tmux | outside port | shared | outside port |
| default/computer/omarchy_computer/a11y.py | outside port | shared | outside port |
| default/computer/omarchy_computer/activity.py | outside port | shared | outside port |
| default/computer/omarchy_computer/browser.py | outside port | shared | outside port |
| default/computer/omarchy_computer/capture.py | outside port | shared | outside port |

All 356 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- shell/plugins/agents/Panel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- shell/plugins/notifications/Service.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- shell/plugins/panels/elsewhen/Model.js: 0 added/changed, 0 removed/changed definitions, listed in the report.
- shell/plugins/panels/tailscale/Panel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- shell/shell.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [d5b24f221ad7](https://github.com/basecamp/omarchy/commit/d5b24f221ad746c3ff6afcec8aae7d7581a0d5cc) — Nocturnus: Generalize seated account logins and add Antigravity to account state
- [4b0f4a142058](https://github.com/basecamp/omarchy/commit/4b0f4a142058b05d9668d00ba676c4d880555971) — Nocturnus: Wire Antigravity into account CLI commands, transfer, and Agents panel
- [1571906ea44a](https://github.com/basecamp/omarchy/commit/1571906ea44a16a0f6a5d6fcc62b1fc2e5549f2e) — Nocturnus: Report per-account Antigravity usage and threshold alerts
- [d3226c9d6cae](https://github.com/basecamp/omarchy/commit/d3226c9d6cae8c666ca2a236e0843739d8a12e91) — Nocturnus: Add Antigravity multi-account tests
- [ada86f7a028f](https://github.com/basecamp/omarchy/commit/ada86f7a028f0e79904f69459947b09757649fc7) — Nocturnus: Document Antigravity multi-account support
- [f4e3595b327b](https://github.com/basecamp/omarchy/commit/f4e3595b327bfcde9f4dacd798995c24c8dd86eb) — Nocturnus: Anchor UsageNote after account label when no plan label is shown
- [be1845bd6d41](https://github.com/basecamp/omarchy/commit/be1845bd6d4147cd2642e7137d726e3fdcde74bc) — Nocturnus: Refresh parked Antigravity accounts live via isolated agy /usage probes
- [6cdbb6759a6e](https://github.com/basecamp/omarchy/commit/6cdbb6759a6ef116ea9010285291293cdb4f1cb2) — Nocturnus: Fix Antigravity account detection, transfer rollback, export, and parked limits
- [66f886d7c3c8](https://github.com/basecamp/omarchy/commit/66f886d7c3c88d3392499deb01bedcafd6b694d8) — Nocturnus: Disable D-Bus address explicitly for parked agy usage probes
- [c6ff86a21e63](https://github.com/basecamp/omarchy/commit/c6ff86a21e63e26d0f32bc523c43a6a5828337ac) — Nocturnus: Document parked Antigravity token persistence in collector docs
- [39e5b2215cd8](https://github.com/basecamp/omarchy/commit/39e5b2215cd8562b4505a2112a13d51a91d238dd) — Nocturnus: Fail clearly on readiness timeout in agent-account tests
- [a1a280f616d8](https://github.com/basecamp/omarchy/commit/a1a280f616d8ea27d11c2fec500c837951cf532e) — Nocturnus: Define wait_for_ready at top level in agent-account tests
- [5eb43628a0ff](https://github.com/basecamp/omarchy/commit/5eb43628a0ff953222da00b584372b68ad8f7b2d) — Nocturnus: Merge branch &#x27;quattro&#x27; into agy-accounts
- [9949a571c3ef](https://github.com/basecamp/omarchy/commit/9949a571c3eff0dc5b19219bedf9f70ba4862022) — Nocturnus: Avoid blocking default copies on unused Gemini keyring and check .primary under lock
- [b1304f76e336](https://github.com/basecamp/omarchy/commit/b1304f76e3364484137ef1f503211a29767175fe) — Nocturnus: Merge branch &#x27;quattro&#x27; into agy-accounts
- [dd4e7e3b8a8c](https://github.com/basecamp/omarchy/commit/dd4e7e3b8a8cd98de6930743e229f9f9519ec18c) — Nocturnus: Always use ~/.gemini/antigravity-cli for multi-account agy live tokens
- [fe7857d02b50](https://github.com/basecamp/omarchy/commit/fe7857d02b507dd1c3940bebb0a3df90c00c504e) — Nocturnus: Guard shared agy keyring across homes and preserve completed add on recovery
- [99be314c9274](https://github.com/basecamp/omarchy/commit/99be314c927418b01ed39f6c963c49ab62641142) — Nocturnus: Keep already-captured pending token during parked agy recovery
- [00c298237c28](https://github.com/basecamp/omarchy/commit/00c298237c28bbe397bb220bf169e3b6dad46859) — Omabot: Confirm consequential controls before activating them
- [68c34160badb](https://github.com/basecamp/omarchy/commit/68c34160badb1d4b7f61eee8a25ef23795253d17) — Omabot: Mark foreground computer targets and yield a moved pointer
- [85de64478023](https://github.com/basecamp/omarchy/commit/85de64478023d8ef51bc163b779cab5b3055092f) — Omabot: Drive desktop controls through local Omarchy Voice
- [977be1eccf3f](https://github.com/basecamp/omarchy/commit/977be1eccf3fc68ecdd0db1ceb0402b0f88fce13) — Omabot: Render the foreground action caption as plain text
- [3cbbe1f24ba6](https://github.com/basecamp/omarchy/commit/3cbbe1f24ba657549c833d1fd3a8333c8100f8c2) — Omabot: Keep desktop voice progress to the verified action
- [b3e35da57dc8](https://github.com/basecamp/omarchy/commit/b3e35da57dc8cc4c95922468705bcb97aec2b03f) — Omabot: Report a sent desktop press separately from its outcome
- [a05da58ac808](https://github.com/basecamp/omarchy/commit/a05da58ac80855b66088d9e425c69c1e7f8d0c2f) — Omabot: Distinguish app confirmations from fresh desktop approval
- [df243ce0e71d](https://github.com/basecamp/omarchy/commit/df243ce0e71d48cf6349921b0f5e2dc91afcab0c) — Omabot: Verify foreground drag motion and translate action captions
- [5edb78483799](https://github.com/basecamp/omarchy/commit/5edb7848379905676c36f58f96da1b96ad687914) — Omabot: Bind keyboard and browser approval to the intended action
- [9dc3ea0c7616](https://github.com/basecamp/omarchy/commit/9dc3ea0c7616caaf27c5391df365dadc877457fb) — Omabot: Keep Voice app launches and approvals on the selected desktop
- [ace950fcf135](https://github.com/basecamp/omarchy/commit/ace950fcf135c9e14bab831cd09d87b4b49aa8c8) — Omabot: Merge commit &#x27;5edb784837&#x27; into HEAD
- [daf2294389dd](https://github.com/basecamp/omarchy/commit/daf2294389ddd43c9685ac4f14dd5f52068bafe7) — Omabot: Simplify foreground marking after review
- [85547015be76](https://github.com/basecamp/omarchy/commit/85547015be7605635e5a0c3bccacc688b6c8b8f9) — Omabot: Use the saved control numbers for Voice presses
- [2427554bdf70](https://github.com/basecamp/omarchy/commit/2427554bdf7047f1877f3548e569c6aa3a37a482) — Omabot: Preserve existing bar namespace matching
- [a9923b101117](https://github.com/basecamp/omarchy/commit/a9923b101117656856cdf36159f54f5560bf8c74) — Omabot: Bind desktop approval to field values and planned keys
- [2b5167c28479](https://github.com/basecamp/omarchy/commit/2b5167c28479cd57a3baacc27937ec04d7139264) — Omabot: Integrate quattro with foreground pointer markers
- [ed90a852f488](https://github.com/basecamp/omarchy/commit/ed90a852f4887194791e32ad18498d37a487c66a) — Omabot: Integrate quattro with consequential action confirmations
- [ef3b249e8082](https://github.com/basecamp/omarchy/commit/ef3b249e8082beb6747ed94c4c68198c41cb21a2) — Omabot: Preserve URL escapes in private web-app launches
- [997dadc272d0](https://github.com/basecamp/omarchy/commit/997dadc272d0cca739a5e1184dd2e25485b3c748) — Omabot: Remove redundant pointer marker defaults
- [7760cbde3ec6](https://github.com/basecamp/omarchy/commit/7760cbde3ec6c5cf375fc1b182ccffeebc31c8b7) — Omabot: Respect desktop approval for editable combos and moved windows
- [f547af8b2118](https://github.com/basecamp/omarchy/commit/f547af8b2118ad089c1279c6dc3f0b692b639ea6) — Omabot: Keep Voice control numbers with desktop approval rechecks
- [fee3b042d063](https://github.com/basecamp/omarchy/commit/fee3b042d06360b7c4634a8728e7c193ab5f1863) — Omabot: Keep private Voice history local and launch terminal apps
- [27b1e7a868d4](https://github.com/basecamp/omarchy/commit/27b1e7a868d434e3172af88768af1d4f6926b904) — Omabot: Keep consent checks in window sequences
- [b7574faa0e69](https://github.com/basecamp/omarchy/commit/b7574faa0e694a8c10894c5522990e0cbdf0107e) — Omabot: Bring pointer markers onto window sequences and consent
- [9154ed3758f2](https://github.com/basecamp/omarchy/commit/9154ed3758f2be6d0286b4d408e6d86a6411b0ab) — Omabot: Bring Voice onto consent and pointer markers
- [eb033d72d1b4](https://github.com/basecamp/omarchy/commit/eb033d72d1b4652d9524256d0d35b37701c59363) — Omabot: Recheck the sequence window as input is sent
- [59e684f292cb](https://github.com/basecamp/omarchy/commit/59e684f292cbc98f4aa6e01acda1c1cadf34df8f) — Omabot: Keep the sequence guard after the pointer marker
- [449e424479e0](https://github.com/basecamp/omarchy/commit/449e424479e0e98018b64f28eb480c0b98e07917) — Omabot: Carry the pinned window recheck into Voice
- [03aa95214f34](https://github.com/basecamp/omarchy/commit/03aa95214f34474f83ca1409954e939fe4008960) — Omabot: Use the fixture JSON import for the sequence input
- [fde97c88a14f](https://github.com/basecamp/omarchy/commit/fde97c88a14f6ad5ba6006d866ed4a5368a31f82) — Omabot: Include the sequence regression fixture correction
- [1bf9fc19004e](https://github.com/basecamp/omarchy/commit/1bf9fc19004eae2536a14e320339c30d5f61380f) — Omabot: Keep the Voice stack on the final pointer candidate
- [cfa25192c709](https://github.com/basecamp/omarchy/commit/cfa25192c709f7e94c033352cecff43ee649238d) — Omabot: Recheck addressed sequence keys between batches
- [5d9f43fde01f](https://github.com/basecamp/omarchy/commit/5d9f43fde01f4ba083b16bf0a6c3c360d7f426c5) — Omabot: Carry guarded addressed input through Pointer
- [691282dc9170](https://github.com/basecamp/omarchy/commit/691282dc917019abedce21196ed9b9b980e145d7) — Omabot: Carry guarded addressed input through Voice
- [a0529596a7e0](https://github.com/basecamp/omarchy/commit/a0529596a7e0f2b857f4c80b99e5a3d08df158e1) — Omabot: Exercise readiness in the addressed dispatch fixture
- [9f30ef486ee5](https://github.com/basecamp/omarchy/commit/9f30ef486ee51b0bcbfaed22d30cc616549047af) — Omabot: Use the updated addressed dispatch fixture on Pointer
- [703381941d28](https://github.com/basecamp/omarchy/commit/703381941d28e32345fe5582c769298ee90e3246) — Omabot: Use the updated addressed dispatch fixture on Voice
- [b0454bce4c1f](https://github.com/basecamp/omarchy/commit/b0454bce4c1fd6b3008a57f47114317b05051f61) — Omabot: Keep routed screen history private and pin listed windows
- [4d75d999e8d3](https://github.com/basecamp/omarchy/commit/4d75d999e8d33b508c701dae93f5f58d550aedf9) — Omabot: Keep approval visible and recheck keys before dispatch
- [04e9f17cd5fe](https://github.com/basecamp/omarchy/commit/04e9f17cd5fea64da43a68b23ba365f68919c109) — Omabot: Carry visible approval through Pointer
- [9be0179a5eb4](https://github.com/basecamp/omarchy/commit/9be0179a5eb435d36e4a3607607c356f12e0b428) — Omabot: Carry visible approval through Voice
- [980f172fa0dd](https://github.com/basecamp/omarchy/commit/980f172fa0dd2ab7aa559cf44d7acc91bb9c755a) — Omabot: Check the resident notification’s updated action
- [b24d73cec963](https://github.com/basecamp/omarchy/commit/b24d73cec963c9bd5e50abfd9b5e2025d9455279) — Omabot: Use the resident notification regression on Pointer
- [d65ddca6882a](https://github.com/basecamp/omarchy/commit/d65ddca6882ae1eb613c1aaa904a34d51684f225) — Omabot: Use the resident notification regression on Voice
- [65613d80b91e](https://github.com/basecamp/omarchy/commit/65613d80b91e81c32d300d93c10d097f7ee23704) — Omabot: Give the keyboard approval fixtures a window identity
- [5b5393c71cf8](https://github.com/basecamp/omarchy/commit/5b5393c71cf84e0b9c8f34844d22bea423e984bf) — Omabot: Keep Pointer on the verified approval fixture
- [71a9c6ea09cb](https://github.com/basecamp/omarchy/commit/71a9c6ea09cbbf1b329985a4cf8375eb1dad0c84) — Omabot: Keep Voice on the verified approval fixture
- [53caae0fe109](https://github.com/basecamp/omarchy/commit/53caae0fe109683469db222ddfa947944374d2eb) — Omabot: Keep submission keys out of fallback drafts
- [54654cfb34d2](https://github.com/basecamp/omarchy/commit/54654cfb34d220c4e0934fa0ac5e29ae229be1e9) — Omabot: Merge commit &#x27;96759327afb064b6e3516a2a02cc09c41e8cc6d9&#x27; into HEAD
- [96759327afb0](https://github.com/basecamp/omarchy/commit/96759327afb064b6e3516a2a02cc09c41e8cc6d9) — Omabot: Share dispatch and approval paths for computer actions
- [a66dec91fb88](https://github.com/basecamp/omarchy/commit/a66dec91fb88289bdc8e6b9b05a46e876ea82dfd) — Omabot: Merge commit &#x27;37a3a84c2491e24a596e04b8099b2d6cbfa56625&#x27; into HEAD
- [37a3a84c2491](https://github.com/basecamp/omarchy/commit/37a3a84c2491e24a596e04b8099b2d6cbfa56625) — Omabot: Check pointer ownership in one place
- [87e9c3f33bfd](https://github.com/basecamp/omarchy/commit/87e9c3f33bfd3ebb45731e5b6ec1c8e273c21e99) — Omabot: Simplify Voice intent and preview handoff
- [f6403e21ac4a](https://github.com/basecamp/omarchy/commit/f6403e21ac4abcb575871ccec8e81f29d7d6a2b4) — Omabot: Keep Pointer on the current Consent head
- [fe670313d090](https://github.com/basecamp/omarchy/commit/fe670313d0900dce37a5b47d259adacb2c81b373) — Omabot: Bring Consent up to date with quattro
- [2f4d78b3ff9d](https://github.com/basecamp/omarchy/commit/2f4d78b3ff9d3971bac2bbbb4b8bf328cd82407d) — Omabot: Keep Voice on the current Pointer head
- [8af7366fe6a5](https://github.com/basecamp/omarchy/commit/8af7366fe6a56df9f6fd2418ea9196270fbbcc3b) — Omabot: Verify pointer moves and recheck screenshots after drawing the marker
- [cfc8ee0e23c8](https://github.com/basecamp/omarchy/commit/cfc8ee0e23c8feebcc224994229b5ac1d99cec18) — Omabot: Check drag destinations and takeovers through release
- [039a74c10aa5](https://github.com/basecamp/omarchy/commit/039a74c10aa59b8afff73950a540cc269be78957) — Omabot: Keep Pointer on the current Consent head
- [8b02f0b70a80](https://github.com/basecamp/omarchy/commit/8b02f0b70a80662993c6f94c23fe6d8d8d185bfe) — Omabot: Carry approvals through addressed input and downloads
- [97dc6b95318c](https://github.com/basecamp/omarchy/commit/97dc6b95318cc2855e728cdbe27cb6f23e364255) — Omabot: List current Voice windows and refuse unsupported private launches
- [b8657966b64c](https://github.com/basecamp/omarchy/commit/b8657966b64c83aef75297f12e11cb17e56c075a) — Omabot: Cover drag refusal before input at a monitor gap
- [a6088ef3b9df](https://github.com/basecamp/omarchy/commit/a6088ef3b9dfdd82ec756a7d0e0eea97b709517f) — Omabot: Keep Voice on the current Pointer head
- [14ed132c9ced](https://github.com/basecamp/omarchy/commit/14ed132c9ceda70e2f02eed7e86ccf69cd3a471a) — Omabot: Use the reviewed Consent fixture
- [c891b16baaa1](https://github.com/basecamp/omarchy/commit/c891b16baaa1f11aef7e3c09ec53e728fe998daf) — Omabot: Use the reviewed Pointer stack fixture
- [99a8b700eba2](https://github.com/basecamp/omarchy/commit/99a8b700eba2d434a8a831357c1bd03dd1a99974) — Omabot: Check the exact prompt arguments for shortcut approval
- [0e5805d13af5](https://github.com/basecamp/omarchy/commit/0e5805d13af51a97930f20215a686037efbab586) — Omabot: Recheck accessibility click targets inside the pointer driver
- [075953332745](https://github.com/basecamp/omarchy/commit/075953332745f63e7a7052048d0fe495ac4198fe) — Omabot: Keep Voice on the guarded Pointer head
- [68aa502c33b5](https://github.com/basecamp/omarchy/commit/68aa502c33b59aaa72d4a459db1ba856be0a17c3) — Omabot: Route Space aliases and foreground typing through consent checks
- [a6793274e953](https://github.com/basecamp/omarchy/commit/a6793274e953f5ba7b859c93ceb3c05f35f26123) — Omabot: Keep Pointer on the final Consent checks
- [f7ea1dd87e18](https://github.com/basecamp/omarchy/commit/f7ea1dd87e181db7fb47c08328dcd8fb4ecd43ab) — Omabot: Keep Voice on the final Pointer stack
- [af7920f1fac8](https://github.com/basecamp/omarchy/commit/af7920f1fac867d6d9b2567dae0bd0f558c57c8b) — Omabot: Cancel dismissed approvals and pin select names
- [895824fbc604](https://github.com/basecamp/omarchy/commit/895824fbc60457a50a82b168d351492b93abf684) — Omabot: Carry the latest Consent fixes into Pointer
- [51e13cf54d88](https://github.com/basecamp/omarchy/commit/51e13cf54d880b69b9baf0221d8cc8e2e754b11b) — Omabot: Carry the latest Pointer stack into Voice
- [d0e647750430](https://github.com/basecamp/omarchy/commit/d0e64775043018f4aae9c4c71c7b2099914b1a90) — Omabot: Wait for nested-desktop fixture processes before reading procfs
- [a9e004139825](https://github.com/basecamp/omarchy/commit/a9e0041398253ca59af8c4a1f35e71cbfa70678b) — Omabot: Use the synchronized Consent fixture
- [b0cde36ec72b](https://github.com/basecamp/omarchy/commit/b0cde36ec72bb0baee47430ec35dc358a8631dc5) — Omabot: Use the synchronized Pointer stack fixture
- [ee62bb3b0850](https://github.com/basecamp/omarchy/commit/ee62bb3b0850f55d4124b0d151b6a23f9730be2c) — Omabot: Set the Wi-Fi regulatory country from the time zone
- [662479ad086c](https://github.com/basecamp/omarchy/commit/662479ad086c3e45188af38fc76ae71085e58de6) — Omabot: Resolve geographic time zone aliases for Wi-Fi
- [077a2e02fc37](https://github.com/basecamp/omarchy/commit/077a2e02fc370470939d926c5f59352f40470039) — Omabot: Apply the Wi-Fi country migration without prompting
- [73a9cb057aa7](https://github.com/basecamp/omarchy/commit/73a9cb057aa79d23830d2659e0f8ff658305cc4e) — Omabot: Enable Wi-Fi autoconnect after successful manual joins
- [4f55c7445b15](https://github.com/basecamp/omarchy/commit/4f55c7445b15798edd046d64f70c13f380c0e0cb) — Omarchybot: Merge pull request #23530 from omacom/wifi-autoconnect-after-manual-connect
- The complete commit/author list is in `data/upstream/credits.json` and the report.

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
