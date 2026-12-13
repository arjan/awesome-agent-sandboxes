# Awesome Agent Sandboxes

A curated list of **code-execution sandboxing solutions for AI/LLM agents**.

## Cloud

- [E2B](https://github.com/e2b-dev/E2B) - Open-source cloud runtime with Linux OS and SDK support.
- [AgentSphere](https://www.agentsphere.run/) - MicroVM sandboxes with MCP integration for secure LLM code execution.
- [CreateOS](https://createos.sh) - MicroVMs with pause-to-snapshot, fork-based branching, and private overlay networking for multi-agent systems. [SDK](https://github.com/NodeOps-app/createos-sandbox-sdk).
- [Runloop](https://www.runloop.ai/) - Fast devboxes with snapshots and repo connections.
- [Modal Sandboxes](https://modal.com/docs/guide/sandboxes) - Programmatic sandboxes at massive scale with sub-second startup, snapshotting, and fine-grained networking controls.
- [Deno Sandboxes](https://docs.deno.com/sandboxes/) - Millisecond boot times.
- [Sprites](https://sprites.dev/) - Persistent Firecracker VMs with exec sessions and checkpoint/restore capabilities.
- [Cognitora](https://www.cognitora.dev/) - Firecracker microVMs with hardware-level isolation.
- [exe.dev](https://exe.dev/) - 2-second Ubuntu VMs for coding agents.
- [YepCode Run](https://yepcode.io/run) - Serverless JavaScript/Python execution with enterprise-grade sandboxing.
- [shellbox.dev](https://shellbox.dev/) - SSH-accessible Linux boxes.
- [Novita Sandbox](https://novita.ai/docs/guides/sandbox-agent-runtime-introduction) - Agent deployment framework with SDK decorators and one-click configuration.
- [BlueRock Agent Sandbox](https://www.bluerock.io/products/agent-sandbox) - Commercial sandbox with full MCP visibility and action-level tracing.
- [Sandbox as a Service](https://sandbox-as-a-service.com/) - Full cloud VMs rather than microVMs: 24-hour sessions with no subscription tier, public preview URLs that open no inbound port on the sandbox, and per-second billing. REST API and [MCP server](https://github.com/fstandhartinger/sandbox-as-a-service-mcp).
- [Tenki Sandbox](https://tenki.cloud/products/sandbox) - Hardware-isolated Linux VMs with warm-start sessions, snapshot/fork, and multi-language SDKs.
- [BoxCompute](https://boxcompute.ai) - Full Linux VMs on KubeVirt, hosted in Malaysia, with root access, an HTTP API, CLI and TypeScript/Python SDKs.
- [Lizard Sandboxes](https://lizard.build/sandboxes) - Managed sandboxes with a Firecracker microVM runtime, snapshots, live forks, and TypeScript/Python SDKs.
- [Runtime](https://withruntime.com) - Firecracker microVMs with pause and wake that keep memory and processes, snapshots and forks, and an MCP server. [SDK](https://github.com/withruntime/runtime).
- [OmniRun](https://omnirun.io) - Firecracker microVM sandboxes with 250ms boot, desktop GUI control, end-to-end encryption, and TypeScript/Python SDKs.
- [kosa8](https://kosa8.com) - MicroVM sandboxes with their own kernel, a host-enforced egress allowlist, API keys injected by a host-side broker, and a tamper-evident audit log; on kosa8 Cloud, your own hosts, or a local Mac, Linux or Windows machine.
- [Buddy Sandboxes](https://buddy.works/docs/sandboxes/introduction) - Persistent Ubuntu VMs for coding agents with sudo, Docker inside, snapshots, public endpoints and no default timeout; Claude Code preinstalled. [SDK](https://github.com/buddy/sandbox-sdk).

## Self-hosted / Open Source

- [AIO Sandbox](https://github.com/agent-infra/sandbox) - All-in-one container with browser, terminal, VS Code, Jupyter, and MCP.
- [Sandboxer](https://github.com/ammmir/sandboxer) - Forkable server for LLMs and agents.
- [Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) - Kubernetes APIs with pluggable isolation backends (gVisor/Kata) for secure agent workloads at scale.
- [tiny](https://github.com/tiny-systems/tiny) - Runs the real Claude Code and Codex CLIs as pods on your own Kubernetes, with no git or cloud credentials in the pod, a hostname egress allow-list, and human-gated actions.
- [Arrakis](https://github.com/abshkbh/arrakis) - MicroVM isolation with snapshots and backtracking.
- [BunkerVM](https://github.com/ashishgituser/bunkervm) - Firecracker microVMs that record each command, rewind to any step, and compare agent runs.
- [Bouvet](https://github.com/vrn21/bouvet) - Rust-based sandbox.
- [Microsandbox](https://github.com/zerocore-ai/microsandbox) - Self-hosted with VM-level isolation and under 200ms boot times.
- [SandboxAI](https://github.com/substratusai/sandboxai) - Multi-cloud infrastructure for AI-generated code.
- [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) - Self-hosted agent runtime with per-session Docker and Kubernetes sandboxes, MCP tool permissions, approvals, and audit/replay.
- [Daytona](https://www.daytona.io/docs/en/sandboxes/) - Open-source infrastructure with SDK/CLI.
- [Fence](https://github.com/Use-Tusk/fence) - Lightweight CLI sandbox with network and filesystem restrictions using OS-native tools.
- [Landrun](https://github.com/Zouuup/landrun) - Landlock-based sandboxing without root.
- [cplt](https://github.com/navikt/cplt) - Seatbelt and Landlock sandbox for coding agents, with policy committed to the repository.
- [nono](https://huggingface.co/blog/lukehinds/nono-agent-sandbox) - Capability-based shell using kernel-level security primitives.
- [yolo-cage](https://github.com/borenstein/yolo-cage) - Anti-exfiltration sandbox.
- [Yolobox](https://github.com/finbarr/yolobox) - Docker containers protecting home directory.
- [Flintlock](https://github.com/liquidmetal-dev/flintlock) - MicroVM lifecycle management backed by containerd for building higher-level solutions.
- [Capsule](https://github.com/bots-garden/capsule) - WASM runners.
- [Enclave](https://github.com/agentfront/enclave) - JavaScript sandbox preventing code injection and prototype pollution.
- [Rivet Agents](https://github.com/rivet-dev/agents) - Universal API for Claude Code, Codex, OpenCode, and Amp.
- [pctx](https://github.com/portofcontext/pctx) - Execution layer with type-checked Deno sandboxes.
- [pctx-sandbox](https://github.com/portofcontext/pctx-py-sandbox) - Python decorator for untrusted code.
- [AgentFence](https://github.com/agentfence/agentfence) - Security testing platform for prompt injection and secret leakage vulnerabilities.
- [OpenServ](https://github.com/openserv-labs/sdk) - TypeScript framework for autonomous agents.
- [AgentBox](https://github.com/madarco/agentbox) - Run coding agents (Claude Code, Codex, OpenCode) in parallel sandboxed VMs — local Docker (default), self-hosted, or cloud (Hetzner, Daytona, Vercel, E2B, DigitalOcean). Sub-1s checkpoints, per-box browser/VS Code/shells, git credentials kept on the host.
- [AEGIS](https://github.com/100monkeys-ai/aegis-orchestrator) - Self-hosted orchestrator that runs autonomous agents in isolated, policy-enforced runtimes (Firecracker, Podman or Docker) with deny-by-default policy. AGPL-3.0, pre-alpha.
- [SIwithin](https://github.com/metahumansworld/SIwithin) - Runs Claude Code unattended inside a per-run macOS sandbox-exec profile (home folder refused whole), under a true-dollar budget enforced three times, with a sha256 receipt per run.
- [Mudroom](https://github.com/Kernel-Hunter/mudroom) - macOS app and CLI that runs coding agents in Linux micro-VMs (Apple container) on a copy-on-write clone of the project, behind a network allowlist proxy, with per-hunk diff review before changes are applied.
- [bashkit4j](https://github.com/tersePrompts/bashkit4j) - In-JVM sandboxed bash: 160+ reimplemented commands on an in-memory VFS, opt-in allowlisted host mounts, zero OS processes — no containers, no VMs (Java 17+).
- [Sandswap](https://github.com/ChaoyiHuang/sandswap) - Sandswap redefines the microVM by decoupling compute from disk: a microVM acts as pure compute(only the kernel and PID 1 warden), while the agent's rootfs (SandFS) is simply a directory(local or distributed). SandFS is dynamically mounted into the microVM to execute commands with ultra-low latency—~2.3 ms cold and ~0.96 ms warm. Ideally,a single microVM can be reused up to 183 times per second across different AI agents.

## Others

- [Agents.one Playground](https://agents.one/playground) - Upload Python agents and share public playground links for zero-install testing.
- [AgentSandboxes](https://agentsandboxes.fyi) - Index of cloud sandbox providers with source-linked specs, prices and a REST API.
- [AI Agent Sandbox](https://agentsandbox.net/) - Run agents in-browser with Pyodide.
- [Browser Use Sandboxes](https://docs.browser-use.com/customize/sandbox/quickstart) - Production browser automation.
- [Cloudbrowser](https://cloudbrowser.tv/) - Hosted Chrome workspaces for agents, with browser-scoped CDP access, Live View, and saved profiles that survive pause and resume.
- [ComputeSDK](https://www.computesdk.com/) - Universal API across multiple cloud providers with automatic provider detection.
- [Sandcovery](https://www.sandcovery.com/) - One API for every sandbox provider, routed by :cheapest, :fastest, or :most-reliable.
- [VibeKit](https://docs.vibekit.sh/) - SDK supporting E2B, Daytona, Modal, and other providers.
- [ViteHub](https://vitehub.dev/docs/agents/sandboxes) - TypeScript sandbox runtime with Cloudflare and Vercel adapters.

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.
