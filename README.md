**Maintainer** of [tmux for Windows](https://github.com/tmux/tmux-windows), an official tmux repo · **Commit access** to [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) (23.1k★)

**30 changes landed in 18 projects; 10 of the projects already ship them in a release.**

### Start here

- **Linux kernel builds, 2.18x faster.** The compiler re-reads the same headers for thousands of files; [linux-prelude](https://github.com/adios-404/linux-prelude) makes it read them once. Clean default x86-64 build with Clang on GitHub's runner: 525.0 s → 241.0 s ([run](https://github.com/adios-404/linux-prelude/actions/runs/49745075709)). Experimental, not in the kernel.
- **tmux, natively on Windows.** One `tmux.exe`, no WSL or Cygwin. Began as [a pull request](https://github.com/tmux/tmux/pull/5993); tmux's creator then set up an [official repo](https://github.com/tmux/tmux-windows) for it.
- **Fast TCP on lossy networks.** BBR, Google's algorithm for deciding how fast to send, [built for gVisor](https://github.com/gvisor/gvisor/issues/17679), the container sandbox whose network code Tailscale also uses. At 1% packet loss, simulated: 3.41 → 81.4 Mbit/s. Proposed, not merged yet. 3 fixes to the IETF's BBR draft [merged](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pulls?q=author%3Aadios-404) along the way.
- **Downloads that hung for minutes.** Cause: gVisor's packet-loss recovery. Now off in [Pangolin's tunnel client](https://github.com/fosrl/newt/pull/476), with an off switch in [Tailscale](https://github.com/tailscale/tailscale/commit/949adb0f6c6fe05b47f778a56a2ba96351cf1ce1). Pangolin after a burst of loss: 4 of 5 stuck at 120 s → 0.9–1.0 s.
- **zsh support for ShellCheck,** its [most-upvoted request](https://github.com/koalaman/shellcheck/issues/809), open since 2016. All 1,474 zsh files tested now parse (440 didn't); warnings drop from 14,166 to 3,641 ([results](https://github.com/koalaman/shellcheck/issues/809#issuecomment-7192246980)). 5 pull requests in review.

### Shipped in releases

- **Tailscale** since [v1.104.5](https://github.com/tailscale/tailscale/releases/tag/v1.104.5): a switch that stops Tailscale SSH and `tailscale serve` stalling after packet loss ([commit](https://github.com/tailscale/tailscale/commit/949adb0f6c6fe05b47f778a56a2ba96351cf1ce1))
- **gVisor** [release-20261207.4](https://github.com/gvisor/gvisor/releases/tag/release-20261207.4): closing a connection no longer blocks for the whole linger timeout, 5002 → 0.04 ms ([#16787](https://github.com/gvisor/gvisor/pull/16787)); TCP no longer slows down on a false sign of loss (co-author, [commit](https://github.com/gvisor/gvisor/commit/77908db33f4f1af20d5b1c88e8805e3811b1ded5)); test work ([#17099](https://github.com/gvisor/gvisor/pull/17099), [#16788](https://github.com/gvisor/gvisor/pull/16788), [#18166](https://github.com/gvisor/gvisor/pull/18166))
- **NATS server** [v2.15.3](https://github.com/nats-io/nats-server/releases/tag/v2.15.3): stored messages load faster; with a `Nats-Msg-Id` header, 2.22ms → 1.21ms ([#8870](https://github.com/nats-io/nats-server/pull/8870))
- **ShellCheck** [v0.12.0](https://github.com/koalaman/shellcheck/releases/tag/v0.12.0): nested `$(..)` no longer takes exponentially longer to parse; 20 levels deep takes 0.01 s ([#3641](https://github.com/koalaman/shellcheck/pull/3641)); some comments no longer mistaken for the shebang ([#3642](https://github.com/koalaman/shellcheck/pull/3642))
- **curl** [8.24.0](https://github.com/curl/curl/blob/curl-8_24_0/RELEASE-NOTES), named in the release notes: clearer docs for `CURLOPT_FRESH_CONNECT` ([commit](https://github.com/curl/curl/commit/2d3588ad21d99ae193b19598d9f555c20082e0fd))
- **Podman's VM networking** ([gvisor-tap-vsock v0.9.1](https://github.com/containers/gvisor-tap-vsock/releases/tag/v0.9.1)): 206-282 → 628-794 Mbit/s on Windows Server 2025 ([#767](https://github.com/containers/gvisor-tap-vsock/pull/767)); DNS keeps working when the host's DNS changes, such as after a VPN disconnect ([#763](https://github.com/containers/gvisor-tap-vsock/pull/763))
- **Podman's rootless networking** ([pasta 2026_12_04](https://github.com/podman-container-tools/podman/issues/29130#issuecomment-7427475067)): containers follow the host's DNS changes ([5 commits](https://passt.top/passt/log/?h=2026_12_04.a39d958&qt=author&q=Merchant), sent to its mailing list as 2 patch series)
- **Pangolin** ([newt 1.20.1](https://github.com/fosrl/newt/releases/tag/1.20.1)): the hanging-download fix above ([#476](https://github.com/fosrl/newt/pull/476), [docs](https://github.com/fosrl/docs/pull/152))
- **Envoy Gateway** [v1.10.1](https://github.com/envoyproxy/gateway/releases/tag/v1.10.1): tests run without a network; 8 cases failed before, now all 839 pass ([#10591](https://github.com/envoyproxy/gateway/pull/10591))
- **Keploy** [v3.7.15](https://github.com/keploy/keploy/releases/tag/v3.7.15): test fix ([#5204](https://github.com/keploy/keploy/pull/5204)); co-author of a macOS fix ([commit](https://github.com/keploy/keploy/commit/d8b8ee55d579aaf0c97abf7438d8881cab4c2a60))

### Merged, not released yet

- **rclone** (61.9k★): `--delete-during` and `--delete-before` no longer delete files after a sync hits errors ([#10357](https://github.com/rclone/rclone/pull/10357))
- **kitty** (36.2k★): `clone-in-kitty` no longer hangs at 100% CPU when PATH contains a space ([#11004](https://github.com/kovidgoyal/kitty/pull/11004))
- **tmux** (51k★): 3 changes from the Windows port ([1](https://github.com/tmux/tmux/commit/f90b211d10ab623e81daf61af39eda9073ff7e08), [2](https://github.com/tmux/tmux/commit/6abcd203f8a2479de97edb31dfd13befbcb0fbb0), [3](https://github.com/tmux/tmux/commit/bfe215b592cc11d917055e868457a1daa2a492ab))
- **IETF BBR draft:** the 3 fixes above ([#131](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/131), [#133](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/133), [#135](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/135))
- **zsh, zsh-completions, zsh-syntax-highlighting:** completion fixes for `dladm` ([#189](https://github.com/zsh-users/zsh/pull/189), landed as [a commit](https://github.com/zsh-users/zsh/commit/19118de92ece2ccf432361f238f13558be7d309e)) and `cmake` ([#1301](https://github.com/zsh-users/zsh-completions/pull/1301)); shorter test files ([#1006](https://github.com/zsh-users/zsh-syntax-highlighting/pull/1006))
- **Not in the count:** 2 Linux kernel cleanups in the Ceph team's testing branch ([1](https://github.com/ceph/ceph-client/commit/7ccf52823ddf), [2](https://github.com/ceph/ceph-client/commit/52117d176e39)); a Clang bug found while speeding up kernel builds ([report](https://github.com/llvm/llvm-project/issues/251824))

<details>
<summary><b>In review:</b> <a href="https://github.com/search?q=author%3Aadios-404+is%3Apr+is%3Aopen&type=pullrequests">39 open pull requests</a></summary>

- **curl** `--split`: one download over several connections; 6.8 → 35.0 Mbit/s at 300 ms and 0.1 % loss, emulated ([#24276](https://github.com/curl/curl/pull/24276))
- **rclone** live sync: `sync --watch` copies changes as they happen; with 1,000,000 files in 101,011 directories, watching starts in 0.75s ([#249](https://github.com/rclone/rclone/issues/249#issuecomment-6906398624)); related fixes ([#10358](https://github.com/rclone/rclone/pull/10358) to [#10361](https://github.com/rclone/rclone/pull/10361))
- **BBR in Tailscale,** test build only: Tailscale SSH goes from 1.0 to 20.6 Mbit/s, level with the Linux kernel's BBR ([#17993](https://github.com/tailscale/tailscale/issues/17993#issuecomment-7478441866))
- **gVisor:** 19 pull requests, mostly TCP loss recovery ([example](https://github.com/gvisor/gvisor/pull/17662)); also newer container runtimes ([#18272](https://github.com/gvisor/gvisor/pull/18272)) and per-container network settings ([#18267](https://github.com/gvisor/gvisor/pull/18267))
- **zsh-syntax-highlighting:** `case`, `for` and `function` coloured correctly; valid code wrongly flagged in 16 of 178 cases, down from 69 ([#1003](https://github.com/zsh-users/zsh-syntax-highlighting/pull/1003))
- **ShellCheck:** 5 pull requests, 2 approved ([#3644](https://github.com/koalaman/shellcheck/pull/3644), [#3660](https://github.com/koalaman/shellcheck/pull/3660))
- **Also:** [Envoy](https://github.com/envoyproxy/envoy/pull/49069), [wireguard-go](https://github.com/WireGuard/wireguard-go/pull/155), [tmux for Windows on winget](https://github.com/microsoft/winget-pkgs/pull/503399)

</details>

**Method:** reproduce it first, then before/after numbers in the pull request. Public test setups: [hanging downloads](https://github.com/adios-404/netstack-rack-repro), [zsh in ShellCheck](https://github.com/adios-404/shellcheck-zsh-corpus)

**Now:** BBR at gVisor's [14 Jan 2027 community meeting](https://github.com/gvisor/gvisor/issues/17679#issuecomment-7334884228) · faster kernel builds · curl `--split` · tmux for Windows on winget

**Contact:** [LinkedIn](https://www.linkedin.com/in/aditya-merchant-5499091a9/)

<sub>Counts, stars and states as of 22 Dec 2026. curl, tmux and zsh apply patches themselves, so GitHub shows those pull requests as closed; the commit links show they landed.</sub>
