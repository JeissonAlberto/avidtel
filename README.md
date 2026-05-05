# avidtel
scripts y servicios para copias de seguridad
# 📊 Proxmox Backup Dashboard PRO
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Bash](https://img.shields.io/badge/Shell-Bash%205.0+-blue.svg)](https://www.gnu.org/software/bash/)
[![Proxmox VE](https://img.shields.io/badge/Proxmox-VE%207/8-orange.svg)](https://www.proxmox.com/)

> 🛡️ Interactive Bash dashboard for secure Proxmox VE backup management. Auto-detects external disks, generates verified backups, supports zero-downtime migration to new servers, and includes built-in anti-error safeguards.

## ✨ Features
- 🔍 **Auto-Detect Mounts**: Scans for compatible external disks (`ext4/xfs/btrfs` >50GB free), safely ignores system partitions.
- 📦 **Snapshot Backups**: Uses `vzdump --mode snapshot` for hot backups of VMs & CTs without service interruption.
- 🔐 **Integrity Verification**: Automatic SHA256 checksum generation & post-backup validation.
- 🌐 **Migration Wizard**: Guided workflow to safely transfer & restore backups to a new Proxmox node.
- 🛡️ **Dry-Run Restore**: Preview restoration commands before execution to prevent ID/storage conflicts.
- 📋 **Audit Logging**: All actions logged to `/var/log/pve-backup-dashboard.log`.
- 📡 **Notifications**: Optional Telegram & Email alerts for backup success/failure.
- 🧹 **Auto-Rotation**: Configurable retention policy (default: 7 days).

## 📋 Prerequisites
- Proxmox VE 7.x or 8.x
- `root` access on the host node
- External storage formatted as `ext4`, `xfs`, or `btrfs`
- Optional: `rsync` (for migration), `mailutils`/`postfix` (for email), `curl` (for Telegram)

## 🚀 Quick Start
```bash
# 1. Clone the repository
git clone https://github.com/your-username/proxmox-backup-suite.git
cd proxmox-backup-suite

# 2. Make executable & run
chmod +x pve-backup-dashboard.sh
sudo ./pve-backup-dashboard.sh
