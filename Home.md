# # Nexura Security # Nexura Security - Basic Setup & Getting Started Guide

Welcome to the official Nexura Security documentation! This guide helps you install, configure, and get maximum protection for your WordPress website in under 5 minutes.

---

## System Requirements

Before installing, ensure your hosting environment meets the minimum requirements:
- **WordPress Version:** 5.8 or higher (Tested up to WordPress 7.1)
- **PHP Version:** 7.4 or higher (PHP 8.1+ recommended)
- **Database:** MySQL 5.7+ or MariaDB 10.3+
- **Web Server:** Apache, Nginx, LiteSpeed, or IIS

---

## Installation

### Option 1: Via WordPress Admin (Recommended)
1. Log in to your WordPress Admin dashboard (`/wp-admin`).
2. Go to **Plugins > Add New Plugin**.
3. In the search bar, type `Nexura Security`.
4. Click **Install Now**, then click **Activate**.

### Option 2: Via ZIP Upload
1. Download the latest release `.zip` from GitHub Releases or WordPress.org.
2. Go to **Plugins > Add New Plugin > Upload Plugin**.
3. Choose the `.zip` file and click **Install Now**.
4. Click **Activate Plugin**.

---

## Quick Start: 3-Step Initial Setup

Once activated, follow these 3 quick steps to secure your website immediately:

### Step 1: Run Your First Malware Scan
1. Go to **Nexura Security > Malware Scan** in your WordPress sidebar.
2. Click **Start Deep Scan**.
3. Nexura uses a lightweight micro-batch scanner that inspects core files, themes, plugins, and uploads without slowing down your server.
4. Review the **Issues Detected** table for any suspicious files, backdoors, or trojans.

### Step 2: One-Click Security Hardening
1. Go to **Nexura Security > Hardening**.
2. Enable recommended hardening policies:
   - **Disable File Editing:** Prevents attackers from modifying PHP files via the admin dashboard.
   - **Prevent PHP Execution in Uploads:** Blocks rogue web shells planted in media directories.
   - **Block XML-RPC Attacks:** Eliminates amplification attacks and botnet brute-force scans.
   - **Hide WordPress Version:** Obscures version details to protect against targeted automated CVE scans.

### Step 3: Enable Login & Brute-Force Defense
1. Navigate to **Nexura Security > Login Security**.
2. Set Max Login Attempts (default: 5) and Lockout Duration.
3. Add your current IP address to the **IP Whitelist** to ensure you never get locked out.
4. Enable **Two-Factor Authentication (2FA)** under **2FA Settings** for administrator accounts using Google Authenticator, Authy, or any TOTP app.

---

## Key Features Overview

- **Reinfection Guard:** Analyzes persistence mechanisms (hidden MU-plugins, rogue drop-ins, unauthorized uploads scripts, WP-Cron hooks) to eliminate recurring malware.
- **Web Application Firewall (WAF):** Inspects incoming HTTP requests for SQLi, XSS, and remote code execution exploits before WordPress core loads.
- **File Integrity Monitoring (FIM):** Compares your core files with clean WordPress.org repository hashes to detect unauthorized tampering.
- **Security Audit Logs:** Comprehensive event tracking of user logins, role modifications, and critical system events.

---

## Need Help?
- **Report Issues:** GitHub Issues
- **Website & Documentation:** nexurasecurity.com