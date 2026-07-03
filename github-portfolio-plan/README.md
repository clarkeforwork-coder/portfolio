# Clarke GitHub Portfolio Plan

> A personal GitHub portfolio structure for Cloud Native, Platform Engineering, AI Engineering, and Java Backend development.

This repository is designed as the central entry point of your GitHub profile. It organizes your repositories into clear categories so visitors can quickly understand your technical direction, engineering depth, and featured work.

## Positioning

**Cloud Native | Platform Engineering | AI Engineering | Java Backend**

I build maintainable backend systems, scalable cloud-native platforms, and practical AI-powered applications.

## Repository Categories

| Category | Purpose | Example |
|---|---|---|
| `portfolio` | Personal landing page and GitHub homepage | `portfolio` |
| `projects` | Complete products or portfolio-grade systems | `project-ai-platform` |
| `templates` | Reusable project skeletons | `template-clean-architecture` |
| `starters` | Reusable libraries or Spring Boot starters | `starter-observability` |
| `samples` | Focused examples for one feature or technology | `sample-kafka` |
| `labs` | Experiments, POCs, and learning trials | `lab-istio` |
| `platform` | Your own reusable engineering platform ecosystem | `clarke-platform-core` |
| `infrastructure` | Terraform, Helm, Docker, IaC modules | `terraform-gcp` |
| `tools` | CLI tools, generators, helpers | `tool-codegen` |
| `knowledge` | Technical notes and engineering wiki | `knowledge-kubernetes` |
| `roadmaps` | Learning roadmaps and skill maps | `roadmap-platform-engineering` |
| `docs` | Engineering guides and standards | `engineering-guide` |
| `awesome` | Curated resource lists | `awesome-cloud-native` |

## Recommended Pinned Repositories

1. `portfolio`
2. `project-cloud-platform`
3. `project-ai-platform`
4. `template-clean-architecture`
5. `template-cloud-native`
6. `knowledge-system-design`

## Naming Rules

Use clear prefixes:

```text
template-xxx
starter-xxx
sample-xxx
lab-xxx
project-xxx
knowledge-xxx
roadmap-xxx
tool-xxx
```

Avoid vague names:

```text
Demo
Test
Practice
NewProject
Cloud2
FinalVersion
```

Future-you deserves mercy. A rare concept in software.

## Repository Evolution

```text
Lab → Sample → Template → Project
```

- **Lab**: quick experiment
- **Sample**: cleaned-up example
- **Template**: reusable project skeleton
- **Project**: complete portfolio-grade system

## Suggested First Build Order

> 精簡版，Java 教育訓練軌道優先。詳細階段與 Definition of Done
> 見 [`docs/build-roadmap.md`](docs/build-roadmap.md)。

1. `portfolio`（獨立入口 repo；同名 repo 已有現成頁面，不動它）
2. `knowledge-java` + `template-clean-architecture`（Java 教育訓練軌道）
3. 課程配套 samples（`sample-jpa`、`sample-jwt`、`sample-testing`，教到才建）
4. `sample-kafka` / `sample-rag`
5. `project-ai-platform`
6. `knowledge-system-design` + `terraform-gcp`

## Folder Guide

See:

- [`docs/repo-map.md`](docs/repo-map.md)
- [`docs/naming-rules.md`](docs/naming-rules.md)
- [`docs/build-roadmap.md`](docs/build-roadmap.md)
- [`templates/repo-readme-template.md`](templates/repo-readme-template.md)
