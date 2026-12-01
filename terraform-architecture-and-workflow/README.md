# 🏛️ Terraform Architecture & Workflow (In-Depth Guide)

Welcome to the **Terraform Architecture & Workflow** guide! Before diving into Terraform project structure and HCL syntax, this guide explains **how Terraform works under the hood**, its core components, how it builds dependency graphs, and the complete execution workflow.

---

## 📑 Table of Contents
1. [What is Terraform & Infrastructure as Code (IaC)?](#1-what-is-terraform--infrastructure-as-code-iac)
2. [Terraform High-Level Architecture](#2-terraform-high-level-architecture)
3. [Core Architectural Components](#3-core-architectural-components)
   - [3.1 Terraform Core](#31-terraform-core)
   - [3.2 Terraform Providers (Plugins)](#32-terraform-providers-plugins)
   - [3.3 Terraform State (`terraform.tfstate`)](#33-terraform-state-terraformtfstate)
4. [How Terraform Works Internally (DAG & Execution)](#4-how-terraform-works-internally-dag--execution)
5. [End-to-End Terraform Workflow](#5-end-to-end-terraform-workflow)
6. [Local vs. Remote State & Locking](#6-local-vs-remote-state--locking)
7. [Key DevOps Interview Questions](#7-key-devops-interview-questions)

---

## 1. What is Terraform & Infrastructure as Code (IaC)?

**Infrastructure as Code (IaC)** is the practice of provisioning and managing cloud and on-premises infrastructure using machine-readable configuration files rather than manual console clicks.

**Terraform** (by HashiCorp) is an open-source, **declarative** IaC tool:
- **Declarative**: You describe *what* the desired end state should look like (e.g., "I want 1 VPC and 2 subnets"), and Terraform figures out *how* to achieve it.
- **Cloud-Agnostic**: Works across AWS, Azure, GCP, Kubernetes, GitHub, and hundreds of other services using **Providers**.
- **Idempotent**: Running `terraform apply` multiple times with no code changes results in zero infrastructure modifications.

---

## 2. Terraform High-Level Architecture

Terraform's architecture is split into two main parts: **Terraform Core** and **Terraform Providers**, communicating over RPC (Remote Procedure Call).

```mermaid
flowchart TB
    User["DevOps Engineer / CI-CD"] -->|HCL Config *.tf| Core["Terraform Core (CLI Binary)"]
    State[("Terraform State<br/>(Local or Remote S3)")] <-->|Read / Write State| Core
    Core <-->|gRPC / Plugin Protocol| AWS["AWS Provider Plugin"]
    Core <-->|gRPC / Plugin Protocol| Azure["Azure Provider Plugin"]
    Core <-->|gRPC / Plugin Protocol| K8s["Kubernetes Provider Plugin"]
    AWS -->|REST API Calls| AWSCloud["AWS Cloud"]
    Azure -->|REST API Calls| AzureCloud["Microsoft Azure"]
    K8s -->|API Server Calls| K8sCluster["Kubernetes Cluster"]

    style Core fill:#ede7f6,stroke:#512da8,color:#000
    style State fill:#fff3e0,stroke:#e65100,color:#000
    style AWS fill:#e1f5fe,stroke:#0288d1,color:#000
    style Azure fill:#e1f5fe,stroke:#0288d1,color:#000
    style K8s fill:#e1f5fe,stroke:#0288d1,color:#000
```

---

## 3. Core Architectural Components

### 3.1 Terraform Core
Terraform Core is the compiled Go binary (`terraform` CLI) that you install on your machine or CI/CD runner. Its responsibilities include:
- **Reading & Interpolating Configuration**: Parses `.tf` and `.tfvars` files.
- **State Management**: Reads the current state and compares it against desired configuration.
- **Dependency Graph Construction**: Builds a **Directed Acyclic Graph (DAG)** to determine resource creation/destruction order.
- **Execution Planning**: Calculates what needs to be created, updated in-place, or destroyed.
- **Plugin Communication**: Launches provider binaries as child processes and communicates via **gRPC**.

### 3.2 Terraform Providers (Plugins)
Providers are separate executable binaries downloaded during `terraform init` into `.terraform/providers/`.
- Each provider translates Terraform's generic resource actions (**CRUD**: Create, Read, Update, Delete) into target platform API calls (e.g., AWS EC2/VPC APIs).
- Providers are versioned independently from Terraform Core and locked in `.terraform.lock.hcl`.

### 3.3 Terraform State (`terraform.tfstate`)
The State file is a JSON document that acts as the **source of truth** mapping your HCL configuration to real-world cloud resources.
- **Resource Mapping**: Maps `aws_vpc.main` in code to `vpc-0a1b2c3d4e5f` in AWS.
- **Metadata & Dependencies**: Stores resource attributes and dependency order for safe teardown.
- **Performance**: Caches resource attributes so Terraform doesn't have to query every single cloud resource from scratch on large infrastructures.

---

## 4. How Terraform Works Internally (DAG & Execution)

When you run `terraform plan` or `terraform apply`, Terraform Core executes a structured internal pipeline:

1. **Load Configuration**: Reads all `.tf` files in the working directory and merges them.
2. **Load State**: Reads the current `terraform.tfstate` (local or remote).
3. **Refresh**: Queries providers to check the real-world status of tracked resources.
4. **Build Resource Graph (DAG)**:
   - Analyzes implicit dependencies (e.g., `aws_subnet.public` referencing `aws_vpc.main.id`) and explicit dependencies (`depends_on`).
   - Ensures resources with no dependencies are created **in parallel**, while dependent resources wait for their parents.
   - For `terraform destroy`, Terraform walks the DAG **in reverse order**.
5. **Diff & Plan**: Compares **Desired State** (`.tf` files) vs. **Current State** (`.tfstate` + real cloud) to produce the execution plan (`+ create`, `~ update`, `- destroy`, `-/+ replace`).

---

## 5. End-to-End Terraform Workflow

The standard Terraform lifecycle consists of 5 core stages:

```mermaid
flowchart LR
    A["1. Write<br/>(*.tf files)"] --> B["2. Init<br/>(terraform init)"]
    B --> C["3. Validate & Format<br/>(fmt / validate)"]
    C --> D["4. Plan<br/>(terraform plan)"]
    D --> E["5. Apply<br/>(terraform apply)"]
    E --> F["6. Destroy<br/>(terraform destroy)"]

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
    style B fill:#fff3e0,stroke:#e65100,color:#000
    style C fill:#f3e5f5,stroke:#4a148c,color:#000
    style D fill:#e8f5e9,stroke:#1b5e20,color:#000
    style E fill:#e0f2f1,stroke:#004d40,color:#000
    style F fill:#ffebee,stroke:#b71c1c,color:#000
```

| Step | Command | What Happens Internally |
| :--- | :--- | :--- |
| **1. Write** | *(Code Editor)* | Author `.tf` files defining providers, variables, and resources. |
| **2. Init** | `terraform init` | Initializes backend, downloads required provider plugins into `.terraform/`, and generates `.terraform.lock.hcl`. |
| **3. Format** | `terraform fmt -recursive` | Formats HCL code to canonical style and indentation. |
| **4. Validate** | `terraform validate` | Checks syntax, variable types, and internal consistency without contacting cloud APIs. |
| **5. Plan** | `terraform plan -out=tfplan` | Refreshes state, builds DAG, and outputs a dry-run diff of proposed changes. |
| **6. Apply** | `terraform apply tfplan` | Executes the saved plan via provider API calls and updates `terraform.tfstate`. |
| **7. Destroy** | `terraform destroy` | Tears down all resources managed in the current state in reverse dependency order. |

---

## 6. Local vs. Remote State & Locking

| Feature | Local State (`terraform.tfstate`) | Remote State (e.g., AWS S3 + DynamoDB) |
| :--- | :--- | :--- |
| **Storage** | Stored on developer's local disk | Stored centrally in cloud object storage |
| **Team Collaboration** | ❌ Difficult; risk of overwriting each other's changes | ✅ Shared single source of truth |
| **State Locking** | ❌ No distributed lock | ✅ Prevents concurrent `apply` runs (e.g., DynamoDB lock) |
| **Security** | ❌ Plaintext secrets on local disk | ✅ Encrypted at rest (KMS/SSE) & in transit (TLS) |
| **Best Used For** | Learning & solo local labs | Production & team environments |

---

## 7. Key DevOps Interview Questions

1. **What happens when you run `terraform init`?**
   - It initializes the configured backend, downloads provider plugins specified in `required_providers` into `.terraform/`, downloads any referenced modules, and creates/updates `.terraform.lock.hcl`.
2. **What is the difference between `terraform refresh` and `terraform plan`?**
   - `terraform plan` automatically performs a refresh in memory before calculating the diff, without modifying the state file unless `apply` is run.
3. **How does Terraform know the order in which to create resources?**
   - Terraform Core builds a **Directed Acyclic Graph (DAG)** from implicit attribute references (like `aws_vpc.main.id`) and explicit `depends_on` arguments.
4. **Why should you never edit `terraform.tfstate` manually?**
   - Manual edits can corrupt the JSON structure or desynchronize resource mappings, causing Terraform to lose track of or accidentally destroy live infrastructure.

---

**Next Step**: Proceed to [`syntax/README.md`](../syntax/README.md) to learn Terraform's standard project structure and HCL syntax! 🚀
