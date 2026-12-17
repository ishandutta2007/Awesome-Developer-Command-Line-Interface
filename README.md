# Awesome-Developer-Command-Line-Interface

## Top Developer Command-Line Interface Ecosystem

**Curated List of SaaS/Cloud Platform CLIs & Open-Source GitHub Projects**  
*Focused on Cloud Infrastructure CLIs, Data & Lakehouse CLIs, Open-Source IaC Engines, Git/Kubernetes TUIs & Terminal Productivity*  
**Last updated: December 2026**

This repository tracks notable **SaaS/cloud platform CLIs** and **open-source projects** for **Developer Command-Line Interfaces (CLIs)**. These command-line interfaces and Terminal User Interfaces (TUIs) streamline cloud resource provisioning, data warehouse and lakehouse operations, declarative Infrastructure-as-Code (IaC), Git workflows, Kubernetes orchestration, event-stream management, and terminal productivity directly from the shell.

**Examples** include Databricks CLI, Snowflake CLI, AWS CLI, Google Cloud CLI, Azure CLI, dbt CLI, Terraform CLI, GitHub CLI, Pulumi CLI, and Confluent CLI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, open-source Infrastructure-as-Code engines, data transformation CLIs, Kafka/streaming terminal tools, Git/Kubernetes TUIs, and modern Rust/Go shell utilities — ideal for platform engineers, data engineers, DevOps practitioners, and software developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks CLI](https://databricks.com)**  
  Official command-line interface for automating Databricks Lakehouse workspaces, Unity Catalog governance, clusters, jobs, DBFS storage, and Databricks Asset Bundles (DABs).

- **[Snowflake CLI (`snow`)](https://snowflake.com)**  
  Developer-centric command-line tool for managing Snowflake SQL execution, Snowpark apps, Streamlit in Snowflake, Native Apps, and CI/CD database deployments.

- **[AWS CLI](https://amazon.com)**  
  Unified command-line interface for scripting, automating, and managing Amazon Web Services across compute, storage, databases, IAM, and serverless infrastructure.

- **[Google Cloud CLI (`gcloud`)](https://google.com)**  
  Primary command-line toolset for creating and managing Google Cloud Platform resources including Compute Engine, GKE, BigQuery, Cloud Storage, and IAM policies.

- **[Azure CLI (`az`)](https://microsoft.com)**  
  Cross-platform command-line experience for connecting to Azure and executing administrative and deployment commands across Azure Resource Manager, AKS, and Synapse.

- **[dbt Cloud CLI](https://getdbt.com)**  
  Command-line tool enabling analytics engineers to invoke dbt commands directly against their dbt Cloud development environment with secure credential management and cross-project mesh support.

- **[Terraform CLI (HashiCorp)](https://terraform.io)**  
  Industry-standard Infrastructure-as-Code (IaC) CLI for declaratively provisioning, previewing (`plan`), and applying cloud infrastructure across hundreds of providers.

- **[GitHub CLI (`gh`)](https://github.com)**  
  Official command-line workflow tool bringing pull requests, issues, GitHub Actions runs, gists, releases, and repository management directly into the terminal.

- **[Pulumi CLI](https://pulumi.com)**  
  Modern Infrastructure-as-Code CLI allowing developers to provision and manage cloud resources using general-purpose programming languages like TypeScript, Python, Go, and C#.

- **[Confluent CLI (`confluent`)](https://confluent.io)**  
  Command-line interface for managing Confluent Cloud and Confluent Platform Apache Kafka clusters, topics, Flink SQL workspaces, Schema Registry, and connectors.

## Open-Source GitHub Projects

- **[OpenTofu CLI](https://github.com)**  
  Open-source, Linux Foundation-backed fork of Terraform providing drop-in CLI compatibility, state encryption, and community-driven Infrastructure-as-Code orchestration.

- **[dbt Core CLI (`dbt-labs/dbt-core`)](https://github.com)**  
  Flagship open-source analytics engineering CLI enabling data teams to run modular SQL/Python transformations, automated data quality tests, and documentation builds locally or in CI/CD.

- **[SQLMesh CLI](https://github.com)**  
  Next-generation open-source data transformation CLI offering virtual data environments, stateful incremental execution, unit testing, and multi-dialect SQL transpilation.

- **[DuckDB CLI](https://github.com)**  
  Zero-dependency, single-binary interactive analytical SQL shell capable of querying Parquet, CSV, JSON, Iceberg, and remote S3/GCS buckets directly from the terminal.

- **[kcat (formerly kafkacat)](https://github.com)**  
  Fast, lightweight open-source command-line producer, consumer, and metadata inspection tool for Apache Kafka and Redpanda clusters.

- **[Redpanda CLI (`rpk`)](https://github.com)**  
  All-in-one developer CLI for managing Redpanda and Kafka-compatible clusters, producing/consuming messages, inspecting consumer lag, and running local single-binary brokers.

- **[glab (GitLab CLI)](https://gitlab.com)**  
  Open-source command-line tool for GitLab bringing merge requests, issues, CI/CD pipelines, and repository workflows directly into your terminal.

- **[tea (Gitea CLI)](https://gitea.com)**  
  Official open-source command-line utility written in Go for interacting with self-hosted Gitea and Forgejo servers, pull requests, and releases.

- **[k9s](https://github.com)**  
  Full-featured Terminal User Interface (TUI) for managing Kubernetes clusters, streaming pod logs, port-forwarding, and troubleshooting workloads in real time.

- **[kubectl & Helm](https://github.com)**  
  Essential open-source Kubernetes command-line tools for deploying containerized applications, inspecting cluster state, and managing declarative Helm chart releases.

- **[lazygit](https://github.com)**  
  Intuitive Terminal User Interface (TUI) for Git written in Go enabling fast interactive staging, hunk selection, rebasing, conflict resolution, and branch management.

- **[lazydocker](https://github.com)**  
  Terminal User Interface (TUI) for Docker and Docker Compose allowing developers to monitor container metrics, tail logs, and restart services with single-key shortcuts.

- **[LocalStack CLI](https://github.com)**  
  Open-source cloud service emulator providing a complete local AWS environment (S3, Lambda, DynamoDB, SQS, IAM) controllable via `awslocal` and standard IaC CLIs.

- **[ripgrep (`rg`)](https://github.com)**  
  Blazing-fast recursive text search CLI written in Rust that respects `.gitignore` rules and searches massive codebases orders of magnitude faster than `grep`.

- **[fzf](https://github.com)**  
  General-purpose command-line fuzzy finder written in Go for interactively filtering files, shell history, Git commits, cloud profiles, and Kubernetes pods.

- **[jq & yq](https://github.com)**  
  Indispensable open-source command-line processors for slicing, filtering, and transforming JSON (`jq`) and YAML/TOML/XML (`yq`) payloads in cloud and CI/CD scripts.

- **[Harlequin](https://github.com)**  
  Fast, extensible SQL IDE for your terminal built with Textual, supporting DuckDB, SQLite, PostgreSQL, MySQL, Snowflake, and BigQuery with an integrated data catalog.

- **[Starship](https://github.com)**  
  Minimal, ultra-fast, cross-shell prompt written in Rust displaying active Git branch, cloud profiles (AWS/GCP/Azure), Kubernetes context, and language runtimes.

- **[Atuin](https://github.com)**  
  Modern shell history manager written in Rust replacing plain-text history files with an SQLite database, contextual search, and optional end-to-end encrypted sync.

- **[just](https://github.com)**  
  Handy command runner written in Rust designed as a clean, modern alternative to `make` for organizing project-specific CLI recipes and automation tasks.

### Additional Strong Open-Source Options

- **[dlt CLI (`dlt-hub/dlt`)](https://github.com)** — Open-source Python-first declarative data ingestion CLI for extracting, normalizing, and loading API and database data into warehouses.
- **[usql](https://github.com)** — Universal command-line SQL client supporting PostgreSQL, MySQL, SQLite, Oracle, SQL Server, and Snowflake in a single binary.
- **[xh](https://github.com)** — Fast, friendly HTTP client CLI written in Rust for testing REST and GraphQL APIs with expressive syntax and colorized JSON output.
- **[direnv](https://github.com)** — Shell extension that automatically loads and unloads directory-specific environment variables (`.envrc`) and cloud credentials as you navigate projects.
- **[bat & eza](https://github.com)** — Modern Rust replacements for `cat` (`bat`) and `ls` (`eza`) featuring syntax highlighting, Git gutter markers, and tree views.
