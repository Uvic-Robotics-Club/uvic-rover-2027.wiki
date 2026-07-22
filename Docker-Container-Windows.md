# Docker Container Setup (Windows 10/11 + WSL2 Ubuntu 24.04)

This page documents the complete, validated setup for running our ROS2 Jazzy devcontainer on Windows 10/11 using Ubuntu 24.04 on WSL2, with working USB serial passthrough and GUI applications.

---
## Prerequisites
### Windows requirements
- Windows 10/11 (admin access recommended)
- Internet connection
- Ubuntu 24.04 installed as a WSL2 distro

### Install these tools on Windows
- Visual Studio Code (VS Code)
- VS Code extensions:
 - Remote - WSL
 - Dev Containers
- usbipd-win (USB passthrough to WSL)
- VcXsrv (X server for GUI apps)
---
## 1) Install WSL Ubuntu 24.04
Open **PowerShell (Admin)** and enable WSL:
```powershell
wsl --install --no-distribution
```
Then install Ubuntu 24.04 specifically:
```powershell
wsl --install -d Ubuntu-24.04
```
Verify WSL2 and distro presence:
```powershell
C:\Users\admin>wsl -l -v
  NAME              STATE           VERSION
* Ubuntu-24.04      Running         2
```
In case the version is 1, switch to 2 by:
```powershell
wsl --set-version Ubuntu-24.04 2
```
### What these commands do
- `wsl --install --no-distribution`: enables the WSL feature and required components without installing a default distro.
- `wsl --install -d Ubuntu-24.04`: installs Ubuntu 24.04 LTS specifically, so you don't end up with whatever the current Microsoft-Store default happens to be.
- `wsl -l -v`: lists installed WSL distros and shows their WSL version (1 or 2).
---
