# Terraform azurerm Typing Practice

A browser-based typing practice tool for drilling Terraform HCL blocks using the azurerm provider. Built as a Claude artifact with the same structure as the Azure CLI and Kubernetes typing practice tools.

## How It Works

Each card presents a scenario description and an HCL block. You type the block one line at a time and press Enter to advance. The line must match exactly before you can move on — if it's wrong, the input shakes and shows you what was expected. Empty lines still require an Enter press.

## Features

- **Line-by-line typing** — type each line of the HCL block and press Enter to advance
- **Exact match required** — errors shake the input and display the expected line; you must correct it before moving on
- **Category filter** — drill a specific resource type using the filter buttons at the top
- **Hide answer toggle** — blank out the block display to practice from memory
- **Skip button** — move a card to the end of the deck without completing it
- **Restart this category** — wipe progress for the current filter only
- **Progress persistence** — completed blocks are saved to localStorage and survive page refresh
- **Rank system** — earn ranks from Intern to Terraform Wizard as you complete blocks
- **Rank-up toast** — floating banner appears when you hit a new rank

## Card Categories

| Category | Cards |
|---|---|
| Provider & Core | terraform block, variables, outputs, locals, sensitive variable, map variable, remote_state data source |
| Resource Groups | basic RG, RG with tags |
| Networking | VNet, subnet, public IP, NIC, NSG with rules, NSG/subnet association, static Standard IP, dual subnet block |
| Virtual Machines | Linux VM, Windows VM, managed disk + attachment, Linux VMSS |
| Storage | storage account, blob container, file share, azurerm backend config |
| Key Vault | key vault, access policy, secrets |
| App Service | service plan, Linux web app, deployment slot, app_settings block |
| Databases | SQL Server, SQL Database, PostgreSQL Flexible Server, Cosmos DB account, Cosmos DB SQL database + container, Azure Cache for Redis |
| AKS | cluster with node pool and system-assigned identity, second node pool with autoscaling |
| Containers & ACR | ACR Standard, ACR with admin enabled, Container Instance |
| IAM & Identity | user-assigned identity, Contributor role assignment, AcrPull for AKS kubelet |
| Monitor & Alerting | Log Analytics workspace, diagnostic setting, metric alert |
| Service Bus & Events | Service Bus namespace, queue, Event Hub namespace + hub |

## Rank Thresholds

| Blocks Completed | Rank |
|---|---|
| 0 | Intern |
| 5 | Junior Engineer |
| 10 | Mid-level Engineer |
| 16 | Senior Engineer |
| 22 | Staff Engineer |
| 28 | Principal Engineer |
| 34 | Distinguished Engineer |
| 40 | Terraform Wizard |
| 46 | Terraform Wizard 🧙 |

## Tech

Plain HTML, CSS, and vanilla JavaScript — no dependencies or build step. Progress stored in `localStorage` under the keys `tf_azurerm_completed` and `tf_azurerm_filter`.