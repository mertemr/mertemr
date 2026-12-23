<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <img alt="A night sky where Provision, Build, Deploy, Observe and Optimize form a constellation, above a small vineyard, a telescope and a cat" src="assets/banner-light.svg" width="100%" />
</picture>

# Mert Emirimam

**DevOps & Cloud Platform Engineer** · [LinkedIn](https://linkedin.com/in/mertemr) · [mertemr.com](https://mertemr.com)

I run AWS infrastructure and delivery for a 10-person R&D team as its only platform engineer. Most of my work is turning a repeated operational problem into a default: a Terraform module, a reusable workflow or a repository rule that developers get without asking. 2.5+ years in DevOps, 4+ years in software.

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/aws-dark.svg" />
  <img alt="An organization with service control policies over three units: Security with log-archive, Infrastructure with shared-services, Workloads with dev and prod" src="assets/aws-light.svg" width="100%" />
</picture>

**[aws-platform-starter](https://github.com/mertemr/aws-platform-starter)**<br>
A multi-account AWS landing zone and an ECS Fargate platform in Terraform. CI applies every stack on a local AWS emulator, deploys the app twice and checks that the guardrails really deny.

<a href="https://github.com/mertemr/aws-platform-starter/actions/workflows/integration.yml?query=branch%3Amain+event%3Apush"><img alt="integration status" src="https://github.com/mertemr/aws-platform-starter/actions/workflows/integration.yml/badge.svg?branch=main&event=push" /></a>

</td>
    <td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/k8s-dark.svg" />
  <img alt="Share of traffic on the new version: a good release goes from 20 to 60 to 100 percent, a bad release is rolled back at 20 percent" src="assets/k8s-light.svg" width="100%" />
</picture>

**[k8s-gitops-platform](https://github.com/mertemr/k8s-gitops-platform)**<br>
A Kubernetes platform run from Git with Argo CD. Prometheus metrics decide whether a new version is promoted or rolled back. CI ships a good and a bad release to prove it.

<a href="https://github.com/mertemr/k8s-gitops-platform/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush"><img alt="ci status" src="https://github.com/mertemr/k8s-gitops-platform/actions/workflows/ci.yml/badge.svg?branch=main&event=push" /></a>

</td>
  </tr>
</table>

- **[hcp-to-s3-migration](https://github.com/mertemr/hcp-to-s3-migration):** scripts and a guide for moving Terraform state from HCP Terraform to S3, with locking, encryption, least-privilege roles and a way back.
- **[infisical-mcp-extended](https://github.com/mertemr/infisical-mcp-extended):** a Python MCP server with 154 tools for administering a secrets manager.
- **[claude-skills](https://github.com/mertemr/claude-skills):** the plugins I use to plan, build, check and ship changes with AI coding agents.

## What I do at work

- **Architecture:** splitting a monolith into containerized microservices, from the plan and the code to the infrastructure they run on.
- **Delivery:** reusable GitHub Actions workflows, container builds defined as code, and blue-green and canary releases with an approval between staging and production. Build time went from 10+ minutes to 2–3.
- **Infrastructure:** AWS in Terraform through a private module registry, and a migration of 8 servers to ECS Fargate and EC2.
- **Platform standards:** rulesets, branch protection, security scanning and review gates across 75+ repositories.
- **Identity and access:** central single sign-on, least-privilege IAM and a self-hosted secrets manager.
- **Observability:** metrics, dashboards and alerts with Prometheus, Grafana and CloudWatch.
- **Cost optimization:** commitment planning, right-sizing, Spot capacity and cost allocation tags.
- **AI platform:** an MCP gateway with single sign-on, custom MCP servers and self-hosted LLMs.

## Tools

At work

<img alt="AWS" src="https://img.shields.io/badge/AWS-30363d?style=flat-square" />
<img alt="Terraform" src="https://img.shields.io/badge/Terraform-30363d?style=flat-square&logo=terraform&logoColor=white" />
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-30363d?style=flat-square&logo=githubactions&logoColor=white" />
<img alt="Docker" src="https://img.shields.io/badge/Docker-30363d?style=flat-square&logo=docker&logoColor=white" />
<img alt="Docker Bake" src="https://img.shields.io/badge/Docker%20Bake-30363d?style=flat-square&logo=docker&logoColor=white" />
<img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-30363d?style=flat-square&logo=prometheus&logoColor=white" />
<img alt="Grafana" src="https://img.shields.io/badge/Grafana-30363d?style=flat-square&logo=grafana&logoColor=white" />
<img alt="Linux" src="https://img.shields.io/badge/Linux-30363d?style=flat-square&logo=linux&logoColor=white" />
<img alt="Python" src="https://img.shields.io/badge/Python-30363d?style=flat-square&logo=python&logoColor=white" />
<img alt="Bash" src="https://img.shields.io/badge/Bash-30363d?style=flat-square&logo=gnubash&logoColor=white" />

In the projects above

<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-30363d?style=flat-square&logo=kubernetes&logoColor=white" />
<img alt="Argo CD" src="https://img.shields.io/badge/Argo%20CD-30363d?style=flat-square&logo=argo&logoColor=white" />
<img alt="Helm" src="https://img.shields.io/badge/Helm-30363d?style=flat-square&logo=helm&logoColor=white" />
<img alt="Trivy" src="https://img.shields.io/badge/Trivy-30363d?style=flat-square&logo=trivy&logoColor=white" />

## Off the clock

I like rescuing things that were left behind. Most of my side projects start with a device or an app that stopped doing what I want:

- A Bluetooth bulb whose app died, so I worked out its protocol and [wrote a new one](https://github.com/mertemr/chsmartbulb). It does thunderstorms now.
- A [speaker](https://github.com/mertemr/z407-plasma-remote) I can turn up from my desktop, and a [modem](https://github.com/mertemr/td-w9970-modem-metrics-exporter) with its own Grafana dashboard.
- [Phonocle](https://mertemr.github.io/phonocle-releases/), which turns an Android phone into a PC webcam over Wi-Fi.
- A screen magnifier with [a separate zoom for each monitor](https://github.com/mertemr/BetterMagnifier).
- The [old AWS Console look](https://github.com/mertemr/aws-console-classic), because I missed the orange buttons.

Away from the keyboard: photography (I even wrote a [long exposure camera](https://github.com/mertemr/long-exposure-camera)), a telescope out whenever the sky's clear, and a small hobby vineyard with a few cacti and the stray cats around it. R.I.P. Sufle, the calmest cat in the vineyard 🐈
