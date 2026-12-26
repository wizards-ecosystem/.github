<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../brand/ecosystem/ecosystem-logo-dark.png">
    <img src="../brand/ecosystem/ecosystem-logo.png" alt="The Wizard's Ecosystem" width="420">
  </picture>
</h1>

**What would computing look like if we could design the entire relationship between humans,
intelligence, software and hardware from the beginning?**

The Wizard's Ecosystem is where **[Isaac Limb](https://isaaclimb.com/)**
(**[limbwizard](https://github.com/limbwizard)**) works on that question: a programming
language, a kernel and a set of local tools.

```mermaid
flowchart LR
    You[You]
    subgraph Frontier[Frontier projects]
        Wizzy[Wizzy, a language]
        Bedrock[Bedrock, a kernel]
    end
    subgraph Tools[Tools that install alone]
        Lyre[Lyre]
        Brush[Brush]
        Pick[Pick]
        Familiar[Familiar]
    end
    subgraph Optional[Private projects]
        Helm[Helm]
        Realm[Realm]
    end
    You --> Frontier
    You --> Tools
    You --> Optional
    Realm -->|desktop programs written in| Wizzy
```

## Frontier projects

Each stands on its own.

| Project | What it is | Start |
| --- | --- | --- |
| [**Wizzy**](https://github.com/wizards-ecosystem/wizards-ink), from The Wizard's Ink | A statically typed language whose compiler checks effects, resources, authority and structured concurrency, and compiles whole programs to native code. | [wizzylang.org](https://wizzylang.org) / [README](https://github.com/wizards-ecosystem/wizards-ink#readme) |
| [**The Wizard's Bedrock**](https://github.com/wizards-ecosystem/wizards-bedrock) | A capability-based Rust kernel for x86_64 and UEFI. Programs reach kernel objects only through capability handles, and a whole running workload is one object. | [README](https://github.com/wizards-ecosystem/wizards-bedrock#readme) / [releases](https://github.com/wizards-ecosystem/wizards-bedrock/releases) |

## Tools you can install

| Project | What it does | Get it |
| --- | --- | --- |
| [**The Wizard's Lyre**](https://github.com/wizards-ecosystem/wizards-lyre) | A local music studio on ACE-Step 1.5. Edit a composition plan, compare immutable takes and export audio with provenance. | [Latest release](https://github.com/wizards-ecosystem/wizards-lyre/releases/latest) / [install](https://github.com/wizards-ecosystem/wizards-lyre/blob/main/docs/INSTALLATION.md) |
| [**The Wizard's Brush**](https://github.com/wizards-ecosystem/wizards-brush) | A local image and video studio built for AI agents over MCP, with a web studio, layered canvases and an asset library. | [Latest release](https://github.com/wizards-ecosystem/wizards-brush/releases/latest) / [install](https://github.com/wizards-ecosystem/wizards-brush/blob/main/docs/getting-started.md) |
| [**The Wizard's Pick**](https://github.com/wizards-ecosystem/wizards-pick) | A terminal assistant for authorized security testing. By default it proposes commands and you run them. | [PyPI](https://pypi.org/project/wizards-pick/) / [README](https://github.com/wizards-ecosystem/wizards-pick#readme) |
| [**The Wizard's Familiar**](https://github.com/wizards-ecosystem/wizards-familiar) | A local coding agent for small changes, in one standard-library Python file. | [Latest release](https://github.com/wizards-ecosystem/wizards-familiar/releases/latest) / [README](https://github.com/wizards-ecosystem/wizards-familiar#readme) |

You can use each tool directly. Lyre and Brush also work from an assistant over HTTP or
MCP. Pick and Familiar talk to a model server you run. No tool here needs another one.

Lyre and Brush run on Linux or WSL2 with an NVIDIA GPU with 16 GB of VRAM. Their remote
GPU lanes send job inputs to the worker you configure. Pick and
Familiar can run shell commands with your permissions, and Familiar does not ask first, so
read their security guides before use: [Pick](https://github.com/wizards-ecosystem/wizards-pick/blob/main/SECURITY.md),
[Familiar](https://github.com/wizards-ecosystem/wizards-familiar/blob/main/SECURITY.md).

## Private projects

| Project | What it is |
| --- | --- |
| **Wizards Helm** | A visual interface for managing the AI coding sessions you run. |
| **The Wizard's Realm** | A Linux distribution based on CachyOS and Hyprland, with its bar, launcher, settings app and installer written in Wizzy. |
