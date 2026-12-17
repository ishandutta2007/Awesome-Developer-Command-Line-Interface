# 🚀 Awesome-Developer-Command-Line-Interface

![Awesome Developer CLI Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/CLI-Developer%20Tools-blue.svg?style=flat-square" alt="Developer CLI Tools" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🌐 Top Developer Command-Line Interface Ecosystem

**Curated List of SaaS/Cloud Platform CLIs & Open-Source GitHub Projects**  
*Focused on Cloud Infrastructure CLIs, Data & Lakehouse CLIs, Open-Source IaC Engines, Git/Kubernetes TUIs & Terminal Productivity*  
**Last updated: December 2026**

This repository tracks the best **SaaS/cloud platform CLIs** and **open-source command-line interface (CLI) tools** for **DevOps, Data Engineering, Cloud Infrastructure, and Software Development**. These developer CLIs and Terminal User Interfaces (TUIs) streamline cloud resource provisioning, data warehouse and lakehouse operations, declarative Infrastructure-as-Code (IaC), Git workflows, Kubernetes orchestration, event-stream management, and terminal productivity directly from the shell.

**Popular Examples:** Databricks CLI, Snowflake CLI, AWS CLI, Google Cloud CLI, Azure CLI, dbt CLI, Terraform CLI, GitHub CLI, Pulumi CLI, Confluent CLI, `fzf`, `lazygit`, `ripgrep`, `k9s`, and `duckdb`.

**Open-source emphasis:** Heavily expanded with top active GitHub projects for self-hosting, open-source Infrastructure-as-Code engines, data transformation CLIs, Kafka/streaming terminal tools, Git/Kubernetes TUIs, and modern Rust/Go shell utilities.

💡 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [☁️ SaaS/Hosted Platforms](#-saashosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## ☁️ SaaS/Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global cloud infrastructure, data platform, and developer tooling market—which underpins modern SaaS/cloud CLIs—exceeds **$300B+ in annual spending** (led by hyperscalers and data cloud providers). At the infrastructure layer, the market is **highly concentrated** (oligopolistic among AWS, Azure, and GCP), whereas the specialized developer tooling, IaC, and data-transformation CLI layer is **moderately fragmented**, with strong category leaders (Databricks, Snowflake, HashiCorp, dbt Labs) competing alongside nimble open-source alternatives.

| Platform | Description | Starting Price | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CLI](https://amazon.com)** | Unified command-line interface for scripting, automating, and managing Amazon Web Services across compute, storage, databases, IAM, and serverless infrastructure. | $0.0042/hr (EC2 `t4g.nano`) / $0.023/GB (S3) | 12-month free trial (750 hrs/mo EC2 `t2.micro`/`t3.micro`, 5 GB S3) + Always Free (1M Lambda requests/mo, 25 GB DynamoDB) | ~$105B+ annual revenue (AWS) |
| **[Azure CLI (`az`)](https://microsoft.com)** | Cross-platform command-line experience for connecting to Azure and executing administrative and deployment commands across Azure Resource Manager, AKS, and Synapse. | $0.0052/hr (B1ls VM) / $0.018/GB (Blob) | $200 credit for 30 days + 12 months free (750 hrs/mo B1s VM) + Always Free (1M Azure Functions/mo, 100k Cosmos DB RUs) | ~$80B+ annual cloud revenue (Azure) |
| **[Google Cloud CLI (`gcloud`)](https://google.com)** | Primary command-line toolset for creating and managing Google Cloud Platform resources including Compute Engine, GKE, BigQuery, Cloud Storage, and IAM policies. | $0.0067/hr (`e2-micro`) / $0.020/GB (Storage) | $300 credit for 90 days + Always Free (1 `e2-micro` VM/mo, 1 TB BigQuery queries/mo, 5 GB Cloud Storage) | ~$43B+ annual revenue (Google Cloud) |
| **[Databricks CLI](https://databricks.com)** | Official command-line interface for automating Databricks Lakehouse workspaces, Unity Catalog governance, clusters, jobs, DBFS storage, and Databricks Asset Bundles (DABs). | $0.07/DBU (Jobs Compute) | 14-day free trial (full platform) + Free Edition (1 serverless compute cluster, limited DBUs) | $62B valuation (~$3B+ ARR) |
| **[Snowflake CLI (`snow`)](https://snowflake.com)** | Developer-centric command-line tool for managing Snowflake SQL execution, Snowpark apps, Streamlit in Snowflake, Native Apps, and CI/CD database deployments. | $2.00/credit (Standard Edition) | 30-day free trial with $400 in free compute credits (no credit card required) | ~$3.6B+ annual revenue (~$55B market cap) |
| **[GitHub CLI (`gh`)](https://github.com)** | Official command-line workflow tool bringing pull requests, issues, GitHub Actions runs, gists, releases, and repository management directly into the terminal. | $4/user/month (Team plan) | Free forever: unlimited public/private repos, 2,000 GitHub Actions mins/mo, 500 MB Packages storage | ~$2B+ ARR (Microsoft subsidiary) |
| **[Terraform CLI (HashiCorp)](https://terraform.io)** | Industry-standard Infrastructure-as-Code (IaC) CLI for declaratively provisioning, previewing (`plan`), and applying cloud infrastructure across hundreds of providers. | $0.00014/hr per resource above 500 (HCP Terraform) | Free forever (HCP Terraform): up to 500 managed resources, unlimited users, 1 concurrent run | $6.4B acquisition by IBM (~$600M+ revenue) |
| **[Confluent CLI (`confluent`)](https://confluent.io)** | Command-line interface for managing Confluent Cloud and Confluent Platform Apache Kafka clusters, topics, Flink SQL workspaces, Schema Registry, and connectors. | $0.11/hr (Basic cluster) + $0.10/GB storage | 30-day free trial with $400 in free credits (no credit card required) | ~$960M+ annual revenue (~$8B+ market cap) |
| **[dbt Cloud CLI](https://getdbt.com)** | Command-line tool enabling analytics engineers to invoke dbt commands directly against their dbt Cloud development environment with secure credential management and cross-project mesh support. | $100/developer seat/month (Starter plan) | Free forever (Developer plan): 1 developer seat, 1 project, up to 3,000 successful model builds/month | $4.2B valuation |
| **[Pulumi CLI](https://pulumi.com)** | Modern Infrastructure-as-Code CLI allowing developers to provision and manage cloud resources using general-purpose programming languages like TypeScript, Python, Go, and C#. | $40/month (Essentials plan, 40 credits) | Free forever (Individual): 1 user, unlimited projects/stacks, 1 delivery pipeline, 500 workflow mins/month | ~$100M+ raised (~$300M+ valuation) |

## 🛠️ Open-Source GitHub Projects

- **[fzf](https://github.com/junegunn/fzf)** [![GitHub_Stars](https://img.shields.io/github/stars/junegunn/fzf?style=social&color=white)](https://github.com/junegunn/fzf/stargazers)  
  General-purpose command-line fuzzy finder written in Go for interactively filtering files, shell history, Git commits, cloud profiles, and Kubernetes pods.

- **[lazygit](https://github.com/jesseduffield/lazygit)** [![GitHub_Stars](https://img.shields.io/github/stars/jesseduffield/lazygit?style=social&color=white)](https://github.com/jesseduffield/lazygit/stargazers)  
  Intuitive Terminal User Interface (TUI) for Git written in Go enabling fast interactive staging, hunk selection, rebasing, conflict resolution, and branch management.

- **[act](https://github.com/nektos/act)** [![GitHub_Stars](https://img.shields.io/github/stars/nektos/act?style=social&color=white)](https://github.com/nektos/act/stargazers)  
  Run your GitHub Actions workflows locally using Docker for rapid CI/CD testing and feedback without pushing commits.

- **[ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep)** [![GitHub_Stars](https://img.shields.io/github/stars/BurntSushi/ripgrep?style=social&color=white)](https://github.com/BurntSushi/ripgrep/stargazers)  
  Blazing-fast recursive text search CLI written in Rust that respects `.gitignore` rules and searches massive codebases orders of magnitude faster than `grep`.

- **[LocalStack CLI](https://github.com/localstack/localstack)** [![GitHub_Stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers)  
  Open-source cloud service emulator providing a complete local AWS environment (S3, Lambda, DynamoDB, SQS, IAM) controllable via `awslocal` and standard IaC CLIs.

- **[bat](https://github.com/sharkdp/bat)** [![GitHub_Stars](https://img.shields.io/github/stars/sharkdp/bat?style=social&color=white)](https://github.com/sharkdp/bat/stargazers)  
  Modern Rust replacement for `cat` featuring syntax highlighting, Git integration, and automatic paging.

- **[Starship](https://github.com/starship/starship)** [![GitHub_Stars](https://img.shields.io/github/stars/starship/starship?style=social&color=white)](https://github.com/starship/starship/stargazers)  
  Minimal, ultra-fast, cross-shell prompt written in Rust displaying active Git branch, cloud profiles (AWS/GCP/Azure), Kubernetes context, and language runtimes.

- **[dive](https://github.com/wagoodman/dive)** [![GitHub_Stars](https://img.shields.io/github/stars/wagoodman/dive?style=social&color=white)](https://github.com/wagoodman/dive/stargazers)  
  Interactive terminal tool for exploring Docker images, inspecting layer contents, and discovering ways to shrink image size.

- **[lazydocker](https://github.com/jesseduffield/lazydocker)** [![GitHub_Stars](https://img.shields.io/github/stars/jesseduffield/lazydocker?style=social&color=white)](https://github.com/jesseduffield/lazydocker/stargazers)  
  Terminal User Interface (TUI) for Docker and Docker Compose allowing developers to monitor container metrics, tail logs, and restart services with single-key shortcuts.

- **[GitHub CLI (`gh`)](https://github.com/cli/cli)** [![GitHub_Stars](https://img.shields.io/github/stars/cli/cli?style=social&color=white)](https://github.com/cli/cli/stargazers)  
  Official open-source GitHub command-line tool for managing pull requests, issues, Actions runs, gists, and releases from the terminal.

- **[DuckDB CLI](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Zero-dependency, single-binary interactive analytical SQL shell capable of querying Parquet, CSV, JSON, Iceberg, and remote S3/GCS buckets directly from the terminal.

- **[zoxide](https://github.com/ajeetdsouza/zoxide)** [![GitHub_Stars](https://img.shields.io/github/stars/ajeetdsouza/zoxide?style=social&color=white)](https://github.com/ajeetdsouza/zoxide/stargazers)  
  Smarter `cd` command written in Rust that learns your most frequently used directories and lets you jump to them in a few keystrokes.

- **[just](https://github.com/casey/just)** [![GitHub_Stars](https://img.shields.io/github/stars/casey/just?style=social&color=white)](https://github.com/casey/just/stargazers)  
  Handy command runner written in Rust designed as a clean, modern alternative to `make` for organizing project-specific CLI recipes and automation tasks.

- **[jq](https://github.com/jqlang/jq)** [![GitHub_Stars](https://img.shields.io/github/stars/jqlang/jq?style=social&color=white)](https://github.com/jqlang/jq/stargazers)  
  Indispensable open-source command-line processor for slicing, filtering, mapping, and transforming JSON payloads in cloud and CI/CD scripts.

- **[k9s](https://github.com/derailed/k9s)** [![GitHub_Stars](https://img.shields.io/github/stars/derailed/k9s?style=social&color=white)](https://github.com/derailed/k9s/stargazers)  
  Full-featured Terminal User Interface (TUI) for managing Kubernetes clusters, streaming pod logs, port-forwarding, and troubleshooting workloads in real time.

- **[Atuin](https://github.com/atuinsh/atuin)** [![GitHub_Stars](https://img.shields.io/github/stars/atuinsh/atuin?style=social&color=white)](https://github.com/atuinsh/atuin/stargazers)  
  Modern shell history manager written in Rust replacing plain-text history files with an SQLite database, contextual search, and optional end-to-end encrypted sync.

- **[OpenTofu CLI](https://github.com/opentofu/opentofu)** [![GitHub_Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers)  
  Open-source, Linux Foundation-backed fork of Terraform providing drop-in CLI compatibility, state encryption, and community-driven Infrastructure-as-Code orchestration.

- **[Helm](https://github.com/helm/helm)** [![GitHub_Stars](https://img.shields.io/github/stars/helm/helm?style=social&color=white)](https://github.com/helm/helm/stargazers)  
  The Kubernetes package manager CLI for defining, installing, and upgrading even the most complex Kubernetes applications via Helm charts.

- **[gum](https://github.com/charmbracelet/gum)** [![GitHub_Stars](https://img.shields.io/github/stars/charmbracelet/gum?style=social&color=white)](https://github.com/charmbracelet/gum/stargazers)  
  A tool for glamorous shell scripts, allowing you to add interactive prompts, spinners, tables, and styled output to bash/zsh scripts.

- **[eza](https://github.com/eza-community/eza)** [![GitHub_Stars](https://img.shields.io/github/stars/eza-community/eza?style=social&color=white)](https://github.com/eza-community/eza/stargazers)  
  Modern, maintained replacement for `ls` written in Rust featuring colorized output, Git status integration, and tree views.

- **[yq](https://github.com/mikefarah/yq)** [![GitHub_Stars](https://img.shields.io/github/stars/mikefarah/yq?style=social&color=white)](https://github.com/mikefarah/yq/stargazers)  
  Lightweight and portable command-line YAML, JSON, and XML processor written in Go, designed for Kubernetes manifests and CI/CD configs.

- **[direnv](https://github.com/direnv/direnv)** [![GitHub_Stars](https://img.shields.io/github/stars/direnv/direnv?style=social&color=white)](https://github.com/direnv/direnv/stargazers)  
  Shell extension that automatically loads and unloads directory-specific environment variables (`.envrc`) and cloud credentials as you navigate projects.

- **[dbt Core CLI (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Flagship open-source analytics engineering CLI enabling data teams to run modular SQL/Python transformations, automated data quality tests, and documentation builds locally or in CI/CD.

- **[Redpanda CLI (`rpk`)](https://github.com/redpanda-data/redpanda)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social&color=white)](https://github.com/redpanda-data/redpanda/stargazers)  
  All-in-one developer CLI for managing Redpanda and Kafka-compatible clusters, producing/consuming messages, inspecting consumer lag, and running local single-binary brokers.

- **[usql](https://github.com/xo/usql)** [![GitHub_Stars](https://img.shields.io/github/stars/xo/usql?style=social&color=white)](https://github.com/xo/usql/stargazers)  
  Universal command-line SQL client supporting PostgreSQL, MySQL, SQLite, Oracle, SQL Server, and Snowflake in a single binary.

- **[xh](https://github.com/ducaale/xh)** [![GitHub_Stars](https://img.shields.io/github/stars/ducaale/xh?style=social&color=white)](https://github.com/ducaale/xh/stargazers)  
  Fast, friendly HTTP client CLI written in Rust for testing REST and GraphQL APIs with expressive syntax and colorized JSON output.

- **[Harlequin](https://github.com/tconbeer/harlequin)** [![GitHub_Stars](https://img.shields.io/github/stars/tconbeer/harlequin?style=social&color=white)](https://github.com/tconbeer/harlequin/stargazers)  
  Fast, extensible SQL IDE for your terminal built with Textual, supporting DuckDB, SQLite, PostgreSQL, MySQL, Snowflake, and BigQuery with an integrated data catalog.

- **[dlt CLI (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Open-source Python-first declarative data ingestion CLI for extracting, normalizing, and loading API and database data into warehouses.

- **[kcat (formerly kafkacat)](https://github.com/edenhill/kcat)** [![GitHub_Stars](https://img.shields.io/github/stars/edenhill/kcat?style=social&color=white)](https://github.com/edenhill/kcat/stargazers)  
  Fast, lightweight open-source command-line producer, consumer, and metadata inspection tool for Apache Kafka and Redpanda clusters.

- **[SQLMesh CLI](https://github.com/TobikoData/sqlmesh)** [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation open-source data transformation CLI offering virtual data environments, stateful incremental execution, unit testing, and multi-dialect SQL transpilation.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Developer-Command-Line-Interface&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Developer-Command-Line-Interface&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Developer-Command-Line-Interface**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own CLI toolkit
- 📢 **Share** it with your team and developer community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance!
