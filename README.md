# Cloud Infrastructure & Azure Engineer Portfolio

Personal portfolio site for **Magela Bobby Akinola** — a Cloud Infrastructure Engineer
targeting **Azure Cloud Engineer, Cloud Infrastructure Engineer, and DevOps Engineer** roles.
The content reflects hands-on work with Terraform modules, CI/CD for Azure App Service, AKS,
and Azure Container Apps, cloud networking, monitoring, and cost optimization.

Built as a static, dependency-free site (HTML + CSS + JavaScript) with a dark/light theme
toggle, responsive layout, and no build step.

## Pages

- `index.html` — professional summary, featured projects, skills, services, certifications, and contact
- `about.html` — professional experience, education, training, and engineering approach
- `finance-landing-zone.html` — Terraform landing zone case study
- `cost-visibility-dashboard.html` — Azure cost visibility case study
- `container-cicd.html` — Azure Container Apps CI/CD case study
- `css/style.css` — shared design system for all pages
- `resume.pdf` — résumé linked from the navigation and CTAs

Each case study covers the business problem, objective, architecture, technology choices,
implementation, security, monitoring, verified results, and a link to the public repository.
Implemented controls are separated from planned work, and no unsupported savings or uptime
claims are included.

## Architecture diagrams

- `images/architecture-finance-landing-zone.svg` — Terraform modules, private networking, private AKS, private SQL, monitoring, backup, and policy
- `images/architecture-cost-dashboard.svg` — React + Express on App Service, managed identity, Key Vault, RBAC, and Azure cost APIs
- `images/architecture-container-cicd.svg` — GitHub Actions, Docker, ACR, managed-identity image pulls, and Container Apps environments

The diagrams are based on the source files in the linked repositories.

## Projects

The case studies link to these public repositories:

- [terraform-azure-finance-landing-zone](https://github.com/Magela84/terraform-azure-finance-landing-zone)
- [azure-cost-dashboard](https://github.com/Magela84/azure-cost-dashboard)
- [containerized-cicd-saas-software](https://github.com/Magela84/containerized-cicd-saas-software)

`projects/` contains additional supporting Azure labs and documentation: Bicep/Terraform IaC,
CI/CD workflows, managed identity and RBAC labs, monitoring, policy, private endpoints,
FinOps, remote state, and automation scripts. These files are preserved as project evidence.

## Run locally

No build step. Either:

- Open `index.html` directly in a browser, or
- Serve the folder: `python -m http.server 8000` then open <http://localhost:8000>

## Customize

- **Profile photo** — replace `profile.jpg`
- **Résumé** — replace `resume.pdf` with the current PDF
- **Contact form** — set your Formspree ID in the form's `action` URL in `index.html`
- **Links** — update LinkedIn, GitHub, and email where they appear

## Deploy

Works on any static host — GitHub Pages, Netlify, Cloudflare Pages, or Vercel.
This repository currently publishes from the `main` branch at the site root.
