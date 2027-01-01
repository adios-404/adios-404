**Maintainer** of [tmux for Windows](https://github.com/tmux/tmux-windows), an official tmux repo · **Commit access** to [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) (23.1k★) · **Patch** in [the Linux kernel](https://github.com/torvalds/linux/commit/aa91f06bfa6723ea09ea9ebdfa0de59f21c6b24b), due in version 7.5

**40 changes landed in 22 projects; 10 of the projects already ship them in a release.** [All 40, each with its proof](https://adityamerchant.dev/work/)

### Start here

- **Linux kernel builds, 2.18x faster.** The compiler re-reads the same headers for thousands of files; [linux-prelude](https://github.com/adios-404/linux-prelude) makes it read them once. Clean default x86-64 build with Clang on GitHub's runner: 525.0 s → 241.0 s ([run](https://github.com/adios-404/linux-prelude/actions/runs/49745075709)). Experimental, not in the kernel.
- **tmux, natively on Windows.** One `tmux.exe`, no WSL or Cygwin. Began as [a pull request](https://github.com/tmux/tmux/pull/5993); tmux's creator then set up an [official repo](https://github.com/tmux/tmux-windows) for it. Preview builds [install with Scoop](https://github.com/tmux/tmux-windows#install-with-scoop).
- **Fast TCP on lossy networks.** BBR, Google's algorithm for deciding how fast to send, [built for gVisor](https://github.com/gvisor/gvisor/issues/17679), the container sandbox whose network code Tailscale also uses. At 1% packet loss, simulated: 3.41 → 81.4 Mbit/s. Proposed, not merged yet. 3 fixes to the IETF's BBR draft [merged](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pulls?q=author%3Aadios-404) along the way.
- **Downloads that froze.** Cause: one gVisor packet-loss rule, now off in [Pangolin's tunnel client](https://github.com/fosrl/newt/pull/476), with an off switch in [Tailscale](https://github.com/tailscale/tailscale/commit/949adb0f6c6fe05b47f778a56a2ba96351cf1ce1). Pangolin after a burst of loss, on an emulated network: 4 of 5 stuck at 120 s → 0.9–1.0 s.
- **zsh support for ShellCheck,** its [most-upvoted request](https://github.com/koalaman/shellcheck/issues/809), open since 2016. A working version, not submitted, parses all 1,474 zsh files tested (440 didn't parse when read as bash); warnings drop from 14,166 to 3,641 ([results](https://github.com/koalaman/shellcheck/issues/809#issuecomment-7192246980)).

### Shipped in releases

- **Tailscale** since [v1.104.5](https://github.com/tailscale/tailscale/releases/tag/v1.104.5): a setting to turn off a rule that could freeze Tailscale SSH and `tailscale serve` after data gets lost ([commit](https://github.com/tailscale/tailscale/commit/949adb0f6c6fe05b47f778a56a2ba96351cf1ce1)). The next day, James Tucker of Tailscale turned the rule off by default, in the same release
- **gVisor:** one container can no longer change another's network settings ([#18267](https://github.com/gvisor/gvisor/pull/18267)), and Podman's container starter, crun 1.31, can start containers inside it that failed before ([#18272](https://github.com/gvisor/gvisor/pull/18272)), both in [release-20261224.0](https://github.com/gvisor/gvisor/releases/tag/release-20261224.0); closing a connection with a time limit no longer keeps waiting once delivery is confirmed, 5002 → 0.04 ms ([#16787](https://github.com/gvisor/gvisor/pull/16787)), in [release-20261130.0](https://github.com/gvisor/gvisor/releases/tag/release-20261130.0)
- **NATS server** [v2.15.3](https://github.com/nats-io/nats-server/releases/tag/v2.15.3): stored messages with headers load faster; with `Nats-Msg-Id`, 2.22ms → 1.21ms ([#8870](https://github.com/nats-io/nats-server/pull/8870))
- **ShellCheck** [v0.12.0](https://github.com/koalaman/shellcheck/releases/tag/v0.12.0): nested `$(..)` no longer takes exponentially longer to parse; 20 levels deep takes 0.01 s ([#3641](https://github.com/koalaman/shellcheck/pull/3641)); some comments no longer mistaken for the shebang ([#3642](https://github.com/koalaman/shellcheck/pull/3642))
- **curl** [8.24.0](https://github.com/curl/curl/blob/curl-8_24_0/RELEASE-NOTES), named in the release notes: clearer docs for `CURLOPT_FRESH_CONNECT` ([commit](https://github.com/curl/curl/commit/2d3588ad21d99ae193b19598d9f555c20082e0fd))
- **Podman's VM networking** ([gvisor-tap-vsock v0.9.1](https://github.com/containers/gvisor-tap-vsock/releases/tag/v0.9.1)): 206-282 → 628-794 Mbit/s on Windows Server 2025 ([#767](https://github.com/containers/gvisor-tap-vsock/pull/767)); DNS keeps working when the host's DNS changes, such as after a VPN disconnect ([#763](https://github.com/containers/gvisor-tap-vsock/pull/763))
- **Podman's rootless networking** ([pasta 2026_12_04](https://github.com/podman-container-tools/podman/issues/29130#issuecomment-7427475067)): containers follow the host's DNS changes ([5 commits](https://passt.top/passt/log/?h=2026_12_04.a39d958&qt=author&q=Merchant), sent to its mailing list as 2 patch series)
- **Pangolin** ([newt 1.20.1](https://github.com/fosrl/newt/releases/tag/1.20.1)): the hanging-download fix above ([#476](https://github.com/fosrl/newt/pull/476), [docs](https://github.com/fosrl/docs/pull/152))
- **Envoy Gateway** [v1.10.1](https://github.com/envoyproxy/gateway/releases/tag/v1.10.1): tests run without a network; 8 cases failed before, now all 839 pass ([#10591](https://github.com/envoyproxy/gateway/pull/10591))
- **Keploy** [v3.7.15](https://github.com/keploy/keploy/releases/tag/v3.7.15): test fix ([#5204](https://github.com/keploy/keploy/pull/5204)); co-author of a macOS fix ([commit](https://github.com/keploy/keploy/commit/d8b8ee55d579aaf0c97abf7438d8881cab4c2a60)), in [v3.7.8](https://github.com/keploy/keploy/releases/tag/v3.7.8)

### Merged, not released yet

- **Linux kernel:** its memory profiler now names the part of the Ceph storage code that asked for memory, instead of a shared helper; [merged](https://github.com/torvalds/linux/commit/aa91f06bfa6723ea09ea9ebdfa0de59f21c6b24b) for 7.5
- **tmux** (51.1k★): cleared lines no longer come back when a pane is resized, [credited in the changes for 3.9](https://github.com/tmux/tmux/blob/3.9-rc/CHANGES#L170-L171) ([commit](https://github.com/tmux/tmux/commit/917bae26e4291957a4265f1aebdbd38194b9d9da)); 3 changes from the Windows port ([1](https://github.com/tmux/tmux/commit/f90b211d10ab623e81daf61af39eda9073ff7e08), [2](https://github.com/tmux/tmux/commit/6abcd203f8a2479de97edb31dfd13befbcb0fbb0), [3](https://github.com/tmux/tmux/commit/bfe215b592cc11d917055e868457a1daa2a492ab))
- **Git for Windows:** Git Bash opens faster, 208 → 136 ms on Windows 11 (Arm64) ([#792](https://github.com/git-for-windows/build-extra/pull/792))
- **rclone** (62.1k★): `--delete-during` and `--delete-before` no longer delete files after a sync hits errors ([#10357](https://github.com/rclone/rclone/pull/10357))
- **kitty** (36.3k★): `clone-in-kitty` no longer hangs at 100% CPU when PATH contains a space ([#11004](https://github.com/kovidgoyal/kitty/pull/11004))
- **IETF BBR draft:** the 3 fixes above ([#131](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/131), [#133](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/133), [#135](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/135))

<details>
<summary><b>In review:</b> <a href="https://github.com/search?q=author%3Aadios-404+is%3Apr+is%3Aopen&type=pullrequests">46 open pull requests</a></summary>

- **curl** `--split`: one download over several connections; 6.8 → 35.0 Mbit/s at 300 ms and 0.1 % loss, emulated ([#24276](https://github.com/curl/curl/pull/24276))
- **rclone** live sync: `sync --watch` copies changes as they happen; with 1,000,000 files in 101,011 directories, watching starts in 0.75s ([#249](https://github.com/rclone/rclone/issues/249#issuecomment-6906398624)); related fixes ([#10358](https://github.com/rclone/rclone/pull/10358) to [#10361](https://github.com/rclone/rclone/pull/10361))
- **BBR in Tailscale,** test build on an emulated network: Tailscale SSH goes from 1.0 to 20.6 Mbit/s, level with the Linux kernel's BBR ([#17993](https://github.com/tailscale/tailscale/issues/17993#issuecomment-7478441866))
- **gVisor:** 16 pull requests, mostly TCP loss recovery ([example](https://github.com/gvisor/gvisor/pull/17662))
- **zsh-syntax-highlighting:** `case`, `for` and `function` coloured correctly; valid code wrongly flagged in 16 of 178 cases, down from 69 ([#1003](https://github.com/zsh-users/zsh-syntax-highlighting/pull/1003))
- **ShellCheck:** 6 pull requests, 2 approved ([#3644](https://github.com/koalaman/shellcheck/pull/3644), [#3660](https://github.com/koalaman/shellcheck/pull/3660))
- **Also:** [Envoy](https://github.com/envoyproxy/envoy/pull/49069), [wireguard-go](https://github.com/WireGuard/wireguard-go/pull/155)

</details>

**Method:** reproduce it first, then before/after numbers in the pull request. Public test setups: [hanging downloads](https://github.com/adios-404/netstack-rack-repro), [zsh in ShellCheck](https://github.com/adios-404/shellcheck-zsh-corpus)

**Now:** BBR at gVisor's [14 Jan 2027 community meeting](https://github.com/gvisor/gvisor/issues/17679#issuecomment-7334884228) · faster kernel builds · curl `--split`

**Contact:** [LinkedIn](https://www.linkedin.com/in/adios404)

<sub>Counts, stars and states as of 31 Dec 2026. curl and tmux apply patches themselves, so GitHub shows those pull requests as closed; the commit links show they landed.</sub>
