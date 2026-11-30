Sandbox Kit provides a practical way to deploy and operate a repeatable MOSIP sandbox on AWS for development, demonstrations and training. It builds on MOSIP infrastructure work and brings configuration, deployment and day-to-day operations together in GitHub Actions.

## Why use Sandbox Kit?

- **A clear starting point:** configure your fork through a single configuration file, complete the one-time AWS and GitHub setup, then dispatch a deploy from GitHub Actions.
- **Repeatable by design:** pinned MOSIP components, charts and tools help reduce unexpected version changes and make configurations easier to reproduce.
- **A lifecycle for real use:** deploy and retain an environment, check status, verify, pause, resume and destroy using the orchestrator. Workload and headless browser checks provide useful feedback.
- **Choose the footprint:** use the full RDI reference profile or the smaller Hackathon profile, depending on the services you need.
- **Reduce idle compute costs:** pause deployment hosts overnight or longer while retaining data and credentials. Storage and shared infrastructure remain billable.
- **Help people get access:** individual WireGuard peers and a protected credential store support controlled access for users and operators.
- **Iterate on an application:** the register-id workflow can update the app on a running RDI deployment without rebuilding MOSIP.

## How does it relate to other projects?

| Project | Focus and approach | When Sandbox Kit may be useful |
| --- | --- | --- |
| [MOSIP Infra](https://github.com/mosip/infra) and [MOSIP deployment infrastructure](https://github.com/mosip/mosip-infra) | Upstream MOSIP infrastructure and deployment scripts. The rapid deployment guide describes separate infrastructure and application stages, including WireGuard and environment-specific setup. | Sandbox Kit builds on MOSIP infrastructure and presents a sandbox-focused configuration and GitHub lifecycle for routine use. |
| [Alan Turing Institute: Automating MOSIP Deployment](https://github.com/alan-turing-institute/automating-mosip-deployment) | Automates and standardizes deployment using Ansible and Terraform, with on-premises and AWS deployment paths. | Sandbox Kit focuses on an AWS sandbox operated from GitHub Actions, with selectable profiles, retained deployments and pause/resume operations. |

These projects share goals such as repeatability and automation. Sandbox Kit is a good fit when its AWS-focused workflow and supported profiles match your needs. The upstream projects offer different deployment scope and flexibility; this is not a benchmark or a claim that their approaches lack automation or verification.

## What to expect

One-time setup still requires an AWS account, DNS, quota and GitHub configuration. Each repository supports one active deployment at a time. A retained sandbox incurs AWS charges until paused or destroyed; pausing reduces compute charges but does not stop all charges. The Hackathon profile runs a smaller selected set of services, not the full RDI stack.

Start with the [repository README](https://github.com/mosip-asia/sandbox-kit#readme) and [setup guide](https://github.com/mosip-asia/sandbox-kit/blob/main/docs/SETUP-FROM-SCRATCH.md).