# Changelog

All notable changes to RF Swift are recorded here. The format is based on
Keep a Changelog (https://keepachangelog.com), and the project aims to follow
semantic versioning. Dates are ISO-8601 (YYYY-MM-DD).

## [12-29-2026] - v4.2.0

### Added

- Workbench agent (MCP): commands run as bounded background jobs.
  `execute_command` waits up to `wait_seconds` (60 s by default) and then
  returns the output so far and a `job_id` while the command keeps running;
  `job_output`, `cancel_job` and `list_jobs` follow it up, `max_seconds` ends
  timed captures. Output is cleaned of terminal escapes, written to the
  mission's `agent-workspace/jobs/` (32 MiB cap) and returned as a bounded
  excerpt. Every job stops when the agent disconnects.
- Workbench agent (MCP): interactive sessions (`session_start`,
  `session_send` with an `expect` pattern, `session_close`) for pm3,
  bluetoothctl, gatttool, serial consoles, OpenOCD, gdb and other programs
  that keep a prompt.
- Workbench agent (MCP): RF transmission gate. Commands that transmit (SDR
  TX, replay, Wi-Fi/802.15.4/BLE injection, rogue access points, cellular
  base stations and UEs) are refused unless **Allow commands that transmit
  RF** is enabled in the Agent settings (`--mcp-tx`); even then each one must
  be declared (`transmits: true`) and described in `purpose`.
- Workbench agent: RF Swift skills and subagents. Connecting an agent writes
  the RF Swift skills (mission workflow, findings qualification, mission
  board, SDR setup, spectrum survey, Wi-Fi, Bluetooth/BLE, IoT radios,
  RFID/NFC, hardware interfaces, firmware, automotive CAN, cellular lab, ...)
  to `.claude/skills` and `.agents/skills`, and six specialist subagents to
  `.claude/agents` and `.opencode/agents`, in the mission's agent workspace;
  `AGENTS.md`/`CLAUDE.md` index them.

- Workbench: compliance mapping. Findings carry weakness classes (set in the
  finding editor or by an agent through `map_compliance`, otherwise inferred from
  the type and title) mapped to EN 18031 (EU Radio Equipment Directive), ETSI EN
  303 645, the OWASP IoT Top 10 and IEC 62443-4-2. The finding editor previews the
  requirements and the Markdown report lists them per finding and in a compliance
  table. The tables are not yet reviewed against the standard texts.
- Workbench agent: per-mission RF scope (**RF scope** in the Agent panel):
  transmit bands, in-scope target addresses and excluded addresses, readable by the
  agent (`read_scope`) and enforced by the transmission gate. With a scope, every
  transmission states `tx_frequency_hz` inside a band, command-line frequencies of
  known transmit tools are cross-checked, transmitting commands may only name
  in-scope addresses, and excluded addresses are refused on any command.

- Workbench agent: the six RF Swift specialist agents are also written for Codex
  (`.codex/agents/*.toml`, which inherit the mission's MCP server), Kimi Code
  (`.kimi-code/agents/*.md`) and Mistral Vibe (`.vibe/agents/*.toml`). Vibe
  subagents cannot use MCP tools, so for Vibe they are agents to start the session
  as; **Start as** in the Agent settings starts Mistral Vibe (`--agent`) or Kimi Code
  (`--agent-file`) as the chosen specialist.
- Workbench agent: two skills, `rfswift-iot-device-assessment` (assessing a
  whole device: interface inventory from the FCC ID and teardown, RF scope, order
  of work, hardware, cross-interface chains) and `rfswift-red-en18031-assessment`
  (Radio Equipment Directive test plan and per-mechanism evidence matrix);
  `rfswift-findings-qualification` covers attack chains.

### Fixed

- Installer: on a host that is not Arch but has pacman installed (Fedora pulls it in
  with `arch-install-scripts`), `get_rfswift.sh` detected Arch and ran `sudo pacman`,
  trying to install Arch's core packages, instead of using `dnf` and the RPM
  ([#91](https://github.com/PentHertz/RF-Swift/issues/91)). `/etc/os-release` (`ID`,
  `ID_LIKE`) now decides, and pacman is only looked at when that file is missing; the
  same fix applies to `scripts/common.sh`. Contributed by @Mcpineapple (#92).
- Installer: the version used when the latest release cannot be looked up was
  still 3.0.1; it is now the current release.
- CI: a transient error from the Go module proxy or checksum database (for example
  an HTTP/2 `stream error ... INTERNAL_ERROR` from sum.golang.org) failed the
  modules audit while it built osv-scanner, and could fail any job that installs a
  Go tool (Wails, nfpm, gosec, govulncheck). Those steps and `go mod download` now go
  through `.github/scripts/go-retry.sh`, which retries up to four times with a
  growing delay; verification is unchanged, and a checksum mismatch fails at once
  without a retry.
- Workbench agent (MCP): cancelling a tool call in the coding-agent CLI (Esc)
  had no effect: the server ignored `notifications/cancelled` and answered one
  request at a time, so a cancelled `execute_command` kept waiting (60 s by
  default) and every other call, `cancel_job` included, waited behind it. Tool
  calls now run concurrently (store-writing tools stay serialised), and a
  cancelled call sends no response and stops its command, or sends Ctrl-C to the
  program it drives in a session.
- Workbench: captures with the `.cu8` (RTL-SDR, rtl_433), `.cu16`, `.sc16`, `.fc32` and `.cf64`
  sample formats are classified as IQ recordings; they used to be listed as plain files.

### Changed

- Workbench agent (MCP): findings saved by an agent are stored as `draft`
  with origin `agent` (marked **AI** in the findings list), and an agent can
  no longer change a finding the operator wrote or edited; `save_finding`
  used to replace any finding with the same ID and accept any status.

- Go 1.27.5 (was 1.27.4), which fixes four standard-library vulnerabilities that
  govulncheck reported as reachable from RF Swift: GO-2026-7052 and GO-2026-7051
  (excessive CPU use in HTTP/2 trailers and IDNA processing), GO-2026-7049 (an
  HTTP/2 connection through an HTTPS proxy pooled under the target's authority)
  and GO-2026-7038 (memory use from unused JSON decoding errors).
- Dependencies: `golang.org/x/net` 0.65.0 (fixes GO-2026-7051 and GO-2026-7052 in
  the module), `golang.org/x/crypto` 0.62.0 and the rest of the golang.org/x group,
  the moby client 0.6.4 and API 1.57.1, lipgloss 1.1.1, go-keyring 0.2.9, age 1.4.0,
  sigstore-go 1.4.2, and Wails 2.17.6 (Linux drag-and-drop and two macOS crash
  fixes; the Wails CLI used by the builds follows). `youmark/pkcs8` takes upstream's
  fix that returns an error, instead of panicking, on an encrypted key with a
  malformed IV or ciphertext length (used when the remote agent reads its keys).
  This supersedes the open Dependabot pull requests.

## [11-12-2026] - v4.1.1

### Added

- Qubes OS: `rfswift host qubes` checks a qube for RF Swift (USB proxy and
  attached devices, the virtual USB bus, rootful engine storage across AppVM
  restarts, rootful Podman access, root-owned workspaces, default devices the
  qube lacks), and `rfswift host qubes setup` fixes it in one root script it
  prints first (`--dry-run` prints only): `vhci-hcd` loaded at every start so
  `/dev/bus/usb` exists before a device is attached from sys-usb, bind-dirs
  for `/var/lib/containers` and `/var/lib/docker`, the rootful Podman socket
  usable by the user, docker group re-applied at boot, workspaces given back
  to the user, `/dev/dri` dropped from the defaults. AppVMs get
  `/rw/config/qubes-bind-dirs.d/50_rfswift.conf` and
  `/rw/config/rc.local.d/50-rfswift.rc`; TemplateVMs and StandaloneVMs get
  `/etc` directly. `rfswift doctor` and the Workbench's Engine doctor show the
  same checks; the Workbench has a **Set up for Qubes** button (polkit).
- Qubes OS, Nix engine: `rfswift host qubes setup` repairs the Nix daemon of
  a Determinate Nix installed in the template. Its unit runs
  `/usr/local/bin/determinate-nixd`, which no AppVM sees (an AppVM's
  `/usr/local` is its own), so the daemon failed at boot and every Nix build
  ended with "cannot open connection to remote store 'daemon'". When the
  unit's binary is missing, a drop-in runs the Nix profile's own
  `nix-daemon` (re-applied at every boot of an AppVM). `/nix` is kept across
  restarts (bind-dirs), seeded from the live store so the environments built
  before the setup survive the first restart.
- Qubes OS, Docker: the setup starts `docker.socket` at every boot of an
  AppVM (enables it in a TemplateVM or StandaloneVM), keeps
  `/var/lib/docker` across restarts and gives the user the socket: the
  `docker` group plus a `docker.socket` drop-in that re-applies the user's
  ACL whenever the socket is created, so access survives a daemon restart
  without a new login. It never restarts a running daemon.
- Qubes OS: the engines' storage (`/var/lib/containers`, `/var/lib/docker`,
  and `/var/lib/containerd`, where Docker's containerd image store keeps
  images) and `/nix` are switched to their persistent copy right away
  instead of at the next restart, keeping what they hold. Until then they
  sat on the AppVM's root volume, as small as the template's root (often
  too small for one RF Swift image: Docker failed with "no space left on
  device") and discarded at the restart. A store whose engine runs
  containers, or that does not fit in `/rw`, switches at the next restart
  as before.
- Qubes OS: `rfswift host qubes` warns when the private volume (where
  bind-dirs keeps images and the Nix store) has less than 20 GiB free, with
  the dom0 command to grow it.
- Qubes OS: the setup blacklists `dvb_usb_rtl28xxu`, the DVB-T driver that
  claims RTL2832U dongles on every attach. nixpkgs' rtl-sdr does not detach
  it, so native tools failed with `usb_claim_interface error -6`;
  `--no-rtl-blacklist` keeps it.
- Podman: `podman_mode = auto|rootless|rootful` in `[general]` (env:
  `RFSWIFT_PODMAN_MODE`). With `rootful`, a non-root RF Swift and the
  Workbench drive the system Podman service through its socket: rootful
  device access (cgroup rules, root-only nodes, realtime limits) without
  sudo, while audio, X11, home, workspaces and config stay the user's. The
  podman CLI calls RF Swift makes are routed to the same service
  (`CONTAINER_HOST`); a `CONTAINER_HOST` you set yourself still wins.
- SELinux: on a host with SELinux enforcing, unprivileged containers (Docker
  and Podman) are created with `label=disable`; without it they could not
  read their own workspace, reach the X11 socket or open USB nodes. Opt out
  with `[container] selinux_label = keep` or `RFSWIFT_SELINUX_LABEL=keep`;
  `rfswift doctor` reports which applies.
- Qubes OS: with a device attached, `rfswift host qubes` shows how to stream
  through sys-usb. librtlsdr's default async transfers (15 x 256 KiB) make the
  USB proxy drop the device; 16 KiB transfers (`rtl_sdr -b 16384`, GQRX
  `rtl=0,buflen=16384`) or sync mode stream at 1 MS/s.

### Changed

- `rfswift update` updates the way rfswift was installed, after one Yes/No
  question (`--yes` for scripts, `--check` to only look). A deb, rpm or
  pacman install gets the release's package for its architecture, installed
  with apt-get, dnf/yum/zypper or pacman through sudo; the Homebrew cask runs
  `brew upgrade --cask rfswift`; a standalone binary is replaced in place,
  with sudo when its directory needs it (`/usr/local/bin`). It used to ask
  "Do you want to update?" and only then say a packaged install had to be
  upgraded by hand, with placeholders instead of the package name. It shows
  what it will do before asking, checks the result with `rfswift --version`,
  and warns when another `rfswift` earlier in `PATH` would still start the
  old version. The prompt accepts y/n (it wanted the word "yes"); the
  update no longer detects a container engine or prints the version notice
  twice. Installs from the Windows installer get the link to the new one.
- The version notice shown by other commands says what to run:
  "RF Swift 4.0.5 is available (you have 4.0.4). Update with: rfswift update".
- Go 1.27.4 for both modules and in `scripts/common.sh` (checksums pinned).
- Dependencies: pflag 1.1.0, cheggaaa/pb 3.3.0, `golang.org/x/sys` 0.50.0,
  `golang.org/x/mod` 0.43.0, `golang.org/x/term` 0.48.0, bubbletea 2.1.1,
  lipgloss 2.1.0 and go-winio 0.6.4. The Workbench takes sigstore-go 1.4.0
  (with sigstore 1.11.3, rekor 1.6.0 and grpc 1.85.0).
- CI: codeql-action upload-sarif 4.39.3 and setup-dotnet 6.1.0. The
  Workbench Makefile installs the Wails CLI 2.17.1, as CI does (it pinned
  2.15.0).

### Fixed

- `rfswift update` verifies every download against the release's SHA-256
  checksums and refuses a file that does not match or is not listed. It
  installed the archive without any check.
- `rfswift update` on Windows looked for `rfswift` instead of `rfswift.exe`
  in the release zip, and on Linux riscv64 it reported the architecture as
  unsupported although the release ships it.
- `rfswift update` downloaded and unpacked into fixed names in the shared
  temporary directory (`/tmp/rfswift_extracted`), which another local user
  could prepare in advance, and unpacked every archive entry as given. It
  now uses a private directory and reads only the `rfswift` entry.
- Download progress bar: the percentage ended in "%%" and its color leaked
  into the next line; without a terminal (logs, pipes) no bar is drawn.

- `sudo rfswift run|exec` and `sudo rfswift host audio enable|unload`: pactl,
  `systemctl --user`, pw-cli and the PulseAudio client now run in the
  invoking user's session (their uid, `XDG_RUNTIME_DIR` and session bus).
  They used to talk to root's empty session, so the TCP module containers
  play through was never loaded ("Connection refused"), and the fallback
  could start an audio server as root.
- `rfswift exec` (Linux) loads the audio server's TCP module again for the
  container's `PULSE_SERVER`, as `run` does at creation: the module does not
  survive a reboot, a logout or a PipeWire restart, so a container entered
  again afterwards had no sound. The Workbench already did this for its
  terminals.
- Workspaces under sudo: the default `~/rfswift-workspace/<name>` is in the
  invoking user's home instead of `/root`, and the directories created there
  belong to the user. The remote agent's default workspace follows the same
  rule.
- Rootless detection: Podman counts as rootless only when the process really
  uses the per-user service; device checks, serial hot-plug and the rootless
  restrictions no longer assume "not root" means rootless.
- PipeWire detection looked for `/run/user/<name>/pipewire-0`; it is
  `/run/user/<uid>`.
- Rootless Podman with crun: creating a container from the Workbench (or
  with `rfswift run`) failed at start with "looking up supplemental groups
  ... Unable to find group keep-groups". To keep the user's supplementary
  groups (plugdev, dialout) inside the container RF Swift set
  `GroupAdd: keep-groups`, but `keep-groups` is a podman CLI keyword that
  the Docker-compatible API looks up as a group name. RF Swift now sets the
  OCI annotation it stands for (`run.oci.keep_original_groups=1`), which
  the API passes through: the container starts and keeps the groups.
- Nix engine readiness: `rfswift doctor`, the Workbench's engine doctor and
  `rfswift run|create --engine nix` asked only whether a `nix` binary
  exists, so a multi-user install whose daemon cannot start showed "ready"
  and then failed every build with a raw Nix error. They now ask the store
  (`nix store info`) and say why it does not answer and how to fix it.
- Workbench: confirmation dialogs without an option (Docker access, removing
  device rules, stopping the Lima VM, ...) showed an empty checkbox; the
  option row's inline style overrode its `hidden` attribute.
- USB hot-plug with `rfswift run|create` (CLI): a device tree given as a
  device mapping (`/dev/bus/usb`, `/dev/snd`, `/dev/input` in the default
  `config.ini`) was expanded by Docker/Podman into the nodes present at
  creation, so a dongle plugged in, re-plugged or forwarded later (sys-usb,
  usbipd, the Lima VM) never appeared in the container. It is bind-mounted
  now, with the cgroup rule of its major, as the Workbench and the profiles
  already did. Verified with an RTL-SDR attached from sys-usb to a running
  container.
- CI: osv-scanner failed the Workbench audit on GO-2026-6872 and
  GO-2026-6875 (echo, a Wails dependency). echo 4.16.3 fixes both, as its
  release notes and the GitHub advisories say, but the Go vulnerability
  database entries list every v4 release as affected. Both are ignored in
  `go/rfswift-workbench/osv-scanner.toml` until 2027-02-11.

## [11-01-2026] - v4.0.5

### Added

- Workbench: the image field of the create dialog (Docker, Podman and Lima
  missions) suggests the official images Docker Hub publishes for the
  host's architecture, the list `rfswift images remote` shows, instead of
  names that did not always match a published image. With a remote agent
  connected, the list comes from the agent's host (new `images.published`
  control method). It is fetched once and cached for 6 hours in
  `~/.cache/rfswift` (or `$XDG_CACHE_HOME/rfswift`) on Linux,
  `~/Library/Caches/rfswift` on macOS and `%LocalAppData%\rfswift` on
  Windows; **Refresh list** fetches it again, and the last list is still
  offered when Docker Hub cannot be reached. A run under sudo shares the
  user's cache.
- Workbench: the Configure dialog shows a progress bar with the current step
  (stopping the container, rewriting its configuration, restarting the
  engine, starting it again...) while capabilities, devices, bind mounts and
  other settings are added or removed, also when the change runs as root.
- Workbench Agent settings: a program path for each coding-agent CLI, with a
  **Browse...** button that shows hidden folders such as `.nvm`, for a CLI
  installed where the Workbench does not look. Without one, the search now
  also covers nvm and fnm Node versions (newest first), pnpm, yarn, deno
  and mise, which a desktop launcher's `PATH` usually lacks, and the CLI
  starts with its own folder first on `PATH` so an npm-installed CLI finds
  its `node`. A wrong path is refused when the settings are saved.
- Workbench terminals: zoom with Ctrl + / Ctrl - / Ctrl 0 (Cmd on macOS),
  Ctrl + mouse wheel or a trackpad pinch, or the right-click menu. One size
  (8 to 32 px) applies to every terminal and is remembered; the shell is
  told its new size. Ctrl+Shift+- still reaches the shell.

### Changed

- Wails 2.17.1 for the Workbench, and in CI.
- Workbench: CyberChef 11.5.0 is bundled (was 11.4.0).
- `golang.org/x/net` 0.62.0 in both modules.
- CI: govulncheck 1.9.0, osv-scanner 2.7.0 and gosec 2.30.0. The release job
  now really runs goreleaser-action 7.3.0 (v4.0.4 listed it, but its release
  workflow still pinned 7.2.3).
- CI: macOS jobs run on macOS 15 runners, since GitHub retires the macOS 14
  images on 2026-11-02. The Workbench still targets macOS 10.13 and later
  as before.
- macOS release: stapling and validating the notarization ticket are retried
  when Apple's ticket service drops the connection, instead of failing the
  release after notarization succeeded.

### Fixed

- `rfswift bindings add -d` refused a directory such as `/dev/bus/usb`. It
  is now mapped as asked: the engine maps every device under it when the
  container starts (`docker --device`), so a device plugged in later shows
  up after a restart; the CLI says so and recalls that a bind mount
  (without `-d`) follows hot-plug. Switching a path between `-d` and a bind
  mount replaces the old entry instead of keeping both.
- `rfswift bindings add/rm` checked the path only after asking for the sudo
  password. A missing device or a stray directory is now refused first, as
  in the Workbench, and the run under sudo no longer prints the banner a
  second time.
- Workbench: clicking outside the configuration window of a container or
  environment, or outside another dialog, closed it and lost what was
  typed. Dialogs now stay open until they are closed.
- Workbench terminals: the arrows of Powerline prompts (agnoster theme) were
  drawn as boxes on hosts without a Powerline font. The Powerline symbols
  font (MIT, from powerline 2.8.4) is now bundled and used only for those
  glyphs.
- Workbench: Browse buttons as tall as their fields, select menus (such as
  the Secrets type) styled like the other fields, and the same height for
  every top bar control, including the connection button ("This machine").
- Remote agent client: when a reply crossed the caller's deadline, a timed
  out command could come back as successful with a "context canceled"
  result, and a control call with the agent's "context canceled" instead of
  the timeout. Both now report the caller's own timeout or cancellation; a
  command that finished in time keeps its result.
- Tests: the binding checks no longer fail on macOS and Windows, where
  `/dev` belongs to the engine's VM.

### Security

- Workbench: echo 4.16.3 (a Wails dependency) fixes GHSA-246p-cpwv-v3jq and
  GHSA-99jh-6h7p-pp36.
- Workbench: Wails 2.17.1 fixes GHSA-r5j2-ghh9-2jqw, where child frames could
  reach the IPC bridge on Linux. The Workbench was not exposed (it loads no
  frames and its CSP forbids them), but takes the fix.
- Workbench: CyberChef 11.5.0 no longer bakes automatically a recipe that
  contains operations meant to run only on a manual Bake.

## [10-24-2026] - v4.0.4

### Added

- Nix engine: the catalog follows RF-Swift-nix v1.1.0-dev, so the wizard and
  the Workbench offer four new environments: `sdr_hacks` (repurposed chips as
  SDRs: ESP32, Semtech LR2021, MediaTek Wi-Fi), `cyberether_release`,
  `telecom_5g_oai` (5G SA with OpenAirInterface) and `telecom_ltesniffer`.
  The other environments get their updated tool lists.
- Workbench: OpenCode and Mistral Vibe join the AI assistants a mission can
  host, with their MCP configuration written for the mission like the others.
  OpenCode asks before edits, shell commands and web access unless YOLO is
  on (it allows them by default); Mistral Vibe keeps your own settings and
  auto-approves everything only with YOLO (`--auto-approve`).
- Images: `sdr_hacks` from RF-Swift-images v1.3.0 is listed with the other
  toolboxes; its version picker entries and new install functions (ESP32,
  LR2021 and MediaTek SDR tools, `wifit3`, `decsat`, ...) appear in the CLI,
  TUI and Workbench like any other image's.

### Changed

- Go 1.27.3 for both modules and in `scripts/common.sh` (checksum pinned).
- CI: goreleaser-action 7.3.0.

### Fixed

- Nix version picker: with no published GitHub release (RF-Swift-nix only
  pushes tags), "Latest" now follows the newest version tag. The Workbench
  used to fall back to Nightly and say that no release tag existed.
- Workbench tool advice: a general environment (`sdr_full`) is recommended
  for everyday SDR tasks again; specialised sets such as `sdr_hacks` come
  first when their hardware is mentioned.

### Security

- Go 1.27.3 fixes 12 standard library advisories reachable from RF Swift
  (net/http and HTTP/2, crypto/tls, crypto/x509, net/textproto,
  html/template), including GO-2026-6809 and GO-2026-6617.

## [09-27-2026] - v4.0.3

### Added

- Workbench: the Engine doctor shows whether a newer release exists and can
  install it. Downloads are only installed after their GitHub digest and
  Sigstore build provenance (RF Swift release workflow) are verified.
- CLI: when several engines are installed and none is set, the `rfswift run`
  wizard first asks which one to use and can keep it as the default.
  `rfswift engine set <auto|docker|podman|lima|nix>` sets it directly (`auto`
  brings the question back).
- CLI: a warning, with the fix, when `~/.config/rfswift` is owned by root after
  a `sudo rfswift` run.

### Changed

- Workbench: console output is batched, so busy consoles no longer slow the
  window down.
- `scripts/common.sh` installs Go 1.27.1 and verifies its checksum.
- Go dependencies updated; grpc stays on 1.83.2, the fixed release for
  GO-2026-6443.
- CI: osv-scanner 2.6.0 (the 2.3.8 call analysis crashed on Go 1.27 code).

### Fixed

- Workbench console: stray characters after zsh completion
  (`ggnuradio-companion`), and garbled characters such as the prompt's
  lightning glyph in busy output and in session recordings.
- Workbench: GUI tools and sound failing in existing containers after a
  reboot ("Authorization required, but no authorization protocol specified").
- Workbench: the Penthertz logo and links in notes did nothing on Linux.
- X11: GUI tools crashing or drawing badly on the host display ("BadAccess",
  MIT-SHM), mostly after a reboot. Qt tools stop using MIT-SHM in containers
  created from this release; GTK tools such as GRC need the updated images.
- TUI: the last option of multi-select lists (VPN) was hidden.
- CLI: the package setup ran on every launch when `~/.config/rfswift` was not
  writable; files created by `sudo rfswift` now belong to the user.

## [09-08-2026] - v4.0.2

Development toward the 4.0.0 "Nucleus" release. The Nix engine and its
environment flake (RF-Swift-nix) track a parallel v1.0.0-dev from its `main`
branch.

### Added

- Remote agent: every authenticated request is logged to stderr with the
  client certificate's fingerprint prefix, the source address and the method
  (`agent: client 3F2A... from 10.8.0.2:51234: control targets.create.start`),
  next to the TLS handshake errors the HTTP server already printed for
  rejected clients, so an exposed agent has an audit trail. The agent now
  reports its real version in `/v1/info` (it always said "development"), and
  the Workbench's "Agent version" check compares it with its own instead of
  always passing.
- Workbench: an **Image version** picker in the create dialog for Docker,
  Podman and Lima missions. Latest (the default) follows the newest published
  build as before; the list also offers every release published on Docker Hub
  for the host's architecture, with its date, and a pinned release is pulled
  and kept as its own local tag (`sdr_full_0.1.1` next to `sdr_full`), the
  way `rfswift image pull -V` does. The list comes from the agent host when a
  remote agent is connected (new `images.versions` control method, backed by
  the shared `dock.ImageVersions` helper); custom and imported images show no
  picker. The Config & network summary's "Image version" row now names the
  release the container runs: the tag's version for a pinned release, and for
  a rolling tag such as `rfid` the release whose published digest the local
  image carries (it used to read "unknown" for every rolling tag), with the
  newest published release next to the "update available" chip.
- Security review of the remote agent protocol as it will be exposed:
  [docs/remote-agent-security-audit-2026-09.md](docs/remote-agent-security-audit-2026-09.md)
  records the controls verified against a live agent (TLS 1.3 only, mTLS
  before HTTP, silent unknown routes, request and connection limits, pinning)
  and the findings fixed below, and rfswift.io gained hardening guides for the
  agent and for the MCP bridge.

- Workbench: the Nix build log and its "now" line show plain text. Terminal
  escape sequences (test runners' coloured dots), carriage-return redraws and
  control characters are stripped before a line reaches the panel or
  `build.log`, log lines are capped at 2000 characters and the preview at 240.
- Workbench: creating a Nix mission now shows the build as it happens. The
  create dialog follows Nix's own progress stream (`--log-format
  internal-json`, what Nix's terminal progress bar is drawn from) and shows
  how many derivations are built and how many remain, how many store paths
  are fetched from the binary cache with the download size, what is being
  compiled right now with its phase and elapsed time, the number of tasks
  left, and the build log tail. A failed build opens the log and the error
  carries Nix's own reason instead of "exit status 1"; the full log is kept
  at `~/.rfswift/nix/environments/<name>/build.log`. "Stop & clean" now
  interrupts the running `nix build` instead of letting it finish in the
  background. Environment updates and rebuilds report through the same
  channel. On Windows the Linux CLI inside WSL streams the same data
  (`rfswift run --progress-json`, hidden).
- `rfswift host isolate`: one command that makes the Nix engine's `--isolate`
  jail work on a host where bubblewrap cannot create its user namespace. It
  shows the cause (Ubuntu 24.04+ lets only the AppArmor-profiled
  `/usr/bin/bwrap` create one; a Debian kernel may have
  `kernel.unprivileged_userns_clone=0`) and applies the targeted fix in one
  sudo call after asking: the distribution's bubblewrap package when the bwrap
  in use is a Nix profile's or a nixpkgs build, then the
  `bwrap-userns-restrict` AppArmor profile (loaded from `/etc/apparmor.d`,
  else copied from `apparmor-profiles`), leaving the restriction in force for
  every other program. `--sysctl` is the explicit last resort that lifts it
  for everything. The jail's own error now names the command and lists the
  steps it will run instead of three sudo lines to type; `rfswift doctor`
  gained a "Nix jail (--isolate)" check; `rfswift host setup` runs it as its
  fifth step (`--isolate ask|yes|no`); the Workbench's Engine doctor shows the
  state with an "Enable sandbox" button behind a polkit prompt, and a terminal
  that fails to connect for this reason offers the same fix and reconnects.
- `get_rfswift.sh` checks the `--isolate` jail's host mechanism on every
  install, not only when Nix is being set up in the same run: bubblewrap on
  Linux (offered when missing, `RFSWIFT_ISOLATE=1|0` answers up front, then
  the sandbox is tested as the installing user), Apple's `sandbox-exec` on
  macOS (part of the OS; the installer confirms it runs a trivial Seatbelt
  profile, since a device-management policy can block it).
- Nix engine: the workspace is now visible wherever the environment is. The
  Workbench shows a "Workspace" row on every target's Configuration card (host
  path, plus the path the shell sees when a container or Linux jail mounts it
  at `/workspace`), the Captures tab says which directory its live inventory
  reads, Nix targets list their workspace as a mount from the first refresh,
  and the engine doctor names the default workspace root on Linux and macOS,
  not only on Windows. On Windows the Workbench translates a Nix
  environment's Linux workspace to the WSL 2 share, so the Captures tab can
  inventory it instead of finding nothing. Entering an environment prints
  `Workspace: <dir>` (with the in-jail `/workspace` path for `--isolate`),
  the shell banner names it through `RFSWIFT_WORKSPACE`, and the CLI summary
  shows the jail path next to the host directory. zsh - macOS's default shell,
  which until now opened silently - gets the same environment shell as bash
  through a generated rc in a private `ZDOTDIR` (the user's own `.zshrc` is
  sourced first): banner, `(rfswift:<name>)` prompt prefix, tools on PATH,
  `rfsudo` and the lazy build-on-first-call hook. An isolated environment's
  private HOME now carries a `workspace` link to the shared directory
  (`/workspace` in a Linux jail, the host path in the macOS sandbox), so
  `ls ~` in the jail shows where captures go instead of an empty home.
- Deleting a mission completely can now take its workspace directory with
  it. The Workbench's "Delete mission completely" dialog offers a checkbox
  naming the directory (ticked by default for the automatic
  `~/rfswift-workspace/<name>` location, unticked for a custom path), and
  `rfswift nix remove --workspace` does the same from the CLI. Without it the
  workspace is kept as before, since it holds the captures. Home directories,
  filesystem roots and symlinked workspaces are refused.

### Changed

- Both Go modules build with Go 1.27.1 (the `go` directive, which every
  workflow reads through `go-version-file`, moved from 1.27.0) and their
  dependencies were brought to the latest minor releases: the Moby SDK
  (`moby/moby/api` v1.56.0, `moby/moby/client` v0.6.0), `go-keyring` v0.2.8,
  `golang.org/x/crypto` v0.56.0 (clears the GO-2026-6354 and GO-2026-6355
  advisories `govulncheck` reported in unreached code), `age` v1.3.2,
  `cheggaaa/pb` v3.2.1, the Charm terminal libraries and the OpenTelemetry
  packages the SDK pulls in. `go test ./...`, `go vet` and the security suite
  pass on both modules.
- CI: the remaining GitHub Actions still referenced by major tag
  (`actions/checkout@v4`, `setup-go@v5`, `upload-artifact@v4`,
  `download-artifact@v4`, `setup-node@v4`, `setup-dotnet@v4`,
  `codeql-action@v3`) are pinned by commit to their current releases, like the
  release workflow already was. The old majors ran on Node.js 20, which GitHub
  is retiring; every job logged a deprecation warning.

### Fixed

- Workbench: the image check behind mission creation and the summary card
  returned its fields with Go casing (`Present`, `UpdateAvailable`), while the
  frontend read `present` and `updateAvailable`. As a result every container
  creation re-downloaded the image as "not local", the "Newer image available"
  prompt never showed, and the summary's freshness chip stayed hidden. The
  fields now carry the JSON names the frontend reads, with a test that keeps
  them so.

- Workbench on macOS: exporting a Nix environment or a container, importing
  one, and exporting or importing a Workbench project no longer crash the app
  the moment the file dialog opens. Wails builds one Cocoa `UTType` per filter
  pattern, gets none for a multi-part extension (`*.rfenv.age`, `*.tar.gz`,
  `*.rfswift-workbench.zip`) and aborts the process inserting it. The macOS
  dialogs now receive one plain extension per pattern (`.rfenv` and `.age`,
  `.gz`, `.tgz`, `.tar`, `.zip`); GTK and Windows keep the full patterns. A
  bare file name typed in the save dialog also folds the single extension
  Cocoa appends into the archive's (`radio.gz` becomes `radio.tar.gz`, not
  `radio.gz.tar.gz`).
- `rfswift nix import` and the Workbench import now work on hosts whose Nix
  daemon does not trust the user, which is every macOS install and Linux
  multi-user install by default: the daemon refused the archive's unsigned
  store paths with "lacks a signature by a trusted key". The store copy is
  retried as root (sudo on a terminal, the administrator password dialog on
  macOS, a polkit prompt on Linux from the Workbench); the profile pin, the
  workspace and the manifest stay the user's. Listing the user in
  `trusted-users` in `/etc/nix/nix.conf` avoids the prompt.
- Workbench: creating a container mission right after a jailed Nix
  environment no longer fails with "isolate is supported only for Nix
  targets". The create dialog sent its Nix-only switches (lazy tools, pure
  shell, isolate) with every request, and their state survived from one
  dialog to the next, so a Docker mission created after a Nix one with
  "Isolate (jail)" ticked was refused by the remote agent until the app was
  restarted. The dialog now resets those switches when it opens and sends
  them only for a Nix environment, and the backend drops them for container
  engines whatever the dialog sends.
- Remote agent credentials can now move between machines. `rfswift agent
  certs client --bundle DIR --name laptop` signs a new client certificate with
  the bundle's CA and writes one JSON file with everything that client needs
  (CA, certificate, private key encrypted under a passphrase you choose with
  scrypt and AES-256-GCM, agent address, server fingerprint to pin);
  `certs export` does the same for the agent's own side, and `certs import`
  installs either on the destination, re-encrypting the key under a random
  password in that machine's vault. The Workbench offers the same three
  actions in Connection & security (Issue client file, Export server file,
  Import client credentials, which fills the connection form). Before, the
  only client certificate lived in the bundle's own vault, so a second
  `certs init` on the Workbench machine produced a different CA and server
  certificate and every connection failed with "pin changed"; that error now
  says so. `bundle.json` records the agent name and host.
- Removing a Linux capability from a container never worked, and adding one
  twice duplicated it: the daemon reports "CAP_NET_ADMIN" for a "NET_ADMIN"
  request and RF Swift compared the two as strings. Capability names are
  now compared and shown in their short form. The snapshot image a
  re-creation runs from is no longer reported as "could not remove".
- The Configure dialog shows the container's current values for the selected
  setting (devices, bind mounts, capabilities, cgroup rules, GPU, ports)
  instead of always listing cgroup rules, opens on "Mapped device" with an
  empty field, clears the field when the setting changes (a cgroup rule no
  longer lingers under GPU) and refuses an empty value before applying.
- The mission Configuration card shows serial ports as "attached on demand"
  with the ports present on the host, since a hot-pluggable port is no
  longer a device mapping; the Configure dialog explains each setting and
  accepts a serial port that is not plugged in yet. A container's GPU
  request now survives a re-creation (the label is written back) and is
  always the plain request ("all", "0,1"); the vendor annotation older
  versions stored for display no longer flows back into the configuration.
- Configuring a Docker container from the Workbench (bind mounts, devices,
  capabilities, cgroup rules, ports, GPU) works again. Docker keeps a
  container's configuration in files under `/var/lib/docker` that only root
  can edit, so every change failed with "permission denied" in the GUI. The
  change is still applied the way it always was on the CLI, rewriting those
  files in place and restarting the Docker service (no copy of the
  container, no extra disk), and the missing root is now asked for: one
  polkit prompt in the Workbench, which runs itself headless as root to
  apply it (always a polkit dialog, even when the Workbench was started from
  a terminal), and one sudo prompt on the CLI's `config` commands. Docker
  inside the Lima VM edits through the VM's own sudo, without a prompt. The
  edited container comes back running with its new configuration, and the
  other containers the service restart stopped are started again. Committing
  and re-creating the container (no root, a snapshot image per change) stays
  the way on Podman and is available on request: `--recreate` on the CLI, a
  checkbox in the Configure dialog. `config` commands also accept a container
  ID, full or abbreviated. The "Device path as bind mount" setting no longer
  answers "device paths must use the Mapped device setting": a device node
  becomes a device mapping (a serial port on demand) and a `/dev` tree such
  as `/dev/bus/usb` is mounted with the cgroup rule that makes its nodes
  usable. A device node given as a bind mount, at creation or from the
  "Directory / file bind mount" and "Device path as bind mount" settings, is
  bind-mounted as asked (with the cgroup rule its major needs) rather than
  turned into a mapping; "Mapped device" maps it. The CLI's `config bindings
  add` and `rm` go through the same code as the Workbench, so a serial port
  added with `-d` is attached on demand and hot-pluggable there too. The
  hot-plug can be switched per container: `rfswift config serial-hotplug
  on|off -c <mission>` and the "Serial hot-plug" setting of the Configure
  dialog; off removes the serial cgroup rules and leaves the container's
  `/dev` alone. A bind-mounted serial port is listed under Bind mounts only. A change that cannot
  work is refused before the password prompt, not after it. A serial port
  attached on demand is recorded in the `org.rfswift.serial_ports` label and
  listed under Devices on the mission card as "serial, on demand, plugged
  in / not plugged in", since it is no longer a device mapping.
- The RFID mission template now maps `/dev/tty0`, which the Proxmark3 client
  script requires ("Script cannot access /dev/ttyXXX files, insufficient
  privileges" is its complaint when the console is missing), and lists
  `/dev/ttyACM0`: mapped when the reader is plugged in at creation, attached
  on demand otherwise. A mission created from the template in the Workbench
  had neither, so `pm3` never started in it. Built-in templates are stored as
  files on first run and were never refreshed afterwards, so a template fix
  did not reach an installed machine: an unedited copy of a built-in
  template is now brought up to date automatically (a fingerprint records
  what RF Swift wrote), an edited one is kept and reported as before.
- A device node listed among a mission's bind mounts (`/dev/ttyACM0` under
  "volumes") no longer turns into a root-owned empty directory when the
  device is unplugged at start. At creation and re-creation the node becomes
  a device mapping, a start whose bind would create such a directory is
  refused with the fix, and a missing optional device is dropped with an
  explanation. Serial ports (`/dev/ttyACM*`, `/dev/ttyUSB*`, `/dev/ttyAMA*`)
  are now hot-pluggable on Docker and rootful Podman. A port that is plugged
  in when the mission is created or configured is mapped like any device and
  shows under Devices; every serial port also gets device cgroup rules for
  the serial majors, and RF Swift creates the port's node inside the
  container's `/dev` when it starts and whenever a terminal or command is
  opened in it, removing nodes whose device is gone. A port that is absent
  at the time is recorded and attached on demand instead of failing the
  start: plug the device in, open a terminal, and the port is there. Rootless Podman, which allows neither cgroup rules nor `mknod`,
  keeps the mapping and requires the port to be present at creation; the
  pre-creation check says so. `rfswift host devclean` and the Workbench engine doctor remove the
  directories earlier versions left behind. The Nix engine's "device access"
  warning now says what is wrong: a stray directory (and the cleanup), a
  root-owned node without a udev rule (`rfswift host udev`), a group you are
  not in (`usermod`), or a group this session has not picked up yet
  (`newgrp`), instead of suggesting `newgrp root`.
- Creating a mission through a remote agent now shows progress in the create
  dialog as a local creation does: the live Nix build status and log, and
  the layer-by-layer download bar of a Docker or Podman image pull. The
  agent runs both as jobs (`targets.create.start/poll/cancel`,
  `images.pull.start/poll/cancel`) and the Workbench polls them; "Stop &
  clean" interrupts the build or the pull on the agent host. Older agents
  still answer the synchronous calls.
- "Reclaim space" on a container engine and the Nix "Collect garbage" action
  work through a connected agent (`engines.prune` and `nix.gc` agent methods,
  sharing the local implementation now in the `dock` and `nix` packages).
- Remote agents now list every RF Swift container on every engine of their
  host (Docker, Podman, Lima), not only the auto-detected one, and the
  previous cap of 15 containers is gone. A new `engines.status` agent method
  reports each engine's state, the number of containers the agent can list
  and the reason it cannot use one (a Docker socket its user cannot open, for
  instance); the Workbench engine doctor shows that report while a remote
  connection is active instead of describing the Workbench's own machine.
- The Connection & security dialog no longer closes when you click beside it,
  so a click outside cannot discard a half-filled agent form; Close and Escape
  still do, and Escape is ignored while the agent setup form is open.
- The free-form "RF Swift command" box in the connection panel is gone. Every
  remote workflow (missions, terminals, tools, the engine doctor) goes through
  typed agent calls, and the box showed raw CLI output with banner and colour
  codes. The agent now runs the CLI with `-q` for the mission exec calls the
  Workbench still makes, so their output carries no banner or release check.
- The Workbench connection audit no longer warns "No rate limiting" for an
  agent authenticated with a CA-verified client certificate: there is no
  password to guess or account to lock out, so the check reports not
  applicable. The same rule applies in the Go-side audit.
- `rfswift agent` no longer prints "listening on ..." before it has decrypted
  its key and bound the socket, so a start-up failure is not preceded by a line
  saying it worked. `--key-ref` and `--client-ca` are no longer needed by hand:
  `--bundle DIR` (the directory `certs init` wrote) supplies the certificate,
  the key, its vault reference and the client CA, and `--key` alone reads the
  reference and CA from the `bundle.json` next to it. Missing items are listed
  by flag name, a wrong `--client-ca` says it must be `ca.pem`, and a vault
  miss names the reference and key file it tried. `certs init` ends with the
  command that starts the agent.
- Remote creation now shares its request schema with the agent, forwards Nix
  isolation and container audio/cancellation settings, and uses
  `targets.create.v2`. Upgrade the remote agent alongside Workbench: older
  agents are rejected instead of silently ignoring requested protections.
- Workbench mission creation retains its original project and engine, including
  when the user switches projects between preparation and creation. Selection
  access is synchronized across backend calls.
- Nix rollback generations are registered as GC roots before the active profile
  changes. New generations survive garbage collection while their links exist.
- Container upgrades preserve the original archive bytes, including executable
  permissions, ownership and links. Preservation failures stop the upgrade;
  recovery archives are retained on failure, and restoration precedes startup.
- Remote execution respects caller deadlines instead of an eight-second probe
  timeout. Response limits account for JSON/base64 expansion and reject oversized
  responses explicitly. Terminal polls preserve split UTF-8 characters and warn
  when output is truncated; exited terminals release their PTY resources.
- Remote connections consistently default to port 8443. Artifact paths resolve
  symlinked workspace roots on macOS and map Nix workspaces through WSL on Windows.
- macOS Workbench terminals map Option+Left/Right to word navigation and enable
  Option-as-Meta by default, with a terminal context-menu toggle for international
  keyboards. Generated Nix zsh configurations accept modified-arrow sequences.
- Refreshed the embedded Nix catalog to match the companion checkout.
- Added consistent inner spacing to Workbench's agent setup card, including the
  private-key notice, connection heading and saved-agent controls.
- Tagged publication runs the regression checks and dependency/security
  workflows for the tagged revision as informational jobs: they gate CI on
  every push to main and v*-dev, and no longer block the release. Both Go
  modules receive dependency audits; build jobs default to read-only
  repository permissions.
- Added native remote/PTY regression jobs for Linux, macOS and Windows, plus
  behavior tests for terminal keyboard mappings and the confirmed backend bugs.

- Nix engine, Linux `--isolate` on Ubuntu 24.04+: the jail failed with
  `bwrap: setting up uid map: Permission denied` even though bubblewrap
  itself worked from a shell. Ubuntu restricts unprivileged user namespaces
  with AppArmor and lets only a *profiled* bwrap create one; the profile is
  attached to `/usr/bin/bwrap`, so the bubblewrap RF Swift built from nixpkgs
  (or found first on PATH from a Nix profile) was unconfined and blocked. RF
  Swift now prefers the distribution's `/usr/bin/bwrap` over any other bwrap
  on PATH, and the error explains the actual cause and points at
  `rfswift host isolate` (see Added) instead of a list of sudo commands. The
  message no longer claims Debian restricts user namespaces (stock Debian
  kernels do not; a `kernel.unprivileged_userns_clone=0` host gets its own
  hint). `get_rfswift.sh` tests the sandbox even when bubblewrap is already
  installed (it used to only announce it "works out of the box"), offers the
  distribution package and the AppArmor profile before the sysctl, and only
  persists the sysctl keys the running kernel has (a key it lacks made every
  boot log an error).
- `get_rfswift.sh`, build-provenance step: answering "yes" to the attestation
  check ended the whole install whenever `gh attestation verify` could not
  run - a gh that is not logged in (the attestations API needs a token) or
  too old for the command (Ubuntu 24.04 packages gh 2.45; `attestation`
  arrived in 2.49) - and the hint sent people through `gh auth login`, whose
  wizard generates and uploads an SSH key by default. The check is now only
  offered when a recent, logged-in gh is present; otherwise one line says how
  to verify later and the install goes on, since every file's SHA-256 was
  already verified against the release manifest. A check that ran and failed
  is still fatal by default (no terminal: always), with a question on a
  terminal since the checksum matched. gh's verbose policy output is replaced
  by one line per file naming the build workflow, `RFSWIFT_ATTEST=1|0`
  answers up front, and the redundant "Continue with installation?" prompt
  after the checksums is gone.
- Workbench: a multi-line error from the engine (such as the bubblewrap
  guidance above) rendered as a staircase in the terminal panel, each line
  starting where the previous one ended, because the terminal does not
  convert bare line feeds. Errors written to a terminal now carry `\r\n`.
- Nix engine, macOS `--isolate`: lazy tools failed to build inside the
  sandbox with `cannot open SQLite database .../jail-home/.cache/nix/
  fetcher-cache-v4.sqlite`. nix's SQLite resolves the database path one
  component at a time, and the Seatbelt profile denied even metadata reads on
  `/Users` and the user's home on the way to the allowed jail HOME (`mkdir -p`
  and `realpath` failed the same way). The profile now allows metadata-only
  reads on the ancestors of each permitted directory, as literals, so the rest
  of the home stays unreadable and unlistable.
- Nix engine, `--isolate` with lazy environments (Linux and macOS): the first
  call of a tool failed with `creating symlink ".../prerequisites.tmp-..."`:
  `Operation not permitted`. The jail exposes the environment's state
  read-only, but a shim pins what it builds there (`nix build --out-link`).
  The `tools/` directory is now writable in both jails - the manifest and the
  shell rc files stay read-only, since a jailed tool must not choose what the
  next session mounts - and shims (and the shell's build-on-first-call hook)
  re-pin the prerequisites layer only when its gcroot is missing, instead of
  rewriting the link on every first call. Existing shims are regenerated on
  the next entry.

- `get_rfswift.sh`: `RFSWIFT_ENGINE=docker|podman|both|skip`, `RFSWIFT_NIX=1|0`
  and `RFSWIFT_INSTALL_DIR=<dir>` answer the container-engine, Nix and
  install-directory questions up front, next to `RFSWIFT_CHANNEL`,
  `RFSWIFT_INSTALL`, `RFSWIFT_PKG_FORMAT`, `RFSWIFT_WORKBENCH_FORMAT` and
  `RFSWIFT_UDEV`, so a `curl | sh` from automation (or a test harness) is
  deterministic. Debian's default install leaves the first user out of the
  sudo group, so the installer now works from a root shell (`su -`): with the
  sudo package missing the privileged steps run directly, and the docker group
  and shell alias go to the desktop user behind `su` (`logname`), not to root.
  An account that can get root neither directly nor through sudo is told so
  once, up front, with the `su -` and `usermod -aG sudo` ways out, instead of
  failing step by step later; it can still do the user-local tarball install.
  On Debian and Ubuntu the notice is also an offer: RF Swift can run the
  Debian wiki's fix (https://wiki.debian.org/sudo) for you - install the
  `sudo` and `adduser` packages if missing and add you to the `sudo` group -
  driven by the root password you already have (`su -`). Group membership only
  takes effect at the next login, so the installer then stops with a one-line
  re-run instruction rather than limping through steps that cannot get root.
- Windows: `rfswift nix wsl display-reset` restarts WSLg's display client
  (`msrdc.exe`), the fix for a GUI tool that shows only a taskbar icon and no
  window: the tool runs fine inside the distribution, but the client stopped
  painting after an RDP graphics error and recovers by itself only minutes
  later. WSL relaunches the client and re-creates the open windows within
  seconds, no `wsl --shutdown`. `rfswift nix wsl status`, `rfswift doctor` and
  the Workbench's engine doctor (with a "Reset WSLg display" button) read the
  client's state from the Windows event log; `run`, `exec` and `shell`, the
  Workbench launches and the Workbench terminal restart a stuck client by
  themselves before starting (`RFSWIFT_WSLG_AUTORESET=0` opts out).
- Host setup, opt-in and asked for (`rfswift host setup`, plus `host udev` and
  `host docker-access` for a single step). The Linux packages ship RF Swift's
  udev rules for SDR/RF/hardware-security devices as a reference copy in
  `/usr/share/rfswift/udev/70-rfswift.rules` (embedded in the binary too) and
  only print a pointer at post-install; the wizard installs them into
  `/etc/udev/rules.d` (group `plugdev` + the logged-in user's seat ACL, never
  world-writable nodes, udev reloaded and re-triggered on the spot), offers to
  install Docker and/or Podman from the distribution's repositories or to stay
  with the Nix engine, and adds the user to the `docker` group together with a
  socket ACL so Docker works without logging out. `get_rfswift.sh` asks the
  same udev question (`RFSWIFT_UDEV=1|0` answers up front) and grants the
  Docker session access after installing Docker; `rfswift doctor` reports the
  rules and the effective Docker access; the Workbench's Engine doctor has
  "Install rules" and "Grant access" blocks behind a polkit prompt.
- Rootless Podman keeps the user's supplementary groups (`dialout`,
  `plugdev`) inside containers when the OCI runtime is crun (`keep-groups`),
  so a device the user may open on the host is usable in the container too.
- Windows installer: a "No container engine, Nix only" choice on the options
  page, which skips Docker/Podman and runs the Nix-in-WSL-2 setup; the CLI
  points at the Nix engine when no container engine is present but Nix is.
- Workbench: host audio for Docker/Podman/Lima targets on Linux and macOS.
  The create form's "Enable host audio server" option (on by default, like
  the CLI) loads the PulseAudio/PipeWire TCP module the container's
  `PULSE_SERVER` points at; a target's right-click menu now has "Enable host
  audio server" / "Disable host audio server", remembered per target for its
  next starts; the engine doctor shows the audio server, whether the module is
  loaded on the configured port and whether the port answers, with
  Enable/Disable buttons. Windows needs none of it (WSLg socket).
- Nix engine: on-demand (`--lazy`) environments are pinned. At creation the
  flake reference is resolved to its revision and recorded (`rfswift nix info`
  shows the pin and the reference it came from), so a push to RF-Swift-nix no
  longer makes the next `sdrpp` call silently recompile the tool; `rfswift env
  update --check <name>` reports whether the reference moved on and `rfswift
  env update <name>` moves the pin and rebuilds the tools already built. Each
  tool a shim builds is now realised into `<env>/tools/<attribute>`, a Nix
  gcroot, so `rfswift nix gc` keeps it (before, on-demand tools were `nix run`
  results that the next GC deleted and the next call rebuilt), and later calls
  exec the pinned program directly instead of going through `nix run` (0.03 s
  against 0.9 s warm; `rfswift nix tools <name>` shows the store path of each
  built tool). Environments created by earlier builds get the new shims, and
  the pin, on their next entry. `rfswift nix run <env|image> <command>` takes a
  command name: for an image it maps to the package that provides it
  (`sdr_light sdrpp` is `sdrpp-hydrasdr`, not nixpkgs' `sdrpp`, which it used to
  compile from source), for an environment it runs through the environment's
  shim or profile with its pin and OpenGL runtime.
- Nix engine on Windows, through WSL 2. Nix has no Windows port, so the engine
  now lives inside a WSL 2 distribution that RF Swift provisions and drives:
  every Nix command typed in a Windows console (`rfswift run --engine nix`,
  `rfswift nix install`, `rfswift env update`, ...) is served by the Linux
  `rfswift` inside the distribution with the same wizards, builds and shells,
  and the `nix` Go package serves the Workbench the same way (state read over
  `\\wsl.localhost\`, builds and installs delegated, the mission terminal on
  `wsl.exe` under ConPTY), so Nix missions now exist in the Windows Workbench
  too. Radios forwarded with `rfswift usb attach` (offered before `run`,
  `exec` and `shell`, and from the Workbench's **USB passthrough...** action,
  now available on Nix missions on Windows), WSLg's display and sound, and its
  GPU libraries reach the environments; udev rules install without a password
  prompt (WSL grants root), from the CLI or the Workbench's **Install device
  rules**. New
  commands: `rfswift nix wsl status|setup|use|shell` (setup enables systemd,
  installs Nix with flakes and the Linux `rfswift` at the Windows version, and
  is offered automatically when a Nix command finds the distribution
  unprovisioned); `rfswift doctor` reports the backend; the Workbench's engine
  doctor shows it with a **Set up Nix in WSL 2** button. The installer's
  "Set up Nix in WSL 2" step now really enables systemd (its previous `cp`
  call had no destination), installs the Linux CLI of the same release and
  needs no interactive installer script. Distribution choice:
  `RFSWIFT_WSL_DISTRO`, `[nix] wsl_distro` in `config.ini`, else the default
  WSL 2 distribution.
- Nix engine: `rfswift nix tools <name>` lists an environment's on-demand shims
  and installed extras (`--installed`, `--json`), `rfswift nix search <term>`
  finds tools in the curated set or, with `--nixpkgs`, in the flake's whole
  pinned nixpkgs, `rfswift nix update --tool <tool> <name>` refreshes a single
  tool, `rfswift run --engine nix --create-only` realises an environment
  without entering it, `rfswift nix run --flake <ref> <tool>` runs a tool with
  an explicit flake, and `list`, `info`, `generations`, `gl` and `udev --list`
  gained `--json`. `rfswift --version` prints the version without touching the
  network.
- Nix engine: under WSL 2 the OpenGL runtime appends WSLg's GPU libraries
  (`/usr/lib/wsl/lib`) behind the nixpkgs ones, so Mesa's `d3d12` driver can
  reach the host GPU through WSLg's virtual GPU instead of falling back to
  llvmpipe; `rfswift nix gl` reports the WSL case. The `--isolate` jail binds
  WSLg's `/mnt/wslg` (display and sound sockets) and `/dev/dxg` back in, and
  now also the target of a `/etc/resolv.conf` symlink (systemd-resolved,
  resolvconf, NetworkManager), so name resolution works inside the jail on
  those hosts too - verified inside WSL 2 with an on-demand tool building
  from the jail.
- The ASCII banner is printed on interactive terminals only: not when stdout
  is a pipe (scripts, `--json` consumers) and not when `RFSWIFT_NO_BANNER` is
  set, which the Windows front end sets for the Linux rfswift it drives. A
  missing `config.ini` is created with the shipped defaults, without a
  prompt, when there is no terminal to answer one.
- Nix engine: `rfswift run --engine nix --isolate` enters the environment shell
  inside a bubblewrap jail (Linux). It hides the real `$HOME` and the rest of
  the host filesystem behind a private per-environment home, gives the shell its
  own PID/IPC/UTS namespaces and a private `/tmp`, while deliberately keeping
  what RF tooling needs: the `/nix` store, USB and serial devices
  (`/dev/bus/usb`, `/dev/tty{USB,ACM,S}*`), sysfs/udev for enumeration, the
  X11/Wayland display and the network. Verified against a real HydraSDR RFOne:
  the device stays visible to `lsusb` and opens `O_RDWR` (libusb) inside the
  jail, while `$HOME`/SSH keys and host processes are hidden. bubblewrap is
  taken from the host `PATH` or built from nixpkgs on demand. macOS is not
  supported (bubblewrap is Linux-only); `--isolate` there errors with guidance
  to use the container engine rather than running unisolated. The choice is
  offered everywhere the engine is: the `--isolate` flag, the interactive nix
  wizard, and an "Isolate (jail)" toggle in the Workbench create form. It is
  persisted on the environment, so `exec` and the Workbench terminal re-enter
  the same jail. The installer (`get_rfswift.sh`) now offers to install
  bubblewrap alongside the Nix engine. Inside the jail the home is genuinely
  empty (nothing is bound under it), the working directory is mounted at
  `/workspace` and RF Swift's state dir at `/rfswift`, with PATH, the shell
  rc file and the cwd remapped to match - so the shell shows only the
  workspace and the tools, not the host's files.
- Nix engine: `rfswift nix gl [name] --check` creates an OpenGL context with
  the runtime an environment gets (no window) and prints the driver that
  answered or the EGL error a GUI tool would hit; `rfswift nix gl` now also
  lists the host's GPUs (vendor and bound kernel driver) with the driver stack
  the runtime will use for each: Mesa for Intel, AMD, VMware/virtio and other
  open drivers, the matching proprietary libraries for NVIDIA, nothing needed
  on macOS.
- Nix engine: environment shells (CLI and Workbench) export
  `SOAPY_SDR_PLUGIN_PATH` with the profile's merged SoapySDR module
  directories and the extras profiles, so Soapy modules installed later with
  `rfswift nix install` are found by SDR++, gqrx, SigDigger, SatDump and
  rtl_433 as well.
- Nix engine: `rfswift nix udev <name>` installs the udev rules shipped by the
  environment's packages (HackRF, RTL-SDR, bladeRF, Airspy, LimeSDR, USRP,
  Proxmark, ...) into `/etc/udev/rules.d`, creates the groups they rely on and
  adds the user to them, all in one `sudo`; `--list` shows the state per rule
  and `--remove` takes them out again. `run --engine nix` lists the rules that
  are missing on the host and offers the installation before entering the
  shell, so devices no longer silently need root on native environments. The
  device prerequisite layer is now pinned under the environment directory so
  its rules are found for on-demand environments too.

- Workbench: the Configuration and Network cards now show the full container
  summary the CLI prints after run/exec (image version and freshness, size on
  disk, shell, X display, privileged mode, bind mounts, devices, extra hosts,
  seccomp profile, ulimits, GPUs, network mode, NAT subnet, exposed ports and
  port bindings) via the new `dock.ContainerSummaryFor`.
- Workbench: container creation reports what the engine could not honour (for
  example under rootless Podman) in a dialog after the mission is created,
  through `CreateOptions.Warn` and `Mission.Warnings`.
- Device mapping check before creation (`dock.CheckDeviceMappings`): the
  Workbench form warns under the device fields and asks before creating when
  the selected engine cannot map a device on this host, with a one-click
  "Remove unsupported devices"; `rfswift run` lists the same devices with the
  reason and asks once before dropping them. Covers rootless Podman (root-only
  nodes such as `/dev/console`, nodes the user cannot open such as
  `/dev/ttyACM0` without the dialout group), Docker/OrbStack/Podman machine on
  macOS (no USB, serial, audio or GPU passthrough into the VM; points to the
  Lima engine) and Lima (device absent from the VM).
- macOS signed disk image: `.github/workflows/macos-dmg.yml` builds a
  universal `rfswift` CLI and the universal Workbench `.app` on every `v*`
  tag, packs them into `rfswift_Darwin_universal.dmg` and, when the Apple
  secrets are configured, Developer ID signs, notarizes and staples the app
  and the image (hardened runtime, inside-out bundle signing, Sigstore
  provenance). Forks and dry runs get an unsigned image. The Workbench
  bundle now carries the `com.penthertz.rfswift-workbench` identifier via
  `go/rfswift-workbench/build/darwin/Info.plist`. Setup and troubleshooting
  in [docs/macos-signing.md](docs/macos-signing.md).
- Windows USB passthrough rebuilt on usbipd-win with the least privilege the
  tool allows. Containers on Windows run in the WSL 2 VM, so a host device is
  forwarded there; only *sharing* it the first time needs administrator
  rights, which RF Swift now requests through a single UAC prompt for
  `usbipd.exe` itself (never a shell), while attach and detach stay
  unprivileged.
  - CLI/TUI: `rfswift usb list|status|attach|detach|bind|unbind|vm-devices`
    (also under `winusb`) read the machine-readable `usbipd state` output.
    `attach`, `detach`, `bind` and `unbind` open an interactive device picker
    when no `--busid` is given, ask before raising the UAC prompt (`--yes`
    skips the question for scripts), warn before forwarding keyboard/mouse-like
    devices, and print friendly names for common RF hardware (RTL-SDR, HackRF,
    bladeRF, Proxmark, LimeSDR, USRP, ...).
  - `rfswift run` on Windows offers the same picker when it detects shared or
    known RF hardware, so a device can be forwarded before the container
    starts; plain keyboards and webcams never trigger the question.
  - `rfswift doctor` reports the usbipd-win version, connected/shared/attached
    counts and the default WSL 2 distribution.
- The Workbench **USB passthrough...** dialog now also works on Windows for
  Docker and Podman missions: it lists host devices with their usbipd state,
  shares and attaches in one click (administrator approval requested once per
  device), detaches, unshares, shows what WSL 2 currently sees, and can apply
  the USB hotplug defaults to a container being created.
- Pseudo-terminals on Windows through ConPTY (`ptyx` package, backed by
  creack/pty on Unix and UserExistsError/conpty on Windows). The remote agent
  can now serve interactive shells from a Windows lab machine (`terminal.start`
  previously failed with "unsupported"), and the Workbench's coding-agent
  terminal uses the same abstraction, so it runs on a Windows Workbench too.
  The agent's certificate generation, mTLS serving, control methods and
  command relay were verified on Windows with Credential Manager as the vault.
- Sound on Windows through WSLg. Containers on Docker Desktop and Podman
  machine now get `PULSE_SERVER=unix:/mnt/wslg/PulseServer` with WSLg's
  `/mnt/wslg` tree mounted (also for `--no-x11` containers), which is the
  PulseAudio server WSLg already runs for the WSL 2 VM - verified with `pactl`
  inside an RF Swift container. No PulseAudio for Windows and no
  `rfswift host audio enable` step: that command now just checks WSLg, and
  `rfswift doctor` reports the WSLg X11 and audio sockets by asking WSL instead
  of looking for Linux paths on the Windows filesystem. Workbench-created
  containers on Windows now receive the same WSLg display and audio mounts as
  CLI containers, and on Linux/macOS they get the CLI's `PULSE_SERVER` target.
- A USB reachability check when a container is created, shared by the CLI and
  the Workbench (`common.CheckUSBAccess`). Verified on Docker Desktop/WSL 2: a
  forwarded device is reachable only when `/dev/bus/usb` is mapped **and** USB
  device major 189 is allowed (`c 189:* rwm`); a bare bind mount lists the
  nodes but `open()` fails with "Permission denied", and privileged mode is not
  required. The mission form shows a live status line under **USB
  passthrough...** and asks before creating a container that cannot reach
  USB devices (one click applies the hotplug defaults); `rfswift run` prints
  the same warning before creation, and both say explicitly that
  `--privileged` is not needed.
- Native Linux, portable AppImage, Windows amd64/arm64, and universal macOS
  Workbench release artifacts with SHA-256 manifests and GitHub build-provenance
  attestations. Tags such as `v4.0.0-dev` are explicitly published as
  prereleases.
- `get_rfswift.sh` now offers stable/development channels and CLI, Workbench,
  or combined installation. Linux users can choose the smaller native build or
  a portable AppImage; automation can set `RFSWIFT_CHANNEL`,
  `RFSWIFT_INSTALL`, and `RFSWIFT_WORKBENCH_FORMAT`.

- A push/PR security gate for Workbench that runs backend and integration
  tests, `go vet`, frontend sink guards, and short Go fuzz campaigns against
  project archives, persisted identifiers, encrypted keys, and certificates.
  The same suite runs locally with `make security-test` or
  `scripts/security-test.sh` from `go/rfswift-workbench`.
- MCP evidence responses now carry an explicit `untrusted_evidence` trust
  label and instruct agents to treat notes, artifacts, recordings, filenames,
  metadata, embedded role text, and tool requests as evidence - not instructions.

### Security

- Remote agent credential files (`rfswift agent certs client` / `export`)
  now carry an integrity tag: an HMAC-SHA256 under a key derived from the
  transfer passphrase (scrypt, same cost as the key's own encryption) over
  the CA, the certificate, the endpoint, the fingerprints and the metadata.
  Before, only the private key was bound to the passphrase: anyone who could
  edit the file in transit could replace the CA and re-sign the file's own
  public key with it, pointing a Workbench at a rogue agent or making an
  agent accept the attacker's clients, and the import accepted it with the
  genuine passphrase (confirmed by test). Import now refuses a modified file
  ("wrong passphrase, or the credential file was modified after it was
  issued"); a file from an older release, which has no tag, still imports
  and the CLI and the Workbench tell you to compare the endpoint and the
  server fingerprint with the values printed where it was issued.
- `rfswift agent certs init` makes the bundle directory owner-only even when
  it already existed (`MkdirAll` left a pre-existing directory's mode alone).

- Installer downloads now fail closed on missing/mismatched checksums and
  reject absolute, parent-traversing, or link-bearing archive members before
  extraction. Installer guards are exercised in CI.

- Reject mission path traversal at both GUI and persistence boundaries, and
  prevent MCP write tools from creating or modifying nonexistent missions.
- Prevent the terminal player and note-image IPC methods from reading arbitrary
  local files or following managed-asset symlinks outside the Workbench store.
- Escape imported/remote mission metadata and custom capture icons before DOM
  insertion, and reject active or unsupported URI schemes in rendered Markdown
  links and images.
- Enforce archive expanded-size limits against bytes actually written, not only
  ZIP header declarations.
- Correct remote-agent endpoint parsing for IPv6 and validate certificate
  lifetime plus the CA chain when a fingerprint and CA are both configured.
- Stop advertising an agent rate limiter that the protocol does not implement,
  and bound the authenticated `/v1/info` response consumed by clients.

- Workbench panels can now be arranged by drag and drop into multiple rows as
  well as columns. Top/bottom drop bands create rows, left/right bands create
  columns, row heights and column widths are resizable, layouts persist per
  mission, and existing column-only layouts migrate automatically.
- The Notebook action and formatting bars now remain stacked and sticky at the
  top of their panel while long notes scroll, keeping view, media, export,
  heading, list, code, link, clear-style, and AI actions accessible.
- Saved remote-agent profiles are now listed directly in the Workbench
  connection panel with one-click **Connect**, **Edit**, and confirmed
  **Forget** actions.
  Forgetting a profile leaves certificate and encrypted private-key files
  untouched and does not silently terminate an active authenticated session.
- A local artifact decoder for live `/workspace` files, including binary-safe
  previews, hexadecimal/ASCII, text, strings and Base64 views, decimal or hex
  byte-range selection, maximization, and a pinned offline CyberChef v11.4.0
  workspace for stacking complete decoding recipes against the selected bytes.
  Its native decoder stack supports per-step offsets and lengths, reordering,
  extraction, bidirectional Hex/Base64URL/Base32/Base58/ASCII85 and numeric-byte
  codecs, URL/quoted-printable/HTML/JSON/UTF-16 codecs, XOR, byte arithmetic,
  endian swaps, reversal, ROT13, and gzip/zlib/raw-deflate compression.
  Selected byte ranges now open in the complete private CyberChef workspace in
  the system browser; the constrained embedded WebView has been removed.
- A structured MIFARE Classic dump view modelled on the NXP EV1 memory and
  access-condition tables: 1K/2K/4K sector layouts, manufacturer and value-block
  heuristics, sector keys, C1/C2/C3 permission descriptions, complement-bit
  validation, user bytes, and warnings for known default/common keys.
- A MIFARE Ultralight/EV1 and NTAG-compatible dump view with four-byte pages,
  7-byte UID and BCC validation, OTP and static/dynamic lock interpretation,
  user-memory boundaries, NDEF TLV/URI/Text summaries, EV1 authentication and
  configuration fields, PWD/PACK visibility warnings, and cautious size-based
  identification for MF0ICU1, MF0UL11, MF0UL21, Ultralight C and NTAG21x dumps.
- Workbench tool installation now uses theme-aware progress, success, warning,
  and failure cards, with green/red result notifications that remain legible in
  both light and dark themes.
- Per-client AI **YOLO mode** settings for Codex, Claude Code, Kimi Code and
  GLM CLI. The mode is off by default, visibly warned, and maps to each CLI's
  native approval-bypass flag without expanding RF Swift MCP permissions.
- The Workbench footer now identifies the build as **Community Edition** next
  to the version sourced from the shared RF Swift core.
- Transactional Nix environment lifecycle commands: `env update` (with
  `--check`, `--input`, and `--yes`), `env rebuild`, `env generations`, and
  `env rollback`. Successful builds retain the prior closure as a GC-rooted
  generation; failed local updates restore `flake.lock` and never replace the
  active profile. The legacy `nix` command path exposes the same operations.
- Running `rfswift env update` without a name now opens a guided, searchable
  wizard for environment, operation and flake-input selection, followed by a
  rollback-aware recap and confirmation.
- Canonical `rfswift env shell [name]` (`env enter`) command. Entering a Nix
  environment now prints a container-style summary with its exact workspace,
  flake, build mode, tool count, and native-user execution model, and warns when
  visible serial devices cannot be opened by the current login session.
- The interactive Nix creation wizard now opens its environment catalog with a
  visible, focused search field so large RF Swift catalogs can be filtered by
  typing immediately.
- Native Nix serial-device warnings now identify the affected device and group
  concisely and show both `newgrp` and full login-session refresh options.
- Workbench mission Secrets panel with manual credential entry, masked
  metadata/provenance, explicit reveal/copy/delete actions, and values held only
  by the native OS credential vault. Mission-scoped MCP agents can collect exact
  credentials from notes, approved captures/artifacts, and completed terminal
  recordings through the write-gated `save_secret` tool; secret values remain
  excluded from project exports, findings, reports, and evidence indexes.
- Completed GUI terminal recordings can be explicitly registered as AI-readable
  mission evidence and reviewed by the connected agent without manually pasting
  or confirming a prompt in the agent terminal.
- AI evidence reads now decode approved asciinema `.cast` recordings into a
  bounded, ANSI-free input/output transcript instead of exposing raw event JSON.
- Embedded terminal players now expose an explicit **Use as AI evidence** action
  that registers the recording and approves its decoded transcript without
  requiring the operator to return to the terminal recording library.
- Managed `.cast` recordings embedded in an AI-readable mission note are now
  registered automatically. Evidence-index reads also migrate older recording
  directives, so existing notes no longer resolve to metadata-only pointers.
- AI finding review can now persist candidates directly proven by approved
  evidence and collect exact observed credentials into the OS vault. Unproven
  leads remain unsaved, and secret values stay out of chat and reports.
- Findings now provide a dedicated **Collect credentials** action that grounds
  extraction in saved findings and approved evidence, then stores exact values
  in the native credential vault through the mission-scoped MCP bridge.
- The Note panel now includes a mission recording drawer for selecting and
  attaching recordings, renaming them, approving AI evidence, and opening an
  inline asciinema player without requiring the Console panel.
- Opening a capture or playing a recording no longer changes focus to the
  Console panel; command diagnostics remain available there if needed.
- Registered recording capture cards now open the built-in asciinema player in
  place and provide an **Add to note** action from the same card.
- Recording playback now opens in a focused modal with Play/Restart, Add to
  note, and AI-evidence approval actions instead of expanding a capture card.

- Remote-agent security core in the lean `rfswift` binary:
  - TLS 1.3-only transport, SHA-256 server-certificate pinning, and mandatory
    mutual TLS. A CA-verified client certificate is the authentication boundary.
  - `rfswift agent certs init` generates a private CA and server/client
    certificates. Every private key is a password-encrypted PKCS#8 file; random
    key passwords are referenced from the native OS vault and are not written
    into connection profiles.
  - Client private keys remain password-encrypted at rest. Their random
    decryption passwords stay in the native OS vault and are never sent to the
    agent; no separate network password or FIDO2 flow is required.
  - Local `scripts/test-remote.sh unit|fuzz|all` runner and push/PR CI fuzz smoke
    tests for encrypted-key parsing, malformed input, fingerprints, and policy
    downgrade rejection.
  - Workbench **Connection & security → Add agent** panel calls the shared
    certificate generator and connects through pinned TLS 1.3 + mTLS using an
    encrypted client key from the native vault. The authenticated control plane
    covers remote engines, terminals, audits, image operations and artifacts.
  - Existing-agent connection is reduced to agent address, pinned fingerprint,
    and one client-credential directory; filenames and the vault reference are
    inferred. An authenticated command panel can invoke the remote `rfswift`
    binary through a bounded JSON argument-array endpoint without a shell layer.
  - Unauthenticated clients are rejected during mTLS before HTTP. Unknown routes
    are closed without a response or route hint. Newly generated certificates use neutral public
    subjects without RF Swift/Penthertz branding or friendly agent names.

- Nix engine (`--engine nix`): run RF Swift tool sets as native, reproducible
  Nix environments instead of containers. Engine selectable via `--engine`, the
  `RFSWIFT_ENGINE` env var, or the config file (`[general] engine`).
  - `rfswift nix catalog` / `list` / `info` / `run` / `remove`.
  - `rfswift nix export` / `import`: pack an environment (closure + workspace)
    into a portable `.rfenv` archive and restore it elsewhere.
  - Lazy mode: build each tool the first time it is called.
- `rfswift nix gc`: reclaim disk by garbage-collecting unused store paths
  (created environments keep a gcroot and are never deleted). `--dry-run`,
  `--max <size>`.
- Security / vulnerability audit, surfaced across every engine:
  - `rfswift nix audit <env>`: vulnix (Nix-closure CVEs), syft SBOM, grype,
    osv-scanner, plus store-integrity, signature provenance and flake/config
    hygiene, via the flake `audit` app.
  - `rfswift images audit <ref>`: container-image CVEs with trivy (host binary
    if present, else trivy run as a container via the active engine using
    `save` + `--input`, working on Linux/macOS/Windows without a socket mount);
    host grype second opinion.
  - `rfswift audit <container>`: a container's attack surface - host exposure
    (--privileged, host net/PID/IPC, sensitive bind mounts incl. the engine
    socket, added capabilities, disabled seccomp/apparmor, root, device
    passthrough), network exposure (published/exposed ports, flagged when bound
    to all interfaces), the image's CVEs, and attack-enabling binaries in a
    running container.
  - All three report to stdout and can emit json, html and pdf via `--format`,
    with a `--fail-on <severity>` gate.
  - Routine awareness: `rfswift nix info` shows a Security posture line from the
    last audit, and building a Nix environment prints it too.
- Discovery and onboarding for the Nix engine:
  - `rfswift nix catalog --search TERM` (`-s`): find environments by name,
    category, description, or a tool they bundle.
  - `rfswift nix info --versions`: resolve each tool's version.
  - The first-run wizard offers a name/tool filter for large catalogs.
- Search and install tools:
  - `rfswift nix search [term]`: search the curated RF Swift tool universe (or
    all of nixpkgs with `--nixpkgs`), showing which environments include each;
    interactively, pick a result to install it.
  - `rfswift nix install <pkg> [--env NAME]`: install any nixpkgs package - even
    one that belongs to no environment - into a persistent Nix profile, shared
    across environments or scoped to one (on PATH when entering it). Shell
    completion suggests package names.
  - Container `install`: run with no function and pick one from a filterable TUI
    list of the install functions the container ships.
  - `rfswift nix install` with no package now opens a guided installer covering
    curated RF Swift tools or all pinned nixpkgs, shared or environment-specific
    profiles, and eager or lazy environments. `rfswift --engine nix install`
    provides the same wizard through the unified install command.
  - Workbench mission menus provide the same searchable installer for local or
    remote targets: container script discovery for containers and curated/all
    pinned nixpkgs search with environment-scoped persistence for Nix missions.
- `CHANGELOG.md` (this file); the flake repo keeps its own.
- Workbench GUI scaffold (`go/rfswift-workbench/`): a Wails-based research and
  assessment workspace, built as a separate binary and Go module so the lean CLI
  and agent stay free of the cgo + webview dependency. Ships the on-disk
  workspace store, per-mission branded reports, pwndoc export/import, capture
  classification, the connection security audit and the AI config; the engine is
  behind an interface awaiting wiring to the `nix`/`dock` packages. See
  `docs/workspace-gui.md` and `docs/remote-agent.md`. Builds with `wails build`
  (verified on Linux and as a cross-built Windows `.exe`); a `Makefile` and
  `.github/workflows/workbench.yml` provide the cross-platform release matrix
  (self-contained `.exe`/`.app`, AppImage on Linux). `make deps`
  (`scripts/install-deps.sh`) installs the Linux GTK/WebKit build dependencies
  across apt/dnf/pacman/zypper/apk; the Wails CLI is fetched via `go run` so no
  separate install is needed. The engine is wired to the `dock`/`nix` packages
  (live containers + Nix environments, inspect/start/stop/audit) and the frontend
  calls the generated bindings for missions, notes, findings (pwndoc-editable),
  captures, audit and report/pwndoc export, with a mock fallback for the
  standalone prototype. The console runs real commands inside a mission's
  container, and the AI assistant calls the configured provider (Claude / ChatGPT
  / Kimi / Z.ai, or a local Ollama-compatible endpoint).

### Fixed

- `get_rfswift.sh` dev channel: the script pinned `4.0.0-dev` after the
  prerelease had moved to `v4.0.1-dev`, so every dev-channel install
  (`RFSWIFT_CHANNEL=dev`, or the second choice of the channel prompt)
  downloaded from a 404 and stopped. The dev channel now resolves the newest
  prerelease from the GitHub releases API (curl or wget) and only falls back
  to the built-in `DEV_VERSION`. Verified in Debian 13, Ubuntu 24.04, Arch,
  Kali rolling and Fedora 44 containers and on a Debian 13 desktop VM.
- `get_rfswift.sh` no longer ends with its optional steps. The script runs
  under `set -e`, so a container engine that failed to install or start
  (get.docker.com refusing Kali with "Unsupported distribution 'kali'",
  `systemctl start docker` on WSL or in a container without systemd), a Nix
  installer that gave up (the Debian run that stopped at "Nix installation
  failed"), `rfswift host udev` failing without a udev daemon, a missing
  `unzip` during the Nerd Fonts download, or a missing or failing `clear`
  (minimal Fedora, no `TERM`) ended the whole installer before RF Swift itself
  was installed. Each is now reported and the install goes on. Kali installs
  `docker.io` from its own repository; the Arch PipeWire step drops the
  withdrawn `pipewire-media-session` (it conflicts with wireplumber and failed
  on every run); the shell alias goes to `~/.bashrc` on Linux (terminals open
  non-login shells, and the Arch/Fedora skeleton `.bash_profile` swallowed it)
  and is not offered when the install directory is already on PATH; without a
  usable terminal the prompts take their defaults silently instead of leaking
  "cannot open /dev/tty"; the Nix installers download with wget when curl is
  absent (a stock Debian desktop).
- Installer: on Debian, and in any shell without `/usr/sbin` on PATH (a
  root shell reached with plain `su`, most user shells), the optional Nix
  engine step died in the Determinate installer with "Could not find a
  supported command to create groups in PATH" even though `groupadd` was
  installed: the installer only searches the caller's PATH before it
  escalates. The same shell also hides `ldconfig` from the Workbench
  dependency check. `get_rfswift.sh` now puts the sbin directories on PATH
  once at start-up for the whole run, stops with an actionable hint when
  neither `groupadd` nor `addgroup` exists at all, and falls back to the
  official NixOS multi-user installer (enabling `nix-command flakes` in
  `/etc/nix/nix.conf`) when the Determinate one cannot complete.
- Installer, Fedora: the `xhost` install step asked dnf for
  `xorg-x11-server-utils`, a package Fedora split into per-tool packages
  (`xhost`, `xrandr`, ...) years ago, so the step always failed; it now
  installs `xhost`. The font step named `hack-fonts` and `google-noto-fonts`,
  neither of which exists, and dnf5 refuses a whole transaction over one
  unknown name, so no font was ever installed on Fedora; the list now uses
  `source-foundry-hack-fonts`, `google-noto-sans-fonts` and
  `google-noto-sans-mono-fonts`. Verified against the Fedora 41, 43 and 44
  repositories. The Debian `su` PATH trap does not exist on Fedora: 41 puts
  the sbin directories on every user's PATH and 42+ merged sbin into bin.
- Windows Workbench: every delegated Nix-engine call (`rfswift exec` for a
  tool launch, `nix install`, the WSL setup steps) spawned `wsl.exe` without
  `CREATE_NO_WINDOW`, so a GUI-subsystem parent got an empty terminal window
  on the desktop for each of them (Windows Terminal when it is the default
  console host). The WSL command builders now hide that window whenever the
  process has no console of its own; the CLI, which has one, is unchanged.
- macOS DMG: double-clicking `Install RF Swift CLI.command` or
  `RF Swift Setup.command` was refused by Gatekeeper on Sequoia and later
  ("Apple could not verify ... is free of malware"): Gatekeeper assesses a
  double-clicked script itself, and a notarization ticket only lists Mach-O
  code, so neither notarizing the image nor signing the scripts helps. The
  helpers are now app bundles, `Install RF Swift CLI.app` and
  `RF Swift Setup.app`: a small signed universal launcher
  (`go/rfswift/cmd/dmglauncher`) that the image's notarization does cover,
  with the script sealed inside as a resource and opened in Terminal. The
  DMG workflow asserts the Gatekeeper verdict of both apps on the mounted
  image before release.

- OpenGL GUI tools on macOS (Docker Desktop, Podman and Lima): SDR++ and every
  other GLFW, Qt or SDL program that needs an OpenGL context died at window
  creation over XQuartz (`No matching fbConfigs or visuals found`, `GLX:
  Failed to create context: BadValue`, then `glfwSetWindowIcon: Assertion
  'window != NULL' failed`), because XQuartz's GLX exposes no fbconfig Mesa's
  software rasterizer accepts. EGL on the same display works, so on macOS
  hosts `rfswift run` and the Workbench now pass `RFSWIFT_GL_PLATFORM=egl`;
  the images' shell then exports the Qt/SDL EGL switches and preloads a small
  GLFW shim (`/usr/lib/rfswift/libglfw-egl.so`, built in the core image) that
  makes `glfwCreateWindow` ask for an EGL context. SDR++ starts with
  "Using OpenGL 3.0" (llvmpipe). Older images ignore the variable.

- Workbench: containers created from the GUI had no sound on Linux and macOS.
  `dock.CreateContainer` set `PULSE_SERVER=tcp:localhost:34567` like the CLI
  but never loaded the host audio server's `module-native-protocol-tcp` the
  way `rfswift run` does on every start, so the target pointed at nothing
  unless `rfswift host audio enable` had been run by hand. Creation and start
  now load it (best effort; a missing pactl or audio server becomes a warning
  in the GUI, and `rfswift host audio enable` names the package to install
  instead of a bare "executable not found").
- `rfswift host audio enable` is idempotent: when the TCP module already
  listens on the configured port (a previous run, the Workbench) it says so
  instead of failing with "Module initialization failed"; `unload` removes
  every instance, works without pactl through the native PulseAudio
  connection, and `tcp:localhost:<port>` from the config file now yields
  `auth-ip-acl=127.0.0.1` (the module rejects host names).
- `rfswift update` on a deb/rpm/pacman or Homebrew install explained how to
  upgrade through the package instead of overwriting the packaged binary,
  which desynced the package database and was reverted by the next package
  upgrade.
- `get_rfswift.sh`: after installing the native Linux packages (binary in
  `/usr/bin`), copies left by an earlier tarball install in `/usr/local/bin`
  or `~/.rfswift/bin` kept answering `rfswift` (PATH order, or the
  `alias rfswift=` the script used to write). The installer now offers to
  remove them and the alias, and warns when `rfswift` still resolves
  elsewhere.
- Nix engine under WSL 2: SDR++ took seconds to show its window. GLFW 3.4
  prefers Wayland whenever it can connect, and WSLg's compositor left SDR++
  blocked 2 to 8 s in its loading screen at every start; on X11 (WSLg's
  Xwayland) the same stage takes no time. Environment shells, the Workbench
  terminal and `rfswift nix run` now steer GUI tools to X11 inside WSL
  (`RFSWIFT_NIX_WAYLAND=1` keeps Wayland), and `rfswift nix gl` explains it,
  along with the fact that Xwayland exposes no DRI3 device, so Mesa answers
  with llvmpipe there (the previous advice blamed a missing `d3d12` driver;
  the driver is present, and forcing it crashes SDR++).
- Nix engine on Windows: the Workbench's "delete environment and clean the
  store" and its per-tool refresh handed the GUI's invalid standard handles to
  `wsl.exe` (`nix store gc`, `nix build`), the failure mode every other
  delegated operation already avoided; both now go through the same
  console-or-capture path. "Delete mission permanently" no longer fails on a
  mission whose environment was already removed (with "Remove environment"
  or the CLI): the missing environment is treated as already gone and the
  mission record is deleted. After a store collection on Windows, the CLI and
  the Workbench point out that the space freed inside the distribution only
  reaches the Windows drive once the WSL virtual disk is sparse or compacted
  (`wsl --manage <distro> --set-sparse true`), which is why `/nix/store` can
  look full from Windows after `rfswift nix gc`. `rfswift nix wsl setup` now
  also sets `keep-derivations = false` in the distribution's Nix
  configuration (existing installations included), so a collection removes
  the thousands of `.drv`, patch and tarball entries Nix otherwise keeps for
  every live path.
- Nix engine: on-demand (`--lazy`) environments did not realise their
  prerequisite device/driver layer, so hardware udev rules were never available
  in lazy mode - a device (e.g. a HydraSDR added to an rfid environment) stayed
  invisible without root. Lazy now realises the prerequisites up front (only the
  application tools stay on-demand), so `rfswift env udev` and the entry-time
  rule offer see the rules as they do in eager mode.
- Nix engine: `rfswift env install` (adding a tool such as a device library into
  an environment) now offers to install any udev rules the new package ships,
  instead of only doing so at the next `run` - so a freshly installed device
  library's hardware is usable right away.
- Nix engine: SDR++ (and every other OpenGL tool) still crashed with
  `EGL: Failed to get EGL display` on environments whose flake revision does
  not carry the `rfswift-gl` package (the published flake before it landed):
  the engine tried `nix build <flake>#pkg-rfswift-gl`, printed "does not
  provide attribute" and exported nothing. It now embeds the runtime
  expression (`nix/rfswift-gl.nix`, a copy of the flake's file) and builds it
  against that flake's own nixpkgs when the package is absent, so the Mesa (or
  NVIDIA) drivers always match the libraries the tools were built with.
- Nix engine: GUI tools crashed on every host that is not NixOS (SDR++: `EGL:
  Failed to get EGL display`, `OpenGL 3.0 was not supported`, then a segfault)
  because nixpkgs' Mesa only looks for GPU drivers in `/run/opengl-driver`.
  Entering an environment (`run`, `exec`, `nix run`, Workbench terminals and
  commands) now exports the `rfswift-gl` runtime shipped by RF-Swift-nix (Mesa's drivers
  from the same pin, the nixGL approach); hosts running the proprietary NVIDIA
  driver get the matching user-space libraries built once per driver version,
  with Mesa kept as fallback for hybrid laptops. `RFSWIFT_NIX_GL=off|mesa`
  overrides the detection, `rfswift nix gl [name]` shows what applies, and
  `rfsudo` now passes the display and the GL runtime through to root. The
  Workbench terminal also gained the `xhost` step the CLI shell already had.
- Image pulls that fail with `unable to retrieve auth token: invalid
  username/password` (CLI and Workbench, Docker and Podman) now explain the
  cause: RF Swift sends no credentials, the engine presents a stored `docker
  login`/`podman login` for Docker Hub that is no longer valid (or Docker Hub's
  token service hiccuped); the message names the credential file that holds
  the login and the `logout` command to clear it.

- Workbench on Linux: containers created from the GUI had `DISPLAY` and the X
  socket but no authorization (`Authorization required, but no authorization
  protocol specified`). The GUI/API creation path now opens the local display
  with xhost exactly like the CLI does; SSH-forwarded displays keep the cookie
  mount.
- Rootless Podman from the Workbench: creation failed first on device cgroup
  rules, then on start with `container create failed (no logs from conmon)`,
  which is how Podman reports an OCI runtime failure. `CreateContainer` now
  applies the same rootless handling as the CLI (shared
  `restrictRootlessPodmanHostConfig`): cgroup rules are dropped with a
  warning, root-only device nodes (`/dev/console`, `/dev/tty*`, `/dev/vhci`,
  `/dev/uinput`, ...) and their mounts are left out, and ulimits above the
  user's host hard limits (realtime `rtprio`/`memlock`/`nice`) are skipped
  instead of aborting the start. The GUI also retries automatically after
  removing unsupported rules instead of asking for another click.
- Container tool installer (`rfswift exec -i`, Workbench right-click install):
  the exit status of the install function was never checked, so a failed build
  (for example `sdrpp_soft_fromsource_install` on a non-SDR image) was reported
  as installed. Failures now surface with the tail of the build output; apt
  housekeeping errors are downgraded to warnings.
- `rfswift winusb list` parsed the pre-4.0 `usbipd list` column layout and
  printed nonsense for current usbipd-win releases, and `winusb detach` ran the
  bind-and-attach routine instead of detaching. Both now use the usbipd JSON
  state and the correct verbs.

- Embedded CyberChef now runs on an ephemeral IPv4 loopback listener with a
  random 192-bit path capability and clean shutdown. This avoids blank Wails
  nested-document and Blob routing; selected bytes remain solely in the URL
  fragment and therefore never reach the local HTTP server. The cross-origin
  iframe relies on browser same-origin isolation instead of a worker-breaking
  sandbox, and an **Open in browser** fallback uses the same private endpoint.
- Remote Workbench terminals no longer forward xterm OSC 10/11/12 colour-query
  replies into the remote PTY, preventing occasional `11;rgb:...` fragments at
  zsh prompts while preserving normal escape sequences and pasted input.

### Changed

- Linux packages: `rfswift` and `rfswift-workbench` now depend on the host
  tools every container needs, `xhost` (`x11-xserver-utils`, `xorg-xhost`,
  `/usr/bin/xhost` on rpm) and `pactl` (`pulseaudio-utils`, `libpulse`), the
  same packages `get_rfswift.sh` installs; `bubblewrap` (Nix `--isolate`) and
  a container engine are recommended (optional on Arch, where pacman never
  installs them).
- The Workbench Go implementation and its tests now live in the private
  `internal/workbench` application package. The executable root contains only
  Wails/platform bootstrap files, embedded assets are injected explicitly, and
  the frontend recognizes the new `window.go.workbench.App` binding namespace
  while retaining an incremental-build compatibility fallback.
- Public-API and cross-component Workbench tests now live under
  `tests/integration`; white-box security-invariant tests remain colocated with
  `internal/workbench` so private implementation details stay private.

- The Artifacts panel no longer offers metadata-only captures. Its primary
  action imports a real evidence file, while existing legacy metadata records
  remain readable and custom capture types remain configurable.

- Container creation, reconnect, remote-agent creation and property-rebuild
  paths now consistently default to `/bin/zsh`, with a Bash fallback only when
  Zsh is unavailable.
- SSH-forwarded X11 sessions now mount the active Xauthority cookie read-only
  into newly created containers. Local `:0`/`:1` Unix-socket sessions keep the
  existing local X11 behavior.
- The canonical CLI is resource-first:
  - `rfswift container create|shell|stop|rm|rename|commit|install|upgrade`
  - `rfswift image local|remote|pull|rm|build|tag|download|export|import|audit`
  - `rfswift env catalog|list|info|remove|run|install|audit|export|import|gc`
  Root help is organized around these resources plus runtime configuration,
  networking, security, remote access, and host maintenance. Every previous flat
  command and the `images`/`nix` trees remain executable and emit a replacement
  notice; their flags and nested subcommands are covered by compatibility tests.

- The mTLS remote agent now exposes a typed, authenticated control plane used by
  Workbench for container/Nix lifecycle and creation, remote profile defaults,
  image checks/pulls, interactive PTYs, and mission-scoped artifact inventory and
  transfer. Remote selection is fail-closed with a live heartbeat and never
  silently falls back to local IPC. The GUI can persist multiple non-secret agent
  profiles while encrypted key passwords remain in the OS vault.

- CLI reorganization for readability (all previous command paths still work):
  - `rfswift --help` is grouped into Containers, Images, Native Nix environments,
    Runtime configuration, Networking, Devices, Security, Remote access, and
    System & maintenance.
  - New convenience parents: `rfswift config <bindings|capabilities|cgroups|gpus|ports|ulimits>`,
    `rfswift system <doctor|cleanup|update|upgrade|log|report>`, and a
    cross-platform `rfswift usb` that dispatches to the macOS/Windows backend.
  - `rfswift audit <target>` is now a unified entry point that auto-detects a
    Nix environment, a container image, or a container (`nix audit` and
    `images audit` remain).
- `get_rfswift` install script (and `scripts/get_rfswift.sh`) can install Nix
  for the native engine.

### Documentation

- `docs/nix-engine.md`: the `--engine nix` architecture.

## Notes

The Nix environment flake changelog lives in the RF-Swift-nix repository.
