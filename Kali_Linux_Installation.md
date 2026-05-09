
## Objective
- This documentation outlines the deployment of a Kali Linux virtual machine using VirtualBox
 as the hypervisor platform on a Windows host operating system.

## Prerequisites
- Laptop with virtualization support enabled  
- Stable Internet connection
- VirualBox hypervisor installed
- Kali Linux ISO

## Step 1: Install VirtualBox
- Launch a web browser.
- Search the official VirtualBox by Oracle website.
- Download latest version for Windows OS
- Accept and download the VirtualBox Extension Pack
- Execute the installer and complete the installation process.

## Step 2: Download the Kali Linux ISO 
- Get Kali from the official Kali Linux website.
- Download the latest Installer ISO image.

## Step 3: Configure the Virtual Machine
- Open VirtualBox
- Select New to create a virtual machine instance.
- Assign the virtual machine name: Kali Linux.
- Set the operating system type to Linux.
- Select the version: Debian (64-bit).
- Allocate the preferred memory (RAM) capacity.
- Create and configure a virtual hard disk.
### Step 3.5: Install VirtualBox Extension Pack
- Double click the downloaded extension pack
- Accept the license agreement and complete installation.

### Step 4: Mount the Kali Linux ISO
- Access the virtual machine Settings.
- Navigate to the Storage configuration tab.
- Mount the downloaded Kali Linux ISO image as the boot media.

### Step 5: Install Kali Linux
- Power on and configure the virtual machine.
- Go to Expert tab in Settings
- Change Shared Clipboard and Drag-and-Drop to Bidirectional under General Features
- Select System then adjust base memory minimum of 2gb 
- Proceed to Network, choose Bridged Adapter to have separate IP Address to VM 
- Complete by leaving the others by defaut

### Step 6: Initial System Boot and Verification
- Start the newly installed VM
- Run "sudo apt update" and "sudo apt upgrade" on the terminal
- Reboot the virtual machine after 
- Validate network connectivity and system functionality.
