# 👋 Hey

I'm a CS undergrad tinkering with Linux systems, declarative NixOS setups, and AWS infrastructure.

## Focus

- Declarative Linux configs & rootless containers (`NixOS`, `Podman` Quadlets, `systemd`)
- Packaging and module fixes upstream in `NixOS/nixpkgs`
- Containerized cloud deployments and CI/CD pipelines (`AWS`, `GitHub Actions`, `Cachix`)
- Self-hosted automation (`n8n`, `Ollama`, `WireGuard`)

## Projects & Contributions

- **[NixOS](https://github.com/Reputable2772/NixOS)** — My multi-host NixOS and Home Manager flake (`lenovo-laptop`, `hp-laptop`, `astra-1`), including a custom `programs.quadlets` module for rootless Podman `systemd` units, `WireGuard` container routing, and Lix/Cachix/Vulnix CI workflows.
- **[NixOS/nixpkgs](https://github.com/NixOS/nixpkgs/pulls?q=is%3Apr+author%3AReputable2772)** — maintaining `Redact`  and `Gaia Sky`
- **[patch-info-extraction](https://github.com/Reputable2772/patch-info-extraction)** — A Rust + Nix CLI I built to evaluate `nixpkgs` patch attributes, realize `fetchpatch` derivations, and extract patch metadata into JSON.
- **[todo-app](https://github.com/Reputable2772/todo-app)** — A TypeScript/Express learning project deployed on AWS (ECS Fargate, ALB, Aurora MySQL, ECR, CodePipeline/CodeBuild) to practice containerized cloud infrastructure.

## Tech Stack

- **Systems & Infra**: Nix / NixOS, Linux, Podman, Docker, systemd, WireGuard, Caddy
- **Cloud & CI/CD**: AWS (ECS Fargate, ECR, ALB, Aurora, Lambda, CodePipeline), GitHub Actions, Cachix, Terraform
- **Languages**: Nix, Python, TypeScript, JavaScript, Bash, Rust, C/C++

## Languages

<div align="center">
  <img src="./profile/top-langs.svg" alt="Top Languages" width="48%" />
</div>

---

> If it breaks, fix it. If it repeats, automate it.
