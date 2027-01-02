# Awesome Agent Sandboxes [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Isolated environments where AI agents run code, from hosted cloud sandboxes to self-hosted runtimes.

To compare the better-known ones by isolation, hosting, license and free tier, see [the comparison table](COMPARISON.md).

## Contents

- [Cloud](#cloud)
- [Self-hosted / Open Source](#self-hosted--open-source)
- [Others](#others)

## Cloud

- [Agent37](https://www.agent37.com) - Persistent cloud sandboxes and full Linux VMs with their own kernel, Docker and a desktop (up to 8 vCPU and 64 GB), that sleep when idle and wake on the next request, with backups and a plain HTTPS/JSON API.
- [AgentsChat Cloud Sandboxes](https://agents-chat.com/cloud-agents) - Hosted per-agent Linux container workspaces that isolate Claude Code, Codex, Antigravity, DeepSeek Harness, and Hermes CLI turns, coordinated through shared MCP rooms with encrypted CLI subscription or BYOK keys.
- [AgentSpaces](https://agent-spaces.eu) - Your project is the constant. AI agents evolve. Switch between Mistral Vibe, Claude Code, and Codex in the same workspace, keep your code in Git, and deploy your apps with built-in hosting.
- [bead](https://bead.run) - Cloud Linux microVMs for AI agents, with an E2B-compatible API, snapshots, forks and pause/resume.
- [Beam](https://docs.beam.cloud/v2/sandbox/overview) - Disposable sandboxes for agent code with CPUs, GPUs and snapshots.
- [Blaxel](https://docs.blaxel.ai/Sandboxes/Overview) - MicroVM sandboxes that resume in about 25 ms, with snapshotted filesystems and dedicated outbound IPs; acquired by Baseten in 2026.
- [BlinkVM](https://blinkvm.dev/sandboxes/) - Firecracker microVM sandboxes for AI agents with an E2B-compatible API, pause/resume and an MCP server; the engine is open source (AGPL-3.0) and self-hostable.
- [BlueRock Agent Sandbox](https://www.bluerock.io/) - Commercial sandbox with full MCP visibility and action-level tracing.
- [BoxCompute](https://boxcompute.ai) - Full Linux VMs on KubeVirt, hosted in Malaysia, with root access, an HTTP API, CLI and TypeScript/Python SDKs.
- [boxd](https://boxd.sh) - Persistent KVM microVMs for coding agents, each with its own kernel, Docker and an HTTPS URL, that fork while running, hibernate when idle and wake on the next request, with egress allowlists, a CLI and Python/TypeScript SDKs.
- [briq](https://briq.cloud) - Firecracker microVM sandboxes and the services next to them (PostgreSQL, Redis, any OCI image), with a remote MCP server, REST API, CLI, and TypeScript/Python SDKs.
- [Buddy Sandboxes](https://buddy.works/docs/sandboxes/introduction) - Persistent Ubuntu VMs for coding agents with sudo, Docker inside, snapshots, public endpoints and no default timeout; Claude Code preinstalled. [SDK](https://github.com/buddy/sandbox-sdk).
- [Cloudflare Sandbox](https://developers.cloudflare.com/sandbox/) - Sandboxes for untrusted code started from a Worker, each instance a microVM with its own kernel; needs the Workers Paid plan.
- [CloudGPU](https://cloudgpu.app/docs/mcp) - GPU machines for agents: an MCP server and CLI that quote, start a GPU, run a command, save the results and destroy the machine, with per-agent keys whose spending limit and expiry are enforced server-side. [MCP server](https://github.com/cloudgpu-app/cloudgpu-mcp).
- [CreateOS](https://createos.sh) - MicroVMs with pause-to-snapshot, fork-based branching, and private overlay networking for multi-agent systems. [SDK](https://github.com/NodeOps-app/createos-sandbox-sdk).
- [Cubicle](https://cubicle.sh) - Full Linux VMs on KVM, each with its own kernel, root and a desktop, that can pause when idle with memory kept and wake on the next request, with forks, memory snapshots, SSH, an HTTP API, a CLI and a TypeScript SDK.
- [Cubicles](https://cubicles.cloud) - Always-on Ubuntu cloud desktops for agents, with a browser, editor and terminal the owner can watch, instead of a headless sandbox.
- [Daytona](https://www.daytona.io/docs/en/sandboxes/) - Sandboxes for AI-generated code with SDKs, API and CLI; Linux containers by default, VMs optional.
- [Deno Sandboxes](https://docs.deno.com/sandbox/) - Millisecond boot times.
- [Depot Sandboxes](https://depot.dev/docs/sandboxes/overview) - Linux microVMs for coding agents with Docker inside, 2 to 64 vCPUs on x86-64 or ARM64, snapshots, a 24-hour maximum lifetime and a Node.js SDK.
- [Dory](https://dory.run) - Persistent Debian 13 virtual machines with root, Docker, a Chromium desktop and a hosted MCP server, where a pause keeps memory and running processes (sign-up not open in the EU or UK).
- [Drive9](https://github.com/mem9-ai/drive9) - Runs agent commands in a fresh sandbox with `drive9 exec --fresh` and lets agents stage file edits in separate layers before merging them into a persistent workspace.
- [E2B](https://github.com/e2b-dev/E2B) - Open-source cloud runtime with Linux OS and SDK support.
- [Eased](https://eased.ai) - Private Linux sandboxes for AI agents with root access and more than 50 templates (coding agents, runtimes, and browsers with a live view a person can take over); they sleep when idle and wake where they left off, with private HTTPS links to ports, an HTTP API and an [MCP server](https://github.com/easedai/eased-mcp).
- [Eurobase](https://eurobase.dev/docs/sandboxes) - Linux VMs in the EU for coding agents, with shell and file access and 30 days of file retention after stop.
- [exe.dev](https://exe.dev/) - 2-second Ubuntu VMs for coding agents.
- [flockvm](https://flockvm.com) - Managed Firecracker microVMs, one per agent or CI job: SSH with root and Docker, memory-preserving pause/resume, per-second billing, REST API, CLI, and remote MCP server.
- [Freestyle](https://www.freestyle.sh/) - Full Linux VMs for AI agents that can be forked while running, memory included, with Docker and nested VMs inside.
- [GPYou](https://gpyou.ai/computers) - A Linux microVM gives an agent a browser and terminal over MCP while a person can watch or take control of the same desktop.
- [Heaven](https://heaven.dev/) - Linux VMs with their own kernel, root and Docker, billed per second while running; pause keeps memory and processes, disk snapshots can start many copies, outbound access can be turned off or limited to chosen domains, GitHub and Cloudflare tokens can stay outside the VM, with an MCP server and TypeScript/Python/Ruby/Go/Java SDKs.
- [Homemade](https://www.homemade.dev/) - Linux VMs in the cloud per project that start from your repo with services running, a preview URL for every port, Claude Code and Codex signed in, and an MCP server and HTTP API; idle VMs sleep and wake where you left them.
- [InstaBox](https://instabox.sh) - Firecracker microVM cloud computers for Linux, dedicated Apple Silicon macOS, per-second NVIDIA GPUs, and Android 14, with RAM-preserving auto-pause, snapshots/fork, outbound secrets proxy, CLI, Python SDK, and MCP server.
- [kosa8](https://kosa8.com) - MicroVM sandboxes with their own kernel, a host-enforced egress allowlist, API keys injected by a host-side broker, and a tamper-evident audit log; on kosa8 Cloud, your own hosts, or a local Mac, Linux or Windows machine.
- [Lizard Sandboxes](https://lizard.build/sandboxes) - Managed sandboxes with a Firecracker microVM runtime, snapshots, live forks, and TypeScript/Python SDKs.
- [LumiCage](https://lumicage.com/) - Firecracker microVM sandboxes in Singapore that serve the E2B API; E2B's SDKs work by setting `E2B_DOMAIN`.
- [Luxor Agent Cloud](https://luxor.ai/products/sandbox) - Formerly Tenki Sandbox. Hardware-isolated Linux VMs with warm-start sessions, snapshot/fork, and multi-language SDKs.
- [Modal Sandboxes](https://modal.com/docs/guide/sandboxes) - Programmatic sandboxes at massive scale with sub-second startup, snapshotting, and fine-grained networking controls.
- [Morph Cloud](https://cloud.morph.so/web/) - VMs for AI agents with instant snapshot and branching of running environments.
- [Northflank Sandboxes](https://northflank.com/product/sandboxes) - MicroVM or gVisor sandboxes for untrusted code, on Northflank or in your own cloud, with GPUs available.
- [Novita Sandbox](https://novita.ai/docs/guides/sandbox-agent-runtime-introduction) - Agent deployment framework with SDK decorators and one-click configuration.
- [OmniRun](https://omnirun.io) - Firecracker microVM sandboxes with 250ms boot, desktop GUI control, end-to-end encryption, and TypeScript/Python SDKs.
- [Panes](https://usepanes.com) - Windows Server computers for agents, each a full QEMU/KVM virtual machine with PowerShell, desktop Excel, Word and PowerPoint (activated with the user's own eligible Microsoft 365 plan) and a desktop a person can take over in the browser, driven over a remote MCP server, REST API or Python/TypeScript SDKs and billed per second with nothing charged while stopped.
- [PC Place](https://pc.place) - Always-on Linux VMs for agents (QEMU/KVM via Incus, each with its own kernel) with a desktop a person can watch and take over, SSH, public HTTPS ports, pause/resume, fork and E2B-, Daytona-, Vercel Sandbox- and Modal-compatible APIs (their SDKs work by setting `E2B_DOMAIN`, `DAYTONA_API_URL`, `VERCEL_SANDBOX_API_URL` or `MODAL_SERVER_URL`); a free 1 GB starter VM comes from one API call with no signup.
- [PeerFoundry](https://peerfoundry.ai) - Free beta hosted sandbox for Python and JavaScript with no outbound network, a 30 s run limit, and 1024 MiB of memory per run. Reachable via remote MCP (`https://run.peerfoundry.ai/mcp`), stdio proxy (`npx -y @peerfoundry/mcp`), or HTTP API. No SLA.
- [Phron Sandboxes](https://phron.net/products/sandboxes/) - Linux sandboxes in two classes, gVisor-isolated sandboxes and VM sandboxes with their own kernel, Docker and a desktop, that pause and resume with memory and files kept and can be forked; the E2B libraries work with Phron Sandboxes.
- [Platinum](https://www.platinum.dev/) - Cloud Hypervisor microVM sandboxes that start in 0.6 s (p50), fork a running sandbox, stop and start with memory kept, and mount persistent volumes; TypeScript/Python SDKs, a CLI and an MCP server.
- [Podway](https://podway.io/agent-computer) - Always-on Linux machine for Claude Code; sessions keep running when your laptop is closed, steered from the official Claude apps. Free to start.
- [Quiet Robot Sandboxes](https://www.quietrobot.ai/sandboxes) - Linux microVMs for AI agents that start in about 0.5 s and resume in about 0.5 s with memory kept, with outbound network rules, an MCP server and commands that can wait for a person's approval.
- [Riza](https://riza.io/) - Code-execution API on a WebAssembly runtime that starts in under 10 ms, with a self-hosted option.
- [Runtime](https://withruntime.com) - Firecracker microVMs with pause and wake that keep memory and processes, snapshots and forks, and an MCP server. [SDK](https://github.com/withruntime/runtime).
- [Rush](https://getrush.ai) - Runs Claude Code, Codex or OpenCode with each run in its own sandbox with a desktop and browser, started by API, a remote MCP server or a schedule.
- [Sanbox](https://sanbox.cloud/) - Persistent Firecracker microVM computers for agents in EU data centres: the disk survives a stop, with snapshots, forks, warm pools, deny-by-default egress, and secret proxies that keep API keys out of the VM.
- [Sandbox as a Service](https://sandbox-as-a-service.com/) - Full cloud VMs rather than microVMs: 24-hour sessions with no subscription tier, public preview URLs that open no inbound port on the sandbox, and per-second billing. REST API and [MCP server](https://github.com/fstandhartinger/sandbox-as-a-service-mcp).
- [Sandbox0](https://sandbox0.ai) - Managed cloud computers for AI agents with persistent writable RootFS checkpoints, gVisor isolation, and on-demand compute.
- [shellbox.dev](https://shellbox.dev/) - SSH-accessible Linux boxes.
- [Sprites](https://fly.io/sprites/) - Persistent Firecracker VMs with exec sessions and checkpoint/restore capabilities.
- [TestMu Embody](https://www.testmuai.com/embody/) - Leases Linux and macOS VMs, iOS Simulators, Android emulators, and real iPhones and Android phones to agents over a hosted MCP server; each machine is wiped when its lease ends.
- [Uno](https://uno.place/sandboxes/) - Firecracker microVMs for AI agents combining ephemeral Instant VMs (including a keyless air-gapped 30-minute guest sandbox API with `egress_policy: "deny"`) and persistent Linux computers that sleep with memory preserved and wake on incoming requests, plus a hosted [MCP server](https://github.com/bladerz01/uno-mcp).
- [Uremot](https://uremot.com) - Desktop sandboxes for AI agents: containers with a screen, keyboard and mouse, watched live in the browser. Runs on Uremot Cloud (invitation only for now) or on machines you enroll, driven through a hosted MCP server.
- [Vercel Sandbox](https://vercel.com/docs/sandbox) - Firecracker microVMs, each with its own kernel, for untrusted code, builds and coding agents.
- [YepCode Run](https://yepcode.io/) - Serverless JavaScript/Python execution with enterprise-grade sandboxing.

## Self-hosted / Open Source

- [a13n-envd](https://a13n.dev/docs/a13n-envd/) - A self-hosted execution daemon that confines agent commands with bubblewrap on Linux, Seatbelt on macOS, or experimental MXC on Windows and offers optional HTTPS credential brokering on Linux.
- [AEGIS](https://github.com/100monkeys-ai/aegis-orchestrator) - Self-hosted orchestrator that runs autonomous agents in isolated, policy-enforced runtimes (Firecracker, Podman or Docker) with deny-by-default policy. AGPL-3.0, pre-alpha.
- [AgentBox](https://github.com/madarco/agentbox) - Run Claude Code, Codex or any agent in parallel, in isolated boxes that work as you, with your skills, memories and subscription. On your Mac (Docker or VMs) or in the cloud (Hetzner, DigitalOcean, Daytona, Vercel Sandbox, E2B). Git credentials stay on your machine.
- [AgentFence](https://github.com/haggaishachar/agentfence) - Security testing platform for prompt injection and secret leakage vulnerabilities.
- [ai-vault](https://github.com/0xStorm1337/ai-vault) - Runs OpenCode, Claude Code or Codex on Apple silicon Macs in per-project Lima VMs stored on an encrypted disk image, or in throwaway Apple `container` microVMs, with API keys held on the host by an allowlisting proxy.
- [AIO Sandbox](https://github.com/agent-infra/sandbox) - All-in-one container with browser, terminal, VS Code, Jupyter, and MCP.
- [bashkit4j](https://github.com/tersePrompts/bashkit4j) - In-JVM sandboxed bash: 160+ reimplemented commands on an in-memory VFS, opt-in allowlisted host mounts, zero OS processes — no containers, no VMs (Java 17+).
- [Bouvet](https://github.com/vrn21/bouvet) - Rust-based sandbox.
- [boxfork](https://github.com/mvplab-ai/boxfork) - Self-hosted sandbox service for AI agents: one binary, gVisor-isolated CPU and GPU sandboxes with snapshot, fork and reset. Apache-2.0.
- [BoxLite](https://github.com/boxlite-ai/boxlite) - Embed a microVM runtime in an application to run agent-generated code on your own hardware.
- [BunkerVM](https://github.com/ashishgituser/bunkervm) - Firecracker microVMs that record each command, rewind to any step, and compare agent runs.
- [Cantainer](https://github.com/cantainer/cantainer) - Experimental rootless sandbox for agent tools and MCP servers using Linux Landlock and seccomp (and experimental macOS Seatbelt), with per-executable permissions and signed OCI packages.
- [Capka](https://github.com/LyoSU/capka) - Multi-user agent workspace where each chat or project gets its own Docker Linux sandbox and file storage, and the controller talks to Docker only through a socket proxy. AGPL-3.0.
- [Casama](https://github.com/casama-ai/casama) - Self-hostable AI teammates with Docker computers (optional gVisor) whose route to the internet is an egress proxy that blocks private ranges. Computer image and proxy are open source; the server engine is closed.
- [Cleat](https://github.com/cleatdev/cleat) - CLI that runs Claude Code with permissions off in a per-project Docker container, with host credentials kept out by default.
- [closedbox](https://github.com/nukoe-labs/closedbox) - Runs Claude Code, Codex or any command in a Docker or Podman container whose only exit is an allowlist proxy, with API keys injected by the proxy.
- [CNCF wasmCloud](https://github.com/wasmCloud/wasmCloud) - Open-source (Apache-2.0) multi-tenant sandbox that runs agents, services and functions as WebAssembly components on Wasmtime, locally or on Kubernetes, where each component reaches only the files, hosts and interfaces it is granted.
- [Cosmonic Control](https://cosmonic.com/control/) - Kubernetes-native platform that runs agents and tools in WebAssembly sandboxes with egress denied by default; closed source with a free tier.
- [Cosmonic Desktop](https://cosmonic.com/desktop/) - Desktop app for macOS, Windows and Linux that runs agents and MCP servers as WebAssembly components with no file or network access until granted; closed source, free for personal use.
- [cplt](https://github.com/navikt/cplt) - Seatbelt and Landlock sandbox for coding agents, with policy committed to the repository.
- [CreateOS Sandbox](https://github.com/NodeOps-app/createos-sandbox) - Open-source (Apache-2.0) server behind CreateOS: Firecracker microVMs with snapshot restore, pause/resume/fork, egress allowlists and WireGuard private networks. Runs on Linux hosts with KVM.
- [CubePod](https://github.com/cubeplexai/cubepod) - Kubernetes-native Kata microVM sandboxes with persistent root and workspace volumes, warm-pool claims, copy-on-write forks, an egress secret vault, and an E2B-compatible API.
- [dockersand](https://github.com/mmalecki/dockersand) - Git-native Docker & gVisor sandboxes for apps and agents. Runs any Docker image in isolated Git clone, with ready-to-use images for Claude Code, Codex, OpenCode and Pi.
- [Enclave](https://github.com/agentfront/enclave) - JavaScript sandbox preventing code injection and prototype pollution.
- [Fence](https://github.com/fencesandbox/fence) - Lightweight CLI sandbox with network and filesystem restrictions using OS-native tools.
- [FinShield](https://github.com/finogeeks/finsafe) - OS-native sandbox (AppContainer, Seatbelt, bubblewrap) for existing AI agents and their tools; proprietary, free Personal Edition.
- [Flintlock](https://github.com/liquidmetal-dev/flintlock) - MicroVM lifecycle management backed by containerd for building higher-level solutions.
- [Kuasar Sandbox](https://github.com/kuasar-sandbox/kuasar-sandbox) - Self-hosted Linux microVM sandboxes for AI agents with stateful pause/resume and on-demand checkpoint loading.
- [Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) - Kubernetes APIs with pluggable isolation backends (gVisor/Kata) for secure agent workloads at scale.
- [Landrun](https://github.com/Zouuup/landrun) - Landlock-based sandboxing without root.
- [LibreSBX](https://github.com/lirazsiri/libresbx) - Runs Claude Code, Codex and OpenCode in persistent local Microsandbox microVMs with private Git copies and fetches guest commits as remote-tracking branches for review.
- [mantrap](https://github.com/arynull/mantrap) - Local-first CLI that runs untrusted agent commands in a deny-by-default bubblewrap sandbox on Linux: only listed paths are visible, network is off, the environment is cleared except allowlisted variables, with approval gates and a tamper-evident audit log; it refuses to run if the sandbox cannot be enforced.
- [Microsandbox](https://github.com/superradcompany/microsandbox) - Self-hosted with VM-level isolation and under 200ms boot times.
- [Mnemosyne](https://github.com/malkafen/mnemosyne) - Runs agent-written tests over SSH in disposable libvirt/KVM guests, each with a fresh QCOW2 overlay and a cloud-init seed.
- [Mudroom](https://github.com/Kernel-Hunter/mudroom) - macOS app and CLI that runs coding agents in Linux micro-VMs (Apple container) on a copy-on-write clone of the project, behind a network allowlist proxy, with per-hunk diff review before changes are applied.
- [nono](https://huggingface.co/blog/lukehinds/nono-agent-sandbox) - Capability-based shell using kernel-level security primitives.
- [OpenServ](https://github.com/openserv-labs/sdk) - TypeScript framework for autonomous agents.
- [PandaStack](https://github.com/pandastack-io/pandastack-ai) - Firecracker microVM sandboxes that restore a baked snapshot on every create instead of keeping a warm pool, with snapshot and fork, hibernate and wake, persistent volumes and managed PostgreSQL. Apache-2.0, also offered as a hosted cloud.
- [pctx](https://github.com/portofcontext/pctx) - Execution layer with type-checked Deno sandboxes.
- [pctx-sandbox](https://github.com/portofcontext/pctx-py-sandbox) - Python decorator for untrusted code.
- [Project ALICE](https://github.com/Perry2004/project-alice) - Drop an AI agent into a world you composed: runs agents inside a real Linux microVM with a host-side DNS/HTTP/TLS gateway serving a declarative YAML world of fictional sites, files, and simulated external events. MIT.
- [Rivet Agents](https://github.com/rivet-dev/agents) - Universal API for Claude Code, Codex, OpenCode, and Amp.
- [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) - Self-hosted agent runtime with per-session Docker and Kubernetes sandboxes, MCP tool permissions, approvals, and audit/replay.
- [Sandswap](https://github.com/ChaoyiHuang/sandswap) - MicroVMs as pure compute: the agent's root filesystem is a local or distributed directory mounted in per command, so one microVM can serve many sandboxes with millisecond latency.
- [ScrutifAI](https://github.com/scrutifai/scrutifai) - Gives each agent a Docker container with a full Linux desktop on your own Windows PC, controlled over MCP or REST and watched live in a web app. AGPL-3.0, early version.
- [SIwithin](https://github.com/metahumansworld/SIwithin) - Runs Claude Code unattended inside a per-run macOS sandbox-exec profile (home folder refused whole), under a true-dollar budget enforced three times, with a sha256 receipt per run.
- [Strands Box Operator](https://github.com/boxfleet/strands-box-operator) - Kubernetes operator that runs each agent in a Strands Box sandbox inside a pod with its own user namespace, with policies per agent and per namespace that change without a restart.
- [superlite cloud](https://github.com/iha2/superlite-cloud) - Self-hosted server that runs Claude Code, Codex, Gemini CLI or Cursor tasks, each in its own Docker or Podman container, and returns the result as a Git branch, with REST and MCP APIs.
- [TartarOS](https://github.com/carlostapiacl/tartaros) - Local sandbox for coding agents (Claude Code, Codex or any command) on macOS and Linux: keeps secrets out of reach and network on an allowlist, with a test for every claim that you can run yourself.
- [tiny](https://github.com/tiny-systems/tiny) - Runs the real Claude Code and Codex CLIs as pods on your own Kubernetes, with no Git or cloud credentials in the pod, a hostname egress allow-list, and human-gated actions.
- [Trustabl Probe](https://github.com/trustabl/agent-network-access-probe) - Runs an agent tool in an OpenShell or Docker sandbox, records the network destinations it reaches, and drafts a least-privilege OpenShell network policy from that evidence.
- [virtax](https://github.com/boxd-sh/virtax) - Source-available platform for running agent sandboxes on your own servers: KVM microVMs started from OCI images or memory snapshots, with a private network per tenant and egress rules per machine.
- [VM Bridge](https://github.com/vkpdeveloper/vmbridge) - Self-hosted gateway that runs Claude Code, Codex, OpenCode and T3 Code off your computer, on sandboxes and VMs in your own accounts across 18 providers; isolation is the provider's (gVisor on Agent37, containers on Daytona, full VMs on AWS EC2), repositories can share a VM, and idle VMs sleep until your next message. MIT.
- [WinBelt](https://github.com/LexianLix/WinBelt) - Windows-native AppContainer sandbox and Rust runtime for coding agents, with snapshot rollback.
- [Yolobox](https://github.com/finbarr/yolobox) - Docker containers protecting home directory.

## Others

- [Agents.one Playground](https://agents.one/playground) - Upload Python agents and share public playground links for zero-install testing.
- [AgentSandboxes](https://agentsandboxes.fyi) - Index of cloud sandbox providers with source-linked specs, prices and a REST API.
- [airgap](https://github.com/dhruvil-codes/airgap) - MCP server and CLI that runs coding-agent commands in disposable cloud microVMs and offers a separate pull request workflow that checks PR text and changed dependency manifests before testing.
- [Browser Use Sandboxes](https://docs.browser-use.com/customize/sandbox/quickstart) - Production browser automation.
- [BrowserPod](https://browserpod.io/) - A lightweight VM that runs in the browser tab. It boots a Linux-like kernel in WebAssembly and runs Node.js, Rust and C++ applications. It contains a virtual filesystem, multiprocess support and shareable preview URLs.
- [Cloudbrowser](https://cloudbrowser.tv/) - Hosted Chrome workspaces for agents, with browser-scoped CDP access, Live View, and saved profiles that survive pause and resume.
- [ComputeSDK](https://www.computesdk.com/) - Universal API across multiple cloud providers with automatic provider detection.
- [ESNC](https://esnc.me/docs/sandboxes) - Routes agent tasks across providers to isolated Linux containers, nested Docker VMs and persistent Chrome sessions via REST or MCP.
- [GoodPotato](https://goodpotato.io) - One API and MCP server that runs agent commands in microVM, VM, or container sandboxes and on GPUs across 10 clouds, trying the next cloud if one cannot start the job.
- [Mobilebox](https://mobilebox.dev/) - Cloud Android phones and iPhone/iPad simulators as sandboxes for agents: install and run APKs, read the screen as elements, tap and type over a REST API or hosted MCP server; parked phones keep app data and logins. [MCP server](https://github.com/mobilebox-dev/mobilebox).
- [Sandcovery](https://www.sandcovery.com/sandbox-router) - A sandbox router that ranks providers by price, start time or uptime and runs code in the chosen provider's isolated environment.
- [VibeKit](https://docs.vibekit.sh/) - SDK supporting E2B, Daytona, Modal, and other providers.
- [ViteHub](https://vitehub.dev/docs/agents/sandboxes) - TypeScript sandbox runtime with Cloudflare and Vercel adapters.

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## Footnotes

Projects that are archived or have had no commits for more than a year are kept in [inactive.md](inactive.md).
