# Born2beRoot

[![Born2beRoot Banner](https://img.shields.io/badge/42-Project-blue?style=flat&logo=42&logoColor=white)](https://www.42.fr/)
[![System Admin](https://img.shields.io/badge/System_Admin-orange?style=flat)](https://en.wikipedia.org/wiki/System_administration)
[![Version](https://img.shields.io/badge/Version-4-green?style=flat)](https://example.com)

This project introduces you to system administration by setting up a virtual machine with strict rules.

## Table of Contents

- [Introduction](#introduction)
- [General Guidelines](#general-guidelines)
- [Mandatory Part](#mandatory-part)
  - [OS Selection and Setup](#os-selection-and-setup)
  - [Partitioning](#partitioning)
  - [SSH Configuration](#ssh-configuration)
  - [Firewall](#firewall)
  - [Hostname](#hostname)
  - [Password Policy](#password-policy)
  - [Sudo Configuration](#sudo-configuration)
  - [Monitoring Script](#monitoring-script)
- [Bonus Part](#bonus-part)
- [Submission](#submission)

## Introduction

This project aims to introduce you to the wonderful world of virtualization. You will create your first machine in VirtualBox (or UTM if you can’t use VirtualBox) using specific instructions. At the end of this project, you will be able to set up your own operating system while implementing strict rules.

## General Guidelines

- The use of VirtualBox (or UTM if you can’t use VirtualBox) is mandatory.
- You only have to submit a `signature.txt` file at the root of your repository. You must paste the signature of your machine’s virtual disk in it. See Submission for more information.
- The use of snapshots is prohibited.

## Mandatory Part

This project consists of setting up your first server by following specific rules.

### OS Selection and Setup

- Choose either the latest stable version of Debian (recommended for beginners) or Rocky (no testing/unstable versions).
- No graphical interface (e.g., X.org) is allowed; installing one will result in a grade of 0.
- For Rocky: SELinux must be running at startup with project-specific configurations (KDump is optional).
- For Debian: AppArmor must be running at startup.

### Partitioning

- Create at least 2 encrypted partitions using LVM. Example sizes should be determined to ensure proper operation while avoiding waste.

### SSH Configuration

- SSH service must run on port 4242.
- Root login via SSH must be disabled.
- A new account will be tested during defense.

### Firewall

- Configure UFW (Debian) or firewalld (Rocky) to allow only port 4242.
- Firewall must be active on startup.

### Hostname

- Set hostname to your login ending with 42 (e.g., `wil42`). It may need to be modified during evaluation.

### Password Policy

- Passwords expire every 30 days.
- Minimum 2 days between password changes.
- Warning 7 days before expiration.
- Minimum 10 characters, including uppercase, lowercase, and a number.
- No more than 3 consecutive identical characters.
- Must not include the username.
- Root password must also comply (7 unique characters not required for root).
- Change all passwords after configuration.

### Sudo Configuration

- Limit sudo authentication to 3 attempts.
- Display a custom error message for wrong passwords.
- Log all sudo actions (inputs and outputs) to `/var/log/sudo/`.
- Enable TTY mode.
- Restrict sudo paths (e.g., `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin`).

### Monitoring Script

- Create a `monitoring.sh` script in bash.
- Runs at startup, displays info every 10 minutes (use `wall`), with an optional banner.
- Must show:
  - OS architecture and kernel version.
  - Number of physical and virtual processors.
  - Available RAM and usage percentage.
  - Available storage and usage percentage.
  - CPU usage percentage.
  - Last reboot date/time.
  - LVM status.
  - Active TCP connections.
  - Number of users.
  - IPv4 and MAC addresses.
  - Number of sudo commands executed.
- Explain script during defense and demonstrate interruption (use `cron`).

## Bonus Part

- Set up partitions similar to the example structure.
- Configure a WordPress site with lighttpd, MariaDB, and PHP.
- Add a useful service (excluding NGINX/Apache2), justifying your choice during defense.
- Open additional ports as needed, updating UFW/firewalld rules.
- Bonus evaluated only if mandatory part is perfect.

## Submission

- Submit only `signature.txt` with the SHA1 hash of your `.vdi` (VirtualBox) or `.qcow2` (UTM) file.
  - Windows: `certUtil -hashfile rocky_serv.vdi sha1`
  - Linux: `sha1sum rocky_serv.vdi`
  - Mac M1: `shasum rocky.utm/Images/disk-0.qcow2`
  - MacOS: `shasum rocky_serv.vdi`
- Example output: `6e657c4619944be17df3c31faa030c25e43e40af`
- No snapshots or VM submission allowed; signature mismatch results in a grade of 0.
- Be prepared for minor modifications during defense.
