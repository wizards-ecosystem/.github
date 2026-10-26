<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../brand/ecosystem/ecosystem-logo-dark.png">
    <img src="../brand/ecosystem/ecosystem-logo.png" alt="The Wizard's Ecosystem" width="420">
  </picture>
</h1>

**Software that carries its own guarantees and runs on your machine.**

Independent software by **[Isaac Limb](https://isaaclimb.com/)**
(**[limbwizard](https://github.com/limbwizard)**): Rust systems, local-first creative
software, developer tools, and authorized security testing.

## Experimental public source

[**The Wizard's Bedrock**](https://github.com/wizards-ecosystem/wizards-bedrock) is
Isaac Limb's x86_64 UEFI kernel in Rust, with capability handles, an async ABI,
EEVDF scheduling, and read-only NVMe/FAT32 storage.
[**v0.1.0**](https://github.com/wizards-ecosystem/wizards-bedrock/releases/tag/v0.1.0)
is an immutable, experimental **source-only prerelease**. The repository and
contributions are public. It is not a qualified kernel distribution: no new
kernel image or VM appliance, complete userland, current hardware qualification,
production-readiness, stable ABI, or completed security-audit claim.
[Source and build instructions](https://github.com/wizards-ecosystem/wizards-bedrock#readme)
· [Contributing](https://github.com/wizards-ecosystem/wizards-bedrock/blob/main/CONTRIBUTING.md)

The four tools below have public releases with their own installation paths.

## Available now

| Project | What it does | Get it |
| --- | --- | --- |
| [**The Wizard's Lyre**](https://github.com/wizards-ecosystem/wizards-lyre) | An ACE-Step 1.5 music studio. Edit a composition plan, generate and compare immutable takes, and export audio with provenance. The HTTP API and MCP server use the same studio workflow. | [Latest release](https://github.com/wizards-ecosystem/wizards-lyre/releases/latest) |
| [**The Wizard's Brush**](https://github.com/wizards-ecosystem/wizards-brush) | An image and video studio with editing, layered canvases, durable queues, Variant Sets, a searchable library, and HTTP/MCP access. Local and operator-controlled remote GPUs have separate lanes. | [Latest release](https://github.com/wizards-ecosystem/wizards-brush/releases/latest) |
| [**The Wizard's Pick**](https://github.com/wizards-ecosystem/wizards-pick) | A terminal assistant for authorized security testing. Local inference is the default; SQLite retains sessions and reports. Manual mode proposes commands for the operator to run. | [PyPI](https://pypi.org/project/wizards-pick/) / [release notes](https://github.com/wizards-ecosystem/wizards-pick/releases/latest) |
| [**The Wizard's Familiar**](https://github.com/wizards-ecosystem/wizards-familiar) | A local coding agent in one standard-library Python file. Windows, Linux and macOS core, read-only Plan mode, in-memory compaction, and a separately provisioned local model server. | [Latest release](https://github.com/wizards-ecosystem/wizards-familiar/releases/latest) |

### Install and run

- **Lyre:** download a release archive with the built studio UI, verify `SHA256SUMS`,
  then follow the [installation guide](https://github.com/wizards-ecosystem/wizards-lyre/blob/main/docs/INSTALLATION.md).
- **Brush:** download the standalone archive and checksum, then run its installer.
  The [getting-started guide](https://github.com/wizards-ecosystem/wizards-brush/blob/main/docs/getting-started.md)
  covers models, updates and backups. Use the latest release for dependency security fixes.
- **Pick:** `python -m pip install wizards-pick` (Python 3.11+). Its
  [README](https://github.com/wizards-ecosystem/wizards-pick#readme) explains local model setup.
- **Familiar:** install the wheel from GitHub Releases, or run `python familiar.py`
  from source with Python 3.11+. Start a compatible local model server separately;
  the optional model launcher is macOS/Apple Silicon only.

Lyre and Brush support Linux x86-64 and Windows 11 through WSL2 with an NVIDIA GPU;
16 GB VRAM is their release-tested local baseline. Both offer opt-in remote GPU
execution. Choosing that lane sends its job inputs to the worker you configure.
Pick's bundled model setup targets Linux/WSL2. Familiar's Python core supports
Windows, Linux and macOS. Each README owns its exact hardware and trust boundary.

Pick and Familiar can run shell commands with the operator's permissions.
Their security guides explain execution modes and limits before use:
[Pick](https://github.com/wizards-ecosystem/wizards-pick/blob/main/SECURITY.md),
[Familiar](https://github.com/wizards-ecosystem/wizards-familiar/blob/main/SECURITY.md).

## In development

These projects remain private. Their descriptions are not installation offers.

| Project | Current state |
| --- | --- |
| **The Wizard's Ink** | Home of Wizzy, an experimental statically typed language that tracks effects, resources and authority. Private and pre-release; crates.io names at version 0.0.0 are reservations, not compiler releases. |
| **The Wizard's Realm** | The operating environment and shared Wizzy userland, with intended Bedrock and Linux backends. Documentation only; its compiler-readiness gate remains closed. |
| **The Wizard's Conclave** | A coding-agent orchestrator with a frozen TypeScript implementation and a browser board. Its Wizzy rebuild waits on its own language-readiness gate. |
| **The Wizard's Courier** | A durable job service specified for the studios. Specifications and conformance data exist; implementation waits on its language-readiness gate. |
| **The Wizard's Helm** | A working desktop operations wall for AI coding sessions and a persistent bot fleet, built with Tauri, TypeScript and Rust. Private; no public release. |
| **The Wizard's Herald** | A working job-application workspace that evaluates postings and prepares checked resume, cover-letter and interview drafts. Private; it never submits applications. |

Press and Charter are internal organization infrastructure. Press's offline release
composer is implemented; live delivery remains unqualified. Charter is specified,
with implementation gated on Wizzy M2 authority/packages/interop plus HTTP.

## How the projects connect

Bedrock owns the kernel; Realm owns the operating environment; Ink owns Wizzy.
The Bedrock and Realm names and artwork are approved in the
[branding cutover](../brand/bedrock-realm-transition.md).

Realm, the Conclave rebuild, and Courier each require a pinned language revision
and their own retained acceptance evidence. One project's progress does not open
another project's gate. Lyre and Brush keep their own queues until Courier exists.

The four public tools install independently of the kernel and private compiler/userland projects. Their release
notes record what shipped, how to update, what was verified and what remains limited.
Follow the latest-release links above for current versions and downloadable artifacts.
