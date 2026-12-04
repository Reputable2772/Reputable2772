# Chiranthan Bharadwaj R

Infrastructure, DevOps & Linux Systems Engineering — building declarative multi-host NixOS environments, rootless container automation, AWS cloud architectures, and reproducible CI/CD pipelines.

---

## Upstream Open Source (`NixOS/nixpkgs`)

6 merged upstream pull requests across package initialization, automated update scripts, and NixOS module fixes:

- **Redact** *(Maintainer)*: Initial packaging at `0.18.0` ([NixOS/nixpkgs#350479](https://github.com/NixOS/nixpkgs/pull/350479)) and `0.21.18` update + `passthru.updateScript` fix ([NixOS/nixpkgs#507657](https://github.com/NixOS/nixpkgs/pull/507657))
- **Gaia Sky** *(Maintainer)*: Initial packaging at `3.7.1` ([NixOS/nixpkgs#390356](https://github.com/NixOS/nixpkgs/pull/390356))
- **Hyprland NixOS Module**: Fixed `PATH` ordering for `systemd` user services in `nixos/hyprland` ([NixOS/nixpkgs#320737](https://github.com/NixOS/nixpkgs/pull/320737))
- **Package Updates**: `quicktemplate` `1.7.0 -> 1.8.0` ([NixOS/nixpkgs#390346](https://github.com/NixOS/nixpkgs/pull/390346)) and `keet` `2.2.0 -> 2.4.1` ([NixOS/nixpkgs#390339](https://github.com/NixOS/nixpkgs/pull/390339))

---

## Featured Systems & Cloud Projects

### 1. [Multi-Host NixOS Infrastructure & GitOps Pipeline](https://github.com/Reputable2772/NixOS)
Declarative `flake-parts` infrastructure managing 3 NixOS hosts (`lenovo-laptop`, `hp-laptop`, `astra-1`) plus a custom rescue ISO:
- **Custom `programs.quadlets` Compiler**: Translates Nix declarations into rootless Podman `.container`, `.network`, `.volume`, and `.build` `systemd` user units with automated `mkdir`, secret dependencies, and image pushing to `ghcr.io`.
- **Cross-Host WireGuard & Rootless DNS**: Injects container and host rootless-netns routing via `nsenter` and `podman unshare --rootless-netns` (compatible with distroless images) for services including Caddy, CrowdSec, n8n, and local LLM endpoints.
- **CI/CD & GitOps Acceleration (`45m -> <10m`, `77.8%` reduction)**: Multi-arch (`x86_64-linux` + `aarch64-linux`) GitHub Actions with **Lix**, **Magic Nix Cache**, **Cachix**, `nix store diff-closures` + **Vulnix** CVE closure audits on PRs, automated weekly `flake.lock` + `nvfetcher` PRs, and async rollouts via `cachix deploy activate`.

### 2. [AWS Cloud-Native Platform (`todo-app`)](https://github.com/Reputable2772/todo-app)
Containerized TypeScript/Express backend and serverless cloud experiments built around production AWS networking and CI/CD:
- **ECS Fargate + Aurora**: Stateless containers in Amazon ECR deployed to **ECS Fargate** behind an **Application Load Balancer** and **Cloudflare DNS**, backed by **Amazon Aurora MySQL**, Secrets Manager, and **AWS CodePipeline / CodeBuild**.
- **Serverless & IaC Foundations**: AWS Lambda, API Gateway, DynamoDB, SNS, and Terraform flake workflows.

### 3. [Nixpkgs Patch Metadata Extractor (`patch-info-extraction`)](https://github.com/Reputable2772/patch-info-extraction)
Rust (`clap`, `serde`, `tree-sitter-nix`) + Nix Flake CLI that evaluates `NixOS/nixpkgs` patch attributes (`patches`, `cargoPatches`, `prePatch`, `postPatch`, `patchPhase`), realizes patch derivations in batches via `nix-build`, and emits structured JSON metadata (`nix/patches.json`).

### 4. Self-Hosted AI Pipelines & Network Diagnostics
- **Local Batch Inference Pipeline**: `FreshRSS` + `n8n` + `Ollama` processing `500+` articles/day in `25`-article batches across local/server compute.
- **TR-069 / CWMP Packet Investigation**: Controlled **Wireshark** packet-capture analysis examining DNS behavior and ISP CPE-to-ACS provisioning trust boundaries.

---

## Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Linux & Declarative Infra** | NixOS, Nix Flakes, `flake-parts`, Home Manager, systemd, rootless Podman, Quadlets, WireGuard, Caddy, `agenix` / `secretspec`, Lanzaboote (Secure Boot) |
| **Cloud & CI/CD** | AWS (ECS Fargate, ECR, ALB, VPC, Aurora MySQL, Lambda, API Gateway, DynamoDB, SNS, IAM, CodePipeline, CodeBuild), GitHub Actions, Lix, Cachix, Vulnix, Terraform |
| **Languages & Tooling** | Nix, Rust (`serde`, `tree-sitter`), Python, TypeScript, JavaScript, Bash, C, C++, PostgreSQL, Wireshark |

---

## GitHub Stats

<div align="center">
  <img src="./profile/stats.svg" alt="GitHub Stats" width="48%" />
  <img src="./profile/top-langs.svg" alt="Top Languages" width="48%" />
</div>

## Connect

- **GitHub**: [github.com/Reputable2772](https://github.com/Reputable2772/)
- **LinkedIn**: [linkedin.com/in/chiranthan-bharadwaj-r-0b8361335](https://www.linkedin.com/in/chiranthan-bharadwaj-r-0b8361335/)
