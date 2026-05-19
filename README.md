# IaC-terraform

# 🏗️ Lab 04 — Infrastructure as Code with Terraform

This lab marks the transition from clicking through the Azure portal to writing code that describes your infrastructure. You will use **Terraform** to deploy a Resource Group, Virtual Network, and Subnet using four commands. Then you will add a Network Security Group to a live environment and watch Terraform update only that one new resource without touching anything that already exists. Finally, you will tear the entire environment down with a single command.

This is Infrastructure as Code. It is how every production Azure environment at scale is managed, and it is one of the most transferable skills in cloud engineering.

---

## 📐 Architecture

```
                        ┌─────────────────────────────────────────────┐
                        │       rg-lab04-tf-[yourname]  ·  East US     │
                        │                                              │
                        │   ┌──────────────────────────────────────┐  │
                        │   │   vnet-terraform  ·  10.0.0.0/16     │  │
                        │   │                                      │  │
                        │   │   ┌─────────────┐  ┌─────────────┐  │  │
                        │   │   │ snet-backend │  │  nsg-web    │  │  │
                        │   │   │ 10.0.1.0/24  │  │  (Phase 5) │  │  │
                        │   │   │  (Phase 3)   │  │            │  │  │
                        │   │   └─────────────┘  └─────────────┘  │  │
                        │   └──────────────────────────────────────┘  │
                        └─────────────────────────────────────────────┘

  Managed by:
  ┌──────────────┐       ┌─────────────────────┐
  │   main.tf    │ ────▶ │  terraform.tfstate   │
  │ (config file)│       │ (Terraform's memory) │
  └──────────────┘       └─────────────────────┘
```

**Terraform workflow — always in this order:**
```
terraform init  ──▶  terraform plan  ──▶  terraform apply  ──▶  terraform destroy
(download plugin)    (preview changes)    (build resources)    (remove everything)
```

> **Why this matters:** The `main.tf` file is the single source of truth for your entire environment. You can share it, version-control it in Git, and use it to recreate the same infrastructure anywhere. This is the professional standard for managing cloud infrastructure at scale.

---

## 🧠 How Terraform Works — Read This First

Before running a single command, understand these three concepts. They make every step below make sense.

**Terraform describes WHAT, not HOW.**
When you click through the Azure portal you are telling Azure exactly how to build something, one step at a time. Terraform is different — you write a file that says "I want a resource group called X in East US" and Terraform figures out the steps to make that happen. This is called declarative infrastructure.

**The state file is Terraform's memory.**
After Terraform creates resources, it writes a file called `terraform.tfstate` to your project folder. This file records everything it has created — resource IDs, configuration values, and relationships. Every time you run `plan` or `apply`, Terraform reads this file to know what already exists so it only changes what is different. Do not delete it.

**The four commands, always in this order:**

| Command | What it does | When to run it |
|---|---|---|
| `terraform init` | Downloads the Azure provider plugin | Once per project — the very first step |
| `terraform plan` | Previews what will change without doing anything | Before every apply — never skip this |
| `terraform apply` | Executes the plan and creates or updates resources | After you review and approve the plan |
| `terraform destroy` | Removes every resource tracked in the state file | When tearing down a lab or environment |

---

## ✅ Prerequisites

| Requirement | Details |
|---|---|
| Active Azure Subscription | Must be able to log in to [portal.azure.com](https://portal.azure.com) |
| Completed Week 4 Video Modules | Required before starting this lab |
| Azure Portal Access | Cloud Shell is browser-based — no local install needed |

> 💡 **No installation required.** This entire lab runs inside **Azure Cloud Shell** — a browser-based terminal built directly into the Azure portal. Terraform is already installed there.

---

## 🏷️ Naming Conventions

Replace `[yourname]` with your actual first name, lowercase, no spaces. Example: `rg-lab04-tf-jhante`.

| Resource | Name |
|---|---|
| Resource Group | `rg-lab04-tf-[yourname]` |
| Virtual Network | `vnet-terraform` |
| Subnet | `snet-backend` |
| NSG (Phase 5) | `nsg-web` |
| Location | East US |

---

## 🛠️ Step-by-Step Instructions

### Phase 1 — Open Cloud Shell

**Step 1 — Log in to the Azure Portal**

Open your browser and go to [portal.azure.com](https://portal.azure.com). Sign in with your Azure account credentials.

**Step 2 — Open Cloud Shell**

Look at the top-right toolbar in the portal. Find the icon that looks like `>_` — it is to the right of the search bar. Click it.

> **First time opening Cloud Shell?** A setup panel will appear asking you to configure storage. Select your subscription, leave all other settings as default, and click **Create**. Azure creates a small storage account to save your files between sessions. This takes about 60 seconds and only happens once.

**Step 3 — Select Bash**

When Cloud Shell opens, check the top-left dropdown inside the terminal. It should say **Bash**. If it says **PowerShell**, click the dropdown and switch to Bash now. The commands in this lab will not work in PowerShell mode.

**Step 4 — Create your project folder**

Run these two commands exactly as shown. The first creates a new folder. The second moves you into it.

```bash
mkdir terraform-lab
cd terraform-lab
```

Your prompt should now end with: `~/terraform-lab$`

---

### Phase 2 — Write the Configuration

You will now create the Terraform configuration file. This single plain-text file describes the three resources you want Azure to build.

**Step 5 — Open the built-in code editor**

```bash
code main.tf
```

A blank white editor panel opens above the terminal. This is where you will paste your code. Do not close the terminal below it.

**Step 6 — Paste the full configuration**

Copy everything below — from the first `#` comment all the way to the final closing `}` — and paste it into the editor. Do not paste it into the terminal.

> ⚠️ **Before you paste:** Find this line in the code: `name = "rg-lab04-tf-jhante"`. You must change `jhante` to your own name before saving. If you leave it as `jhante` and someone else has already created that resource group, your apply will fail.

```hcl
# ── 1. Tell Terraform which provider to use ──────────────────────────────
# The "provider" is the plugin that knows how to talk to Azure.
# version = "~> 3.0" means use version 3.x — anything from 3.0 upward.
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

# features {} is required by azurerm even when empty.
# It enables default behaviors that would otherwise need to be opted into.
provider "azurerm" {
  features {}
}

# ── 2. Resource Group ─────────────────────────────────────────────────────
# Every Azure resource must live inside a resource group.
# CHANGE "jhante" to YOUR name below.
resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-jhante"   # <-- CHANGE THIS TO YOUR NAME
  location = "East US"
}

# ── 3. Virtual Network ────────────────────────────────────────────────────
# location and resource_group_name reference the resource group above.
# This creates a dependency — Terraform will create the RG first automatically.
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

# ── 4. Subnet ─────────────────────────────────────────────────────────────
# 10.0.1.0/24 is a slice of the 10.0.0.0/16 VNet address space.
# A VNet can contain many subnets — each is a separate network segment.
resource "azurerm_subnet" "subnet" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

**Step 7 — Change the resource group name to your name**

Find this line in the editor:
```hcl
name = "rg-lab04-tf-jhante"
```

Change `jhante` to your own first name — lowercase, no spaces, no special characters. Example: `name = "rg-lab04-tf-marcus"`

**Step 8 — Save and close the editor**

| Action | Keyboard Shortcut |
|---|---|
| Save the file | `Ctrl + S` |
| Close the editor | `Ctrl + Q` |

After pressing `Ctrl + Q` the editor panel closes and you are back at the terminal prompt. If the editor is still showing, press `Ctrl + Q` again.

**Step 9 — Confirm the file was saved**

Run this command to print the contents of `main.tf` to the terminal. Confirm your name appears in the resource group name and that the file is not empty.

```bash
cat main.tf
```

If the terminal prints nothing or shows an error, return to Step 5 and repeat the process.

---

### Phase 3 — Deploy — The Terraform Workflow

These three commands are the core Terraform workflow. Every cloud engineer runs them in this exact order, every time, without exception.

**Step 10 — Initialize: download the Azure provider**

```bash
terraform init
```

Terraform reads your `main.tf`, sees that `azurerm` is a required provider, and downloads the Azure provider plugin into a hidden `.terraform` folder in your project directory. It also creates a `.terraform.lock.hcl` file that locks the exact provider version.

You should see this line at the end of the output:
```
Terraform has been successfully initialized!
```

> If you see an error, the most common cause is a network issue inside Cloud Shell. Wait 30 seconds and run `terraform init` again. If it fails three times, close Cloud Shell and reopen it from the portal toolbar.

**Step 11 — Plan: preview what will be created**

```bash
terraform plan
```

Terraform compares your `main.tf` against the current state of Azure. Since nothing exists yet, it shows you a preview of exactly what it plans to create. Nothing is built or changed — this is read-only.

Look for this line in the output:
```
Plan: 3 to add, 0 to change, 0 to destroy.
```

The three resources are your Resource Group, your Virtual Network, and your Subnet. If you see a different number, check `main.tf` — you may have accidentally deleted a resource block.

> **Never skip `plan`.** In this lab with three resources, the plan output is simple. In a real project with dozens of resources, `plan` is what prevents you from accidentally modifying or destroying something you did not intend to touch. Build the habit now.

**Step 12 — Apply: build the infrastructure**

```bash
terraform apply
```

Terraform shows the plan one more time and asks for explicit confirmation before making any changes to Azure.

When prompted, type the full word `yes` — then press Enter. Typing `y` alone will not work. Terraform requires the complete word `yes` as a deliberate safety mechanism.

Watch the output as Terraform works. Each resource shows `Creating...` followed by `Creation complete`. The Resource Group is created first, then the VNet (which depends on the RG), then the Subnet (which depends on the VNet). Terraform resolves the dependency order automatically.

You should see this when it finishes:
```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

Terraform has now written a `terraform.tfstate` file to your project folder. This is its record of everything it just created. Do not delete, move, or edit this file.

---

### Phase 4 — Verify in the Azure Portal

**Step 13 — Find your Resource Group**

1. Minimize Cloud Shell by clicking the minimize icon in the Cloud Shell toolbar
2. In the Azure portal top search bar, type `Resource groups` and select it
3. Find `rg-lab04-tf-[yourname]` in the list and click it
4. Inside the resource group you should see two resources: `vnet-terraform` and the subnet

**Step 14 — Verify the Virtual Network and Subnet**

1. Click `vnet-terraform` to open it
2. In the left menu, click **Subnets**
3. Confirm `snet-backend` appears with address prefix `10.0.1.0/24`

> **What this means:** You just deployed three Azure resources without clicking a single form. That configuration file you wrote is the complete source of truth for this environment. You can share it, version it in Git, and recreate it anywhere.

---

### Phase 5 — The Power of IaC: Add a Resource to a Live Environment

This phase demonstrates one of the most important properties of Terraform: it only changes what is different. You are about to add a Network Security Group to your already-running environment. Terraform will add it without touching the Resource Group, VNet, or Subnet that already exist.

**Step 15 — Reopen the editor**

Click the Cloud Shell restore icon in the portal toolbar to bring Cloud Shell back up, then run:

```bash
code main.tf
```

**Step 16 — Add the NSG resource block**

Scroll to the very bottom of the file — past the closing `}` of the subnet block. Add the following new block on a new line at the end. Do not modify any of the existing code.

```hcl
# ── 5. Network Security Group ────────────────────────────────────────────
# An NSG is a set of firewall rules that controls inbound and outbound traffic.
# This creates an empty NSG — rules would be added in a real deployment.
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

Save: `Ctrl + S` &nbsp;&nbsp; Close: `Ctrl + Q`

**Step 17 — Plan: watch Terraform isolate only the new change**

```bash
terraform plan
```

You should see:
```
Plan: 1 to add, 0 to change, 0 to destroy.
```

This is the key insight. The plan shows only `1 to add` — the NSG. Terraform compares your updated `main.tf` against the state file, sees that the Resource Group, VNet, and Subnet already exist and are unchanged, and correctly determines that only the NSG needs to be created. It will not rebuild or touch anything that does not need to change.

**Step 18 — Apply: add the NSG to the live environment**

```bash
terraform apply
```

Type `yes` and press Enter.

You should see:
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

Return to the Azure portal and refresh your resource group. You should now see four resources: the VNet, the subnet, and the new `nsg-web`.

---

### Phase 6 — Destroy: Clean Up Everything

When a lab is done, you want to remove every resource to avoid charges. One command handles it all.

**Step 19 — Run the destroy command**

```bash
terraform destroy
```

Terraform reads the state file, compiles the complete list of everything it has created, and shows you the destruction plan before doing anything.

Look for this line in the plan:
```
Plan: 0 to add, 0 to change, 4 to destroy.
```

The four resources are the Resource Group, VNet, Subnet, and NSG.

When prompted, type the full word `yes` — then press Enter.

You should see when it finishes:
```
Destroy complete! Resources: 4 destroyed.
```

> ⚠️ **Always use `terraform destroy` instead of deleting resources in the portal.** If you delete the resource group manually through the portal, the `terraform.tfstate` file still records that those resources exist. The next time you run `terraform plan`, Terraform will throw errors because it cannot find resources it believes are there. `terraform destroy` keeps your state file and your Azure environment perfectly in sync.

**Step 20 — Verify resources are gone**

In the Azure portal, navigate to **Resource Groups**. Confirm that `rg-lab04-tf-[yourname]` no longer appears in the list. If it still appears, wait 30 seconds and refresh.

---

## 🔧 Troubleshooting

| Error or Problem | Cause | Fix |
|---|---|---|
| "Resource Group already exists" | A resource group with this exact name already exists in your subscription | Option 1: Change the name in `main.tf` to something unique. Option 2: Delete the existing resource group in the portal first |
| `terraform: command not found` | Cloud Shell dropped to a session where Terraform is not loaded | Close Cloud Shell and reopen it from the portal toolbar — Terraform is pre-installed in every new session |
| Syntax error on line X | A missing closing brace `}`, a missing quote `"`, or an extra character was introduced when editing | Open the editor: `code main.tf`. Go to the line number shown. Every opening `{` needs a matching `}` |
| Plan shows `0 to add` | Terraform already created these resources and the state file records them as existing | Run `terraform destroy` first, then `apply` again to start fresh |
| `apply` fails partway through | A transient Azure API error or quota limit | Run `terraform apply` again — Terraform will skip resources that already exist and only retry what failed |
| Editor does not close with `Ctrl + Q` | Some browser key combinations intercept `Ctrl + Q` | Click the **X** button in the top-right corner of the editor panel instead |

---

## ❓ Knowledge Check

Test yourself before moving on. Try to answer these without looking at the lab:

1. What does `terraform init` download and why does it need to?
2. What is the difference between `terraform plan` and `terraform apply`?
3. What is the `terraform.tfstate` file and why should you never delete it manually?
4. Why did `terraform plan` show `1 to add` (not `4`) when you added the NSG in Phase 5?
5. Why should you use `terraform destroy` instead of deleting resources through the Azure portal?

---

## 📚 Key Concepts Learned

| Concept | Definition |
|---|---|
| **Infrastructure as Code (IaC)** | Managing cloud infrastructure through machine-readable configuration files rather than manual portal clicks |
| **Declarative infrastructure** | You describe the desired end state; Terraform figures out the steps to achieve it |
| **Terraform provider** | A plugin that gives Terraform the ability to interact with a specific cloud platform (Azure, AWS, GCP, etc.) |
| **`terraform.tfstate`** | Terraform's local record of every resource it has created — its source of truth for what exists |
| **Dependency resolution** | Terraform automatically determines the correct order to create resources based on references between them |
| **Idempotency** | Running `terraform apply` on an already-deployed environment makes no changes if nothing in the config changed |
| **`terraform plan`** | A dry-run preview that shows exactly what will change before any action is taken |

---

## ✅ Lab Completion Checklist

- [ ] Cloud Shell opened and set to **Bash** mode
- [ ] `terraform-lab` folder created and `main.tf` written with your name in the resource group name
- [ ] `terraform init` completed successfully — provider downloaded
- [ ] `terraform plan` showed `Plan: 3 to add, 0 to change, 0 to destroy`
- [ ] `terraform apply` completed — Resource Group, VNet, and Subnet visible in the portal
- [ ] NSG block added to `main.tf` and `terraform apply` showed `1 added, 0 changed, 0 destroyed`
- [ ] `terraform destroy` completed — `rg-lab04-tf-[yourname]` no longer visible in the portal

---

## 🧹 Clean Up Resources

If for any reason `terraform destroy` did not complete, manually clean up from the portal:

1. Go to **Resource Groups** in the Azure Portal
2. Click `rg-lab04-tf-[yourname]`
3. Click **Delete resource group**
4. Type the resource group name to confirm, then click **Delete**

> After a manual portal deletion, delete the `terraform.tfstate` file from your Cloud Shell folder (`rm terraform.tfstate`) to reset Terraform's state and avoid errors on future runs.

---

## 🔗 References

- [Terraform Azure Provider Documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [HashiCorp Terraform Get Started — Azure](https://developer.hashicorp.com/terraform/tutorials/azure-get-started)
- [Azure Cloud Shell Overview](https://learn.microsoft.com/en-us/azure/cloud-shell/overview)
- [Terraform State File Documentation](https://developer.hashicorp.com/terraform/language/state)

---

*Part of the Azure Cloud Fundamentals Lab Series — Lab 04 of N*
