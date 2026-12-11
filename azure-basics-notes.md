# Azure Basics Notes

Quick notes from the Azure stuff we did in CIS 350. We used Azure for some of our labs with Windows Server VMs.

## Core concepts

- Resource Group  -  a container that holds related Azure resources. Everything you create goes into one. Makes it easy to delete everything at once when you're done.
- Virtual Machine  -  a computer in the cloud basically. You pick the OS, size, and region. We used Windows Server for our labs.
- Region  -  where your resources physically live. Picking one close to you = less latency.
- Subscription  -  the billing container. We used student subscriptions through CSU.

## Azure Cloud Shell

Cloud Shell is a terminal built into the Azure portal. You can use Bash or PowerShell right in the browser. No need to install anything locally.

- Access it from the `>_` icon at the top of the Azure portal
- First time it asks you to create a storage account (for persisting your files)
- It has Azure CLI (`az`) pre-installed

Basic commands:
```bash
# List your resource groups
az group list --output table

# List VMs
az vm list --output table

# Start a VM
az vm start --resource-group myRG --name myVM

# Stop (deallocate) a VM
az vm deallocate --resource-group myRG --name myVM
```

## Creating a VM (the portal way)

1. Go to Virtual Machines in the portal
2. Click Create > Azure Virtual Machine
3. Pick your subscription, resource group (or make a new one)
4. Name it, pick a region
5. Pick an image (we used Windows Server 2022)
6. Pick a size (we used small ones since it was just labs)
7. Set up admin username and password
8. Under networking, the defaults usually work for basic labs. It creates a virtual network and NSG for you
9. Review + Create

## Network Security Groups (NSGs)

NSGs are basically firewall rules for Azure VMs. They control what traffic can reach your VM.

- Each rule has a priority (lower number = higher priority), direction (Inbound/Outbound), action (Allow/Deny), and port range
- By default, Azure blocks all inbound traffic except what you explicitly allow
- RDP (port 3389) usually needs to be allowed to connect to Windows VMs
- You can restrict source IPs so only your IP can RDP in  -  good practice

## Random stuff I kept forgetting

- Always stop/deallocate your VMs when you're done. If you just close the portal the VM keeps running and burning your credits. learned this one the expensive way
- Student subscription has a credit limit. Blow through it and everything gets shut down with no warning
- Deleting the resource group deletes everything inside it. easiest cleanup after a lab
- NSG rules are stateful  -  if you allow inbound, the response traffic is automatically allowed back out. that part's nice at least
