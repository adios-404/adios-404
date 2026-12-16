**Maintainer**, [tmux for Windows](https://github.com/tmux/tmux-windows), an official repo in the tmux org ([set up 10 Dec 2026 by tmux's maintainer](https://github.com/tmux/tmux/pull/5993#issuecomment-7584352648)) · **Commit access**, [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) (23.1k★; [merged #1006](https://github.com/zsh-users/zsh-syntax-highlighting/pull/1006))

**30 changes landed in 18 projects; 10 of the projects ship them in a release.** 20 merged PRs, plus 10 maintainer-applied commits, mailing-list patches and co-authored commits; each one linked below.

### Start here

- **Linux kernel builds:** [linux-prelude](https://github.com/adios-404/linux-prelude), an experimental kbuild change with precompiled headers; clean x86_64 defconfig build **2.18x faster** on GitHub's standard 4-vCPU runner ([run](https://github.com/adios-404/linux-prelude/actions/runs/49745075709)); **1.97x** with the smaller 23-header list planned for review ([run](https://github.com/adios-404/linux-prelude/actions/runs/49755492603)); 0 unexplained objects in either
  - Clang bug found while precompiling kernel headers: [llvm #251824](https://github.com/llvm/llvm-project/issues/251824); 2 kernel patches (libceph, mm) in the Ceph tree's [testing branch](https://github.com/ceph/ceph-client/commits/testing): [7ccf5282](https://github.com/ceph/ceph-client/commit/7ccf52823ddf), [52117d17](https://github.com/ceph/ceph-client/commit/52117d176e39)
- **tmux for Windows** (tmux: 50.9k★): one `tmux.exe`, no Cygwin, MSYS2 or WSL; x64 and Arm64 [releases](https://github.com/tmux/tmux-windows/releases); first outside PR [merged](https://github.com/tmux/tmux-windows/pull/1)
  - Began as [tmux #5993](https://github.com/tmux/tmux/pull/5993): ten of tmux's own files change, +38 -9 lines; 3 credited commits on tmux master, for the next release: [f90b211d](https://github.com/tmux/tmux/commit/f90b211d10ab623e81daf61af39eda9073ff7e08), [6abcd203](https://github.com/tmux/tmux/commit/6abcd203f8a2479de97edb31dfd13befbcb0fbb0), [bfe215b5](https://github.com/tmux/tmux/commit/bfe215b592cc11d917055e868457a1daa2a492ab)
- **TCP in gVisor's netstack** (20.3k★; used in [Tailscale](https://github.com/tailscale/tailscale/blob/main/go.mod), [Pangolin's newt](https://github.com/fosrl/newt/blob/main/go.mod) and [Podman's gvproxy](https://github.com/containers/gvisor-tap-vsock#gvisor-tap-vsock))
  - BBRv3 + pacing, built and proposed in [RFC #17679](https://github.com/gvisor/gvisor/issues/17679): 1% loss, simulated: CUBIC 3.41 → BBR 81.4 Mbit/s; maintainer-assigned; on the [14 Jan 2027 community meeting](https://github.com/gvisor/gvisor/issues/17679#issuecomment-7334884228) agenda; not merged
  - Same BBR in a test build of Tailscale: Tailscale SSH goes from 1.0 to 20.6 Mbit/s, level with kernel BBR ([#17993](https://github.com/tailscale/tailscale/issues/17993#issuecomment-7478441866))
  - 3 fixes merged into the IETF's BBR draft (next revision after -07): [#131](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/131), [#133](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/133), [#135](https://github.com/ietf-wg-ccwg/draft-ietf-ccwg-bbr/pull/135); 4 merged in gVisor, all shipped (below)
- **zsh support for ShellCheck** (40.5k★): [#809](https://github.com/koalaman/shellcheck/issues/809), open since 2016, the [most-upvoted issue](https://github.com/koalaman/shellcheck/issues?q=is%3Aissue+sort%3Areactions-%2B1-desc)
  - On 1,474 zsh files, every file parses (440 stop on master with -s bash), and warnings drop from 14,166 to 3,641 ([comment](https://github.com/koalaman/shellcheck/issues/809#issuecomment-7192246980), [corpus](https://github.com/adios-404/shellcheck-zsh-corpus)); 2 fixes shipped in v0.12.0 (below)
- **zsh-syntax-highlighting:** case/for/function highlighting, [#1003](https://github.com/zsh-users/zsh-syntax-highlighting/pull/1003): on the #1000 corpus, master flags 69 of the 178 valid inputs and this branch 16

### Shipped in releases

- **Tailscale** (40.9k★) [v1.104.5](https://github.com/tailscale/tailscale/releases/tag/v1.104.5) to [v1.106.6](https://github.com/tailscale/tailscale/releases/tag/v1.106.6): `TS_NETSTACK_ENABLE_RACK`, an opt-out for the RACK stalls in tailscale serve, Tailscale SSH and tsnet · [949adb0f](https://github.com/tailscale/tailscale/commit/949adb0f6c6fe05b47f778a56a2ba96351cf1ce1)
- **gVisor** [release-20261207.4](https://github.com/gvisor/gvisor/releases/tag/release-20261207.4): lingering close 5002 → 0.04 ms ([#16787](https://github.com/gvisor/gvisor/pull/16787)); test fixes ([#17099](https://github.com/gvisor/gvisor/pull/17099), [#16788](https://github.com/gvisor/gvisor/pull/16788)) and leak-profile tests ([#18166](https://github.com/gvisor/gvisor/pull/18166)); co-author, [77908db3](https://github.com/gvisor/gvisor/commit/77908db33f4f1af20d5b1c88e8805e3811b1ded5)
- **curl** (43.8k★) [8.24.0](https://github.com/curl/curl/blob/curl-8_24_0/RELEASE-NOTES), named in the release notes: CURLOPT_FRESH_CONNECT docs fix · [2d3588ad](https://github.com/curl/curl/commit/2d3588ad21d99ae193b19598d9f555c20082e0fd)
- **NATS server** (21.4k★) [v2.15.3](https://github.com/nats-io/nats-server/releases/tag/v2.15.3), credited: Nats-Msg-Id header: 2.22ms → 1.21ms (~46% faster) · [#8870](https://github.com/nats-io/nats-server/pull/8870)
- **ShellCheck** [v0.12.0](https://github.com/koalaman/shellcheck/releases/tag/v0.12.0): exponential parse time on nested `$(..)` fixed, depth 20 takes 0.01 s ([#3641](https://github.com/koalaman/shellcheck/pull/3641)); shebang fix ([#3642](https://github.com/koalaman/shellcheck/pull/3642))
- **gvisor-tap-vsock** ([Podman's VM networking](https://github.com/podman-container-tools/podman/blob/main/docs/source/markdown/options/user-mode-networking.md)) [v0.9.1](https://github.com/containers/gvisor-tap-vsock/releases/tag/v0.9.1), credited: Windows TCP clock, 206-282 → 628-794 Mbit/s on Windows Server 2025 ([#767](https://github.com/containers/gvisor-tap-vsock/pull/767)); DNS follows host changes ([#763](https://github.com/containers/gvisor-tap-vsock/pull/763))
- **pasta** ([Podman's rootless networking](https://github.com/podman-container-tools/podman/blob/main/docs/tutorials/basic_networking.md)) [2026_12_04](https://github.com/podman-container-tools/podman/issues/29130#issuecomment-7427475067), credited: DNS follows host changes; 2 mailing-list series, [5 commits](https://passt.top/passt/log/?h=2026_12_04.a39d958&qt=author&q=Merchant)
- **Pangolin's newt** [1.20.1](https://github.com/fosrl/newt/releases/tag/1.20.1), credited: gVisor's RACK off; 2.8 MB, a burst of loss: 4 of 5 stuck at 120 s → 0.9–1.0 s · [#476](https://github.com/fosrl/newt/pull/476), docs [#152](https://github.com/fosrl/docs/pull/152)
- **Envoy Gateway** [v1.10.1](https://github.com/envoyproxy/gateway/releases/tag/v1.10.1) ([cherry-pick](https://github.com/envoyproxy/gateway/pull/10837/commits)): tests run offline; these 8 cases failed before; now all 839 pass · [#10591](https://github.com/envoyproxy/gateway/pull/10591)
- **Keploy** (20.3k★) [v3.7.15](https://github.com/keploy/keploy/releases/tag/v3.7.15), credited: test fix ([#5204](https://github.com/keploy/keploy/pull/5204)); co-author, [d8b8ee55](https://github.com/keploy/keploy/commit/d8b8ee55d579aaf0c97abf7438d8881cab4c2a60)

### Merged, ships next

- **rclone** (61.7k★): `--delete-during` and `--delete-before` no longer delete destination files after errors · [#10357](https://github.com/rclone/rclone/pull/10357)
- **kitty** (36.1k★): clone-in-kitty no longer spins at 100% CPU when PATH has a space · [#11004](https://github.com/kovidgoyal/kitty/pull/11004)
- **zsh:** `_dladm` completion fix ([#189](https://github.com/zsh-users/zsh/pull/189)), applied as [19118de9](https://github.com/zsh-users/zsh/commit/19118de92ece2ccf432361f238f13558be7d309e)
- **zsh-completions** (7.9k★): cmake completion fix · [#1301](https://github.com/zsh-users/zsh-completions/pull/1301)
- Also merged, above: tmux ×3, IETF BBR draft ×3, zsh-syntax-highlighting #1006

<details>
<summary><b>In review:</b> <a href="https://github.com/search?q=author%3Aadios-404+is%3Apr+is%3Aopen&type=pullrequests">39 open PRs</a>, 19 in gVisor</summary>

- **curl** `--split`, one download over several connections: 300 ms and 0.1 % loss 6.8 → 35.0 Mbit/s ([#24276](https://github.com/curl/curl/pull/24276)); auth requests no longer count as redirects ([#24277](https://github.com/curl/curl/pull/24277))
- **gVisor:** per-netns `/proc/sys/net` for rootless Podman, approved ([#18267](https://github.com/gvisor/gvisor/pull/18267)); `mount_setattr(2)` for crun in runsc pods ([#18272](https://github.com/gvisor/gvisor/pull/18272)); plugin stack fix, approved ([#18379](https://github.com/gvisor/gvisor/pull/18379)); delayed-ACK room in the RTO, rest of the download (median) 1048 ms → 462 ms ([#18266](https://github.com/gvisor/gvisor/pull/18266)); RACK vs the SACK scoreboard, 130 holes: master retransmits 15 SACKed segments; this change none ([#17662](https://github.com/gvisor/gvisor/pull/17662))
- **ShellCheck:** [#3644](https://github.com/koalaman/shellcheck/pull/3644) and [#3660](https://github.com/koalaman/shellcheck/pull/3660) approved; [#3643](https://github.com/koalaman/shellcheck/pull/3643), [#3657](https://github.com/koalaman/shellcheck/pull/3657), [#3661](https://github.com/koalaman/shellcheck/pull/3661)
- **rclone** live sync, `sync --watch` for [#249](https://github.com/rclone/rclone/issues/249) (open since 2015): with 1,000,000 files in 101,011 directories, watching starts in 0.75s ([comment](https://github.com/rclone/rclone/issues/249#issuecomment-6906398624)); fixes [#10358](https://github.com/rclone/rclone/pull/10358) to [#10361](https://github.com/rclone/rclone/pull/10361)
- **wireguard-go:** RACK off in netstack; 2.8 MB, a burst of loss: 4 of 5 stuck at 120 s → 0.94–0.99 s ([#155](https://github.com/WireGuard/wireguard-go/pull/155))
- **Envoy:** original_dst port from filter state ([#49069](https://github.com/envoyproxy/envoy/pull/49069)) · **winget:** tmux for Windows package ([#503399](https://github.com/microsoft/winget-pkgs/pull/503399))

</details>

**Method:** reproduction first, before/after numbers in the PR; public harnesses: [netstack-rack-repro](https://github.com/adios-404/netstack-rack-repro) (gVisor RACK stall), [shellcheck-zsh-corpus](https://github.com/adios-404/shellcheck-zsh-corpus) (pinned zsh corpus)

**Now:** BBR for gVisor, [community meeting 14 Jan 2027](https://github.com/gvisor/gvisor/issues/17679#issuecomment-7334884228) · kernel build speed · curl `--split` review · tmux for Windows on winget

**Contact:** [LinkedIn](https://www.linkedin.com/in/aditya-merchant-5499091a9/)

<sub>Counts, stars and states as of 16 Dec 2026. curl, tmux and zsh apply patches themselves, so GitHub shows those PRs as closed; the commit links show they landed.</sub>
