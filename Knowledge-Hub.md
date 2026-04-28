<!-- [NET] MiOS Artifact | Proprietor: MiOS-DEV | https://github.com/Kabuki94/MiOS-bootstrap -->
# [MEM] MiOS Unified Knowledge Hub

```json:knowledge
{
  "summary": "Centralized index for all MiOS knowledge, context, and memories.",
  "logic_type": "index",
  "rag_compatible": true,
  "last_sync": "2026-04-28 21:52:34 UTC"
}
```

##  Overview
This hub provides a navigable map of the MiOS ecosystem, compacting research, memories, and engineering patterns into a unified structure.

> **AI AGENT HINT:** Use this page to discover deep context paths. Structured JSON context is available at `/usr/share/mios/knowledge/mios-knowledge-graph.json`.

---

## [SEED] Knowledge Categories

### [BLOCK] Core Foundation
*Architectural laws and fundamental blueprints.*

- [[NET] MiOS](specs/core/2026-04-26-Artifact-COR-003-Manifest)
- [[BUILD] MiOS Strategic Blueprint](specs/core/2026-04-26-Artifact-COR-001-Blueprint)
- [[NET] MiOS](specs/core/2026-04-26-Artifact-COR-004-Operations)
- [Linux-Native Memory Standards](specs/core/2026-04-27-Artifact-COR-006-Linux-Native-Memory-Standards)
- [[NET] MiOS](specs/core/2026-04-26-Artifact-COR-002-Infrastructure)
- [[NET] MiOS  AI-Native Architectural Patterns](specs/core/2026-04-27-Artifact-COR-005-AI-Native-Patterns)

### [TOOL] Engineering Patterns
*Implementation details and technical standards.*

- [[PKG] MiOS Package Manifest](usr/share/mios/PACKAGES)
- [[NET] MiOS](specs/engineering/2026-04-27-Artifact-ENG-004-AI-Tool-Interface)
- [[LOG] MiOS Scripts Index](specs/engineering/2026-04-26-Artifact-ENG-002-Scripts-Index)
- [[NET] MiOS](specs/engineering/2026-04-26-Artifact-ENG-004-Testing)
- [[TECH] MiOS Technology & Architectural Patterns](specs/engineering/2026-04-27-Artifact-ENG-005-Technology-Patterns)
- [[NET] MiOS](specs/engineering/2026-04-26-Artifact-ENG-003-Self-Build)
- [ENG-008: User-Space Separation and XDG Compliance](specs/engineering/2026-04-27-Artifact-ENG-008-UserSpace-Separation)
- [Linux Filesystem Hierarchy Standard (FHS) Compliance Audit](specs/engineering/2026-04-27-Artifact-ENG-006-FHS-Compliance-Audit)
- [[NET] MiOS](specs/engineering/2026-04-26-Artifact-ENG-002-Security)
- [MiOS Bootstrap Repository Integration](specs/engineering/2026-04-27-Artifact-ENG-007-Bootstrap-Integration)

### [LOG] Historical Context
*Journals, changelogs, and decision records.*

- [[NET] MiOS](specs/changelogs/2026-04-26-Artifact-CHL-003-v0.1.1)
- [[NET] MiOS](specs/audit/2026-04-26-Artifact-ADT-002-Research-April2026)
- [[NET] MiOS](specs/audit/2026-04-26-Artifact-ADT-001-Next-Research)
- [[MEM] MiOS Cognitive Journal (Episodic Memory)](specs/memory/2026-04-26-Artifact-MEM-001-Journal)
- [[NET] MiOS](specs/memory/2026-04-26-Artifact-MEM-003-Research-Strategy)
- [[NET] MiOS](specs/memory/2026-04-26-Artifact-MEM-002-Research-Plan)
- [[NET] MiOS](specs/memory/2026-04-26-Artifact-MEM-004-Work-Plan)

###  Automation Logic
*Build scripts and deployment orchestration.*

- [Cephadm runs ALL server daemons as Podman containers.](automation/13-ceph-k3s.sh)
- [Bootc kargs.d validator](automation/validate-kargs.py)
- [Helper for tar overlay](automation/08-system-overlay.sh)
- [Handles validation, security policies, systemd defaults, and cleanup.](automation/99-finalize.sh)
- [Handles User, PAM, Hostname, Services, Security, and Firewall.](automation/20-system.sh)
- [Lockdown fapolicyd if it exists](automation/37-security-fs.sh)
- [Handles MOK keys, Secure Boot enrollment, and final bootloader config.](automation/98-boot-config.sh)
- [manifest.json](automation/manifest.json)
- [Executes all numbered scripts with integrated smoke testing](automation/build.sh)
- [Handles GPU drivers, Virtualization, Containers, and specialized hardware.](automation/30-hardware.sh)
- [>](automation/mios-build-builder.ps1)
- [Handles Repository configuration (F44, Terra, COPRs) and Kernel extras.](automation/01-system-base.sh)
- [v0.1.3 fix:](automation/53-bake-lookingglass-client.sh)
- [kernel shipped in the base image, sign it with the ublue MOK, and bake the](automation/52-bake-kvmfr.sh)
- [STRATEGY: ucore has ZERO GNOME packages. We install exactly what we need.](automation/10-desktop.sh)
- [Unified menu and interactive UI components for MiOS.](automation/lib/menu.sh)
- [Shared helpers for MiOS build scripts.](automation/lib/common.sh)
- [No ANSI colors, no Unicode. Maximum compatibility for all environments.](automation/lib/progress.sh)
- [MiOS v0.1.3  Package extraction library](automation/lib/packages.sh)

### [OK] Validation & Evals
*Health checks and smoke tests.*

- [MiOS CI Smoke Test](evals/smoke-test.sh)
- [manifest.json](evals/manifest.json)
- [Analyzes QEMU serial console output for boot health indicators.](evals/smoke-check.sh)
- [MiOS: QEMU Boot Validation](evals/qemu-boot-check.sh)
- [MiOS v0.1.3  Ephemeral QEMU boot test](evals/bcvk-wrapper.sh)

### [RES] Research & Status
*Upstream analysis and upcoming features.*

- [[NET] MiOS](specs/knowledge/research/2026-04-27-Artifact-KBX-025-FOSS-AI-Deep-Dive)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-106-WSL2-DEPLOYMENT)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-109-cpu-isolator-script-improvements)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-107-cpu-isolation-optimization-notes)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-102-looking-glass-integration)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-103-vfio-toolkit-readme)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-110-mios-full-script-readme)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-108-cpu-isolation-preset-corrections)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-101-cpu-isolation-guide)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-105-WINDOWS-BUILD-WORKFLOW)
- [[NET] MiOS](specs/knowledge/guides/2026-04-26-Artifact-KBX-104-vm-cpu-pin-manager-readme)

---

##  FOSS AI Native Discovery
MiOS is designed for native parsing by local FOSS AI APIs.

### Parsing Instructions
1. **Context Ingestion**: Local LLMs should prioritize `usr/share/mios/knowledge/mios-knowledge-graph.json`.
2. **Episodic Memory**: The human-readable journal is at `specs/memory/journal.md`, backed by the JSONL stream at `var/lib/mios/memory/journal/v1.jsonl`.
3. **Artifact Mapping**: All build-time artifacts and repository snapshots are mapped to standard Linux paths in `/var/lib/mios/`.

### Supported APIs
- **Ollama**: Native JSON/Markdown ingestion.
- **llama.cpp**: High-fidelity RAG via structured manifests.
- **LocalAI**: OpenAI-compatible endpoint for unified tool use.

---
###  Legal & Source Reference
- **Copyright:** (c) 2026 MiOS-DEV
- **Status:** Personal Property / Private Infrastructure
- **Project Repository:** [Kabuki94/MiOS-bootstrap](https://github.com/Kabuki94/MiOS-bootstrap)
---
<!--  MiOS Proprietary Artifact | Copyright (c) 2026 MiOS-DEV -->
