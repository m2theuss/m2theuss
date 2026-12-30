# Matheus de Oliveira

DevOps & Software Engineer | Linux, AWS, Docker, Terraform, CI/CD, C#, .NET & Go

[LinkedIn](https://www.linkedin.com/in/mmota-matheus/) | [Portfolio](https://motamatheus.com.br/) | [Email](mailto:motamatheusdev@gmail.com)

## About

Engineer based in Brazil with over 2 years of experience bridging software development and operations across Linux and AWS environments.

My work focuses on infrastructure automation, containerization, CI/CD pipelines, and production reliability. Coming from a backend background in C#, .NET, and relational databases, I approach operations with an engineering mindset: automating repeatable work, eliminating bottlenecks at the root cause, and keeping systems observable, secure, and easy to deploy.

- **Infrastructure & Delivery:** Linux server hardening, AWS networking and compute, Infrastructure as Code (Terraform, Ansible), Docker, and automated CI/CD workflows.
- **Reliability & Performance:** Production incident troubleshooting, firewall traffic mitigation, SQL query and deadlock tuning, Redis caching, and runbook standardization.
- **Tooling & Security:** Building operational tools in Go, Python, and Shell Script with least-privilege defaults and OS-level secrets management.

B.S. in Information Systems (in progress) | Portuguese (Native) | English (Advanced)

## Selected Projects

### [aish](https://github.com/m2theuss/aish)

Desktop SSH client written in Go (Linux and Windows) with a local Model Context Protocol (MCP) bridge for AI-assisted server troubleshooting over SSH and SFTP.

Designed with a security-first architecture to prevent unsafe agent execution in remote environments:
- **Execution guardrails:** Read-only mode, explicit approval gates for shell commands and `sudo`, and Prompt Shield protections.
- **Process isolation:** Agent sandboxing using `bubblewrap` on Linux and Windows Job Objects.
- **Credentials & verification:** OS-level secrets storage (Linux Secret Service and Win32 Credential Manager), TOFU host-key verification (`known_hosts`), and automated checks via `go vet` and `go test`.

**Stack:** Go, Linux, SSH, SFTP, MCP, `bubblewrap`, Claude Code, Gemini CLI

### [Overload](https://github.com/m2theuss/overload-csharp)

Containerized workout and routine management REST API built with ASP.NET Core 10, PostgreSQL 18, and Redis, engineered for operational readiness and predictable deployments.

- **Delivery & Operations:** Multi-stage Docker builds, automated GitHub Actions CI pipeline, `/health` endpoints, and a custom Go load generator for performance benchmarking.
- **Architecture & Security:** Result Pattern error handling mapped to `ProblemDetails`, JWT access tokens, BCrypt password hashing, and Redis-backed refresh tokens in `HttpOnly` cookies.
- **Verification:** Automated integration tests using xUnit and in-memory SQLite.

**Stack:** .NET 10, C# 14, PostgreSQL 18, Redis, Docker, GitHub Actions, Go, xUnit

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| Cloud & Networking | AWS (VPC, EC2, ALB, S3, IAM, RDS, Lambda, SQS, SNS), Linux, Nginx, DNS, TLS, Firewall |
| Containers & CI/CD | Docker, Docker Compose, Kubernetes, Helm, GitHub Actions, Azure DevOps, Jenkins, Git |
| IaC, Automation & Monitoring | Terraform, Ansible, Shell Script, Python, Go, Prometheus, Grafana |
| Backend & Data | C#, .NET, ASP.NET Core, Dapper, Entity Framework Core, REST APIs, PostgreSQL, SQL Server, Oracle, MySQL, Redis, Kafka |
| Testing | xUnit, Moq, `go test`, `go vet` |
