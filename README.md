# Arch Linux Installation Guides

<div align="center">

[![View Documentation](https://img.shields.io/badge/View-Documentation-blue?style=for-the-badge)](https://wgparch.github.io/arch-install/)

<img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white" alt="Arch Linux">
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white" alt="Bash">
<img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="License">

<br><br>

Meticulously documented, step-by-step bash scripts for installing Arch Linux on both BIOS/MBR and UEFI/GPT systems.

</div>

---

## 📖 Documentation & Installation

For full installation instructions, partitioning schemes, and post-installation steps, please visit the **[Official Documentation Website](https://wgparch.github.io/arch-install/)**.

## 📂 Repository Contents

This repository contains two distinct, fully tested installation reference scripts. Choose the one that matches your motherboard's firmware:

- **`arch-install_BIOS`**: For legacy BIOS systems using the MBR partition table.
- **`arch-install_EUFI`**: For modern UEFI systems using the GPT partition table.

> ⚠️ **Disclaimer:** These scripts are documented exactly as they were successfully deployed on my personal hardware. Always verify target drive paths (e.g., `/dev/sda` vs `/dev/nvme0n1`) and backup your data before running destructive commands like `dd` or `mkfs`.
