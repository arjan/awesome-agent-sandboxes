# Agent sandboxes compared

Checked 29 December 2026 against each project's docs, repository or pricing page. It covers a selection of entries from [the list](README.md): a judgment call, not a ranking. AgentSpaces is made by the list maintainer. Prices and features change, so corrections by pull request are welcome.

"Not confirmed" means it was not found on the pages read, not that it does not exist. "Closed" means no published source for the platform was found.

## What you're getting

A judgment call from the docs. No type is better than another: each is for a different buyer.

| Type | What you get | Who buys it |
|---|---|---|
| 🧱 Building block | Isolation you wire up yourself | Infrastructure people |
| 📦 Sandbox service | An API or SDK that runs code for you | Developers building agent products |
| 💻 Agent computer | A persistent machine that keeps state between sessions | Developers running their own agents |
| 🏢 Team platform | Agents or apps, with people, access and automation | Teams and companies |

## Isolation rating

A rough guide to how strong the wall around the code is by design. It is not a security audit: configuration, egress rules and credentials matter as much.

| Rating | Meaning |
|---|---|
| 🔒🔒🔒 | Own kernel: a VM or microVM |
| 🔒🔒 | A separate layer without its own virtual machine: gVisor or WebAssembly |
| 🔒 | Shares the host kernel: container or OS-level sandbox |

## Hosted services

| Sandbox | Built for | Isolation | Where it runs | Source | Free tier |
|---|---|---|---|---|---|
| 🧱 [Riza](https://docs.riza.io/introduction) | Developers running short model-written snippets | 🔒🔒<br>WebAssembly | Cloud or self-host | Closed | [100,000 requests per month](https://riza.io/pricing) |
| 📦 [Blaxel](https://docs.blaxel.ai/Sandboxes/Overview) | Developers building agent products | 🔒🔒🔒<br>microVM | Cloud | Closed | [Up to $200 credit](https://blaxel.ai/pricing) |
| 📦 [Cloudflare Sandbox](https://developers.cloudflare.com/sandbox/) | Developers building on Cloudflare Workers | 🔒🔒🔒<br>microVM | Cloud | Closed | [No, needs Workers Paid](https://developers.cloudflare.com/sandbox/) |
| 📦 [Daytona](https://www.daytona.io/docs/en/sandboxes/) | Developers building agent products | 🔒<br>**container by default** (🔒🔒🔒 VM optional) | Cloud, or your machines under their control plane | Closed since June 2026; [old repo](https://github.com/daytonaio/daytona) unmaintained | [$100 for adding a card + $100 for verifying email](https://www.daytona.io/pricing) |
| 📦 [Deno Sandbox](https://docs.deno.com/sandbox/) | Developers running untrusted code | 🔒🔒🔒<br>Linux microVM | Cloud | Closed | [Not confirmed for sandboxes](https://deno.com/deploy/pricing) |
| 📦 [Depot](https://depot.dev/docs/sandboxes/overview) | Teams already using it for CI and builds | 🔒🔒🔒<br>Linux microVM | Cloud | Closed | [7-day trial](https://depot.dev/pricing) |
| 📦 [E2B](https://e2b.dev/docs) | Developers building agent products | 🔒🔒🔒<br>Firecracker microVM | Cloud, your cloud, or [self-host](https://github.com/e2b-dev/infra/blob/main/self-host.md) | Apache-2.0 | [$100 one-time credit](https://e2b.dev/pricing) |
| 📦 [Freestyle](https://www.freestyle.sh/) | Platforms that need many forkable VMs | 🔒🔒🔒<br>Full Linux VM | Cloud | Closed | [Free plan, 10 concurrent VMs](https://www.freestyle.sh/pricing) |
| 📦 [Modal](https://modal.com/docs/guide/sandboxes) | AI and ML engineers | 🔒🔒 or 🔒🔒🔒<br>gVisor or microVM | Cloud | Closed | [$30 credit per month](https://modal.com/pricing) |
| 📦 [Morph Cloud](https://cloud.morph.so/docs/documentation/overview) | Developers who branch and snapshot VMs | 🔒🔒🔒<br>VM | Cloud | Closed | [$0 plan, no included credit](https://cloud.morph.so/web/subscribe) |
| 📦 [Northflank](https://northflank.com/product/sandboxes) | Teams wanting it in their own cloud | 🔒🔒 or 🔒🔒🔒<br>microVM (Cloud Hypervisor) or gVisor | Cloud or your cloud | Closed | [Free plan, card required](https://northflank.com/pricing) |
| 📦 [Vercel Sandbox](https://vercel.com/docs/sandbox) | Developers building on Vercel | 🔒🔒🔒<br>Firecracker microVM | Cloud | Closed | [5 CPU-hours per month on Hobby](https://vercel.com/docs/sandbox/pricing) |
| 💻 [exe.dev](https://exe.dev/docs/what-is-exe) | Individual developers and small teams | 🔒🔒🔒<br>VM | Cloud | Closed | [7-day trial, from $15/month](https://exe.dev/pricing) |
| 💻 [Sprites](https://docs.sprites.dev/) | Developers who want an agent to keep its machine | 🔒🔒🔒<br>microVM | Cloud | Closed | [$5 usage per month, card required](https://fly.io/pricing/) |
| 🏢 [AgentSpaces](https://docs.agent-spaces.eu/) | People shipping apps with AI in a company | 🔒🔒🔒<br>Firecracker microVM | Cloud (EU) | Closed | [2-week trial, then from €50/month](https://agent-spaces.eu/pricing) |

## Open source and source-available (run it yourself)

| Sandbox | Built for | Isolation | Runs on | License |
|---|---|---|---|---|
| 🧱 [BoxLite](https://github.com/boxlite-ai/boxlite) | Developers embedding isolation in an app | 🔒🔒🔒<br>microVM (KVM / Hypervisor.framework) | Embedded in your app | Apache-2.0 |
| 🧱 [Fence](https://github.com/fencesandbox/fence) | Developers confining a local agent | 🔒<br>OS sandbox (bubblewrap / Seatbelt) | Linux, macOS | Apache-2.0 |
| 🧱 [Flintlock](https://github.com/liquidmetal-dev/flintlock) | Infrastructure teams | 🔒🔒🔒<br>microVM (Firecracker / Cloud Hypervisor) | Your hosts | MPL-2.0 |
| 🧱 [Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) | Platform teams on Kubernetes | 🔒🔒 or 🔒🔒🔒<br>gVisor or Kata, your choice | Kubernetes | Apache-2.0 |
| 🧱 [Landrun](https://github.com/Zouuup/landrun) | Linux users confining one command | 🔒<br>Linux Landlock | Linux | MIT |
| 🧱 [Microsandbox](https://github.com/superradcompany/microsandbox) | Developers running untrusted code locally | 🔒🔒🔒<br>microVM | Your machine | Apache-2.0 |
| 🧱 [nono](https://github.com/nolabs-ai/nono) | Developers confining a local agent | 🔒<br>OS sandbox (Landlock / Seatbelt) | Your machine, CI, Kubernetes | Apache-2.0 |
| 🧱 [virtax](https://github.com/boxd-sh/virtax) | Teams running their own sandbox fleet | 🔒🔒🔒<br>KVM microVM | Your servers | **Not open source**: noncommercial, with a small-company exception |
| 🧱 [wasmCloud](https://github.com/wasmCloud/wasmCloud) | Platform teams using WebAssembly | 🔒🔒<br>WebAssembly | Anywhere, incl. Kubernetes | Apache-2.0 |
| 🧱 [Yolobox](https://github.com/finbarr/yolobox) | Developers running a coding agent safely | 🔒<br>Container | Docker, Podman, Apple container | MIT |
| 📦 [AIO Sandbox](https://github.com/agent-infra/sandbox) | Developers wanting browser, shell and IDE in one box | 🔒<br>Docker container | Any Docker host | Apache-2.0 |
