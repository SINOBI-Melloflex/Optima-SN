<div align="center">

<img src="assets/icon.png" alt="OptimaSN Logo" width="140">

# OptimaSN

### International Digital Inventory Management System
**Unlimited Products. Smarter Inventory. Complete Business Control.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/SINOBI-Melloflex/Optima-SN/releases/latest)
[![Version](https://img.shields.io/badge/Latest-v2.0.1-1fa35c?style=for-the-badge)](https://github.com/SINOBI-Melloflex/Optima-SN/releases/latest)
[![Linux](https://img.shields.io/badge/Linux-Coming%20Soon-f5a623?style=for-the-badge&logo=linux&logoColor=white)](#linux)
[![Demo](https://img.shields.io/badge/Live%20Demo-Online-7c3aed?style=for-the-badge)](https://optimasn.tail8cc524.ts.net/login)

### [Download for Windows](https://github.com/SINOBI-Melloflex/Optima-SN/releases/latest/download/OptimaSN-Setup-2.0.1.exe)  |  [View Live Demo](https://optimasn.tail8cc524.ts.net/login)  |  [Check Your License](https://sinobi-melloflex.github.io/Optima-SN-License/check/)

*Stock, sales, warranty, customer and vendor accounts, owner investment and cash, in one system on your own computer.*

</div>

---

## Contents

[Download](#download) | [Why OptimaSN](#why-optimasn) | [Features](#features) | [Screenshots](#screenshots) | [Requirements](#requirements) | [Install](#how-to-install-windows) | [First-time setup](#first-time-setup) | [Phones and other PCs](#use-from-phones-and-other-computers) | [Ports](#ports-and-network-access) | [Backups](#backups-and-your-data) | [Updates](#updates) | [License](#license-and-activation) | [Troubleshooting](#troubleshooting) | [Advanced](#advanced-troubleshooting-copy-and-paste) | [Update log](#update-log) | [Support](#support)

---

## Download

| Windows | Linux | Live Demo |
|:---:|:---:|:---:|
| Windows 10 or 11, 64-bit | Coming soon | Try it in your browser |
| **[Download Windows Installer](https://github.com/SINOBI-Melloflex/Optima-SN/releases/latest/download/OptimaSN-Setup-2.0.1.exe)** | In preparation | **[Open Live Demo](https://optimasn.tail8cc524.ts.net/login)** |

Everything needed is inside the installer. No internet connection is required to install.
[All versions and release notes](https://github.com/SINOBI-Melloflex/Optima-SN/releases/latest)

### Verify your download (recommended)

Download only from this page. Open PowerShell in the folder where the file was saved and run:

```powershell
Get-FileHash .\OptimaSN-Setup-2.0.1.exe -Algorithm SHA256
```

The result must match the value in `OptimaSN-Setup-2.0.1.exe.sha256.txt` on the [latest release page](https://github.com/SINOBI-Melloflex/Optima-SN/releases/latest). If it does not match, do not run the file. Files from any other website are not official.

---

## Why OptimaSN

| You need | OptimaSN gives you |
|---|---|
| Any kind of product | Universal inventory, not tied to one industry |
| Fast product entry | QR, barcode and camera scanning (phone, laptop or scanner) |
| Know your real profit | Each item keeps its own purchase cost |
| Control of money | Cash, customer dues, vendor payables, owner investment |
| Safe data | Data stays on your computer, automatic backups every 4 hours |
| Easy upkeep | One installer and one-click updates |

---

## Features

**Inventory and scanning**
- Universal product management for any product type
- QR code, barcode and camera scanning (desktop, laptop, phone)
- Stock-in, available stock, sold quantities, inventory value
- Low-stock and out-of-stock alerts
- No-QR products (quantity or meter) with per-lot cost

**Sales, purchases and warranty**
- Sales with invoices and full history
- Cash and credit purchases
- Warranty saved at sale, shown on invoices, searchable on the Check page
- Returns, refunds and replacements with reasons and history

**Accounts and money**
- Customer ledger, due collection, receivables
- Vendor ledger, vendor payments, payables
- Cash received, cash paid and current cash position
- Operational costs and expense categories
- Owner Investment (direct and due, repayment, complete) with an Owner Capital card
- Payment source choice (cash in hand or owner investment) on Stock In, vendor payments, operational costs and Excel import

**Analytics and administration**
- Dashboard: sales, profit, stock value, dues, payables, trends, top sellers
- Users, roles, permissions and activity logs
- Automatic backups, built-in updates, network address page

**Built for many businesses:** ISP and networking equipment, electronics, computers and IT, mobile devices, office supplies, hardware, wholesale and retail.

---

## Screenshots

<div align="center">

**Main Dashboard**<br>
<img src="assets/screenshots/dashboard-overview.png" alt="Main Dashboard" width="85%">

**Money Position and Operational Costs**<br>
<img src="assets/screenshots/money-and-operational-costs.png" alt="Money Position and Operational Costs" width="85%">

**Returns and Refunds**<br>
<img src="assets/screenshots/returns-and-refunds.png" alt="Returns and Refunds" width="85%">

**Sales and Inventory Overview**<br>
<img src="assets/screenshots/sales-and-inventory.png" alt="Sales and Inventory Overview" width="85%">



</div>

---

## Requirements

- Windows 10 or Windows 11, 64-bit
- Administrator rights once, during installation
- About 500 MB free disk space, plus room for data and backups
- A modern browser: Chrome, Edge or Firefox
- Internet only for license activation and update checks
- For phones and other computers: same Wi-Fi or network

---

## How to install (Windows)

1. Click **Download Windows Installer** above.
2. Double-click the file and accept the administrator prompt. Follow the wizard. The default folder is `C:\Program Files\OptimaSN`, and you can choose another.
3. Wait until it finishes. OptimaSN starts in the background and starts again every time Windows starts.
4. Open your browser and go to **http://localhost:4015**, or use the desktop shortcut.
5. Create your admin account, then enter your license key.

> **"Windows protected your PC"?** Click **More info**, then **Run anyway**. This appears for new software that is not yet widely downloaded.

### Uninstall
Windows Settings, Apps, Installed apps, OptimaSN, Uninstall. Copy your backup folder somewhere safe first.

---

## First-time setup

1. Open `http://localhost:4015` on the OptimaSN computer.
2. Create the admin account with a strong password.
3. Activate your license key.
4. Add categories and products.
5. Create staff users and roles on the Users page.
6. Open the **System** page and note the network address for phones and other PCs.
7. Copy your backup folder to another disk or USB drive regularly.

---

## Use from phones and other computers

1. Put the other device on the same Wi-Fi or network.
2. On the OptimaSN computer open **System** and find the network address.
3. Type that address in the other device's browser and log in.

**Phone camera scanning:** phones allow the camera only on secure pages. Use the secure (https) address on the System page. The browser shows a certificate warning the first time because the certificate is made on your own computer. Continue, and the camera works.

Keep the OptimaSN computer on. Other devices connect only while it is running.

---

## Ports and network access

| Port | Used for |
|---|---|
| 4015 | Main web address. On the installed computer use `http://localhost:4015` |
| 4016, 80, 443 | Local-network secure (https) access and phone camera scanning |

The installer opens these ports in Windows Firewall for local addresses only (10.x.x.x, 172.16-31.x.x, 192.168.x.x). They are not opened to the public internet.

---

## Backups and your data

- All data is stored on your computer in the `data` folder inside the installation folder.
- A database backup is made automatically every 4 hours.
- Backups go to the folder chosen during installation. Default: `C:\ProgramData\OptimaSN\Backups`.
- The System page shows database health and has a **Sync Backup** button.
- Copy backups to another disk or USB drive regularly. A backup on the same disk does not help if that disk fails.

---

## Updates

1. Open **System** inside OptimaSN.
2. Press **Check for Update**.
3. If a new version exists, press **Install update**. The app updates and restarts.

Your data, license and backups are never touched by an update.

---

## License and activation

OptimaSN runs with a license key from your supplier. Enter it on the activation page the first time you open the app. The license is checked online, and the app keeps working for up to 7 days if the internet is down.

- Check your license: [License Check page](https://sinobi-melloflex.github.io/Optima-SN-License/check/)
- Renew or extend: contact your supplier

---

## Linux

Coming soon. The Linux version is in preparation and is not available yet. Until then use OptimaSN on Windows or try the [Live Demo](https://optimasn.tail8cc524.ts.net/login) in any browser, including Linux.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `localhost:4015` does not open | Wait 30 seconds after install or Windows start, then refresh. If still closed, restart the computer. |
| Phone or other PC cannot connect | Same Wi-Fi, use the address on the System page (not localhost), OptimaSN computer must be on and awake. |
| Phone camera does not open | Use the secure (https) address and accept the certificate warning once. |
| "Windows protected your PC" | More info, then Run anyway. Only for the file from this page. |
| License not accepted | Check internet, check the key on the License Check page, then contact your supplier. |
| Update changed nothing | The app must restart. Run block 2 below, then press Ctrl+F5 in the browser. |
| Move to a new computer | Copy your backup folder, install there, contact your supplier for the license. |

---

## Advanced troubleshooting (copy and paste)

Open **PowerShell as Administrator** (right-click Start, Windows PowerShell (Admin)). Paste one block at a time.

### 1. Health check (reads only, changes nothing)

```powershell
$k = Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue | Where-Object { $_.DisplayName -match 'Optima' } | Select-Object -First 1
$dir = $k.InstallLocation
Write-Host "Installed: $($k.DisplayName) $($k.DisplayVersion)"
Write-Host "Folder   : $dir"
Write-Host "`n--- Running OptimaSN process ---"
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Where-Object { $_.ExecutablePath -like "$dir*" } | Select-Object ProcessId, CreationDate
Write-Host "`n--- Ports (4015 must be listed) ---"
Get-NetTCPConnection -State Listen -LocalPort 4015,4016,80,443 -ErrorAction SilentlyContinue | Select-Object LocalPort, OwningProcess
Write-Host "`n--- Website answer ---"
try { (Invoke-WebRequest 'http://localhost:4015/login' -UseBasicParsing -TimeoutSec 10).StatusCode } catch { "NO ANSWER: $($_.Exception.Message)" }
Write-Host "`n--- Scheduled tasks ---"
Get-ScheduledTask | Where-Object { $_.TaskName -match 'Optima' } | Select-Object TaskName, State
Write-Host "`n--- Free disk space (GB) ---"
Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
Write-Host "`n--- Last server log lines ---"
Get-ChildItem $dir -Recurse -Include server.log,err.log -ErrorAction SilentlyContinue | ForEach-Object { "## " + $_.FullName; Get-Content $_.FullName -Tail 15 }
Write-Host "`n--- Latest backups ---"
Get-ChildItem "$dir\data\backups","C:\ProgramData\OptimaSN\Backups" -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 5 FullName, LastWriteTime
```

Send the full result to your supplier if the problem continues.

### 2. Restart OptimaSN

```powershell
$k = Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue | Where-Object { $_.DisplayName -match 'Optima' } | Select-Object -First 1
$dir = $k.InstallLocation
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Where-Object { $_.ExecutablePath -like "$dir*" } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
Start-Sleep -Seconds 10
Get-ScheduledTask | Where-Object { $_.TaskName -match 'Optima' } | Start-ScheduledTask
Start-Sleep -Seconds 15
try { "Website status: " + (Invoke-WebRequest 'http://localhost:4015/login' -UseBasicParsing -TimeoutSec 10).StatusCode } catch { "Still not answering. Restart the computer, then run the health check." }
```

### 3. Port 4015 is used by another program

```powershell
$c = Get-NetTCPConnection -LocalPort 4015 -State Listen -ErrorAction SilentlyContinue
if ($c) { Get-Process -Id $c.OwningProcess | Select-Object Id, ProcessName, Path } else { "Port 4015 is free" }
```

### 4. Windows Firewall rules

```powershell
Get-NetFirewallRule | Where-Object { $_.DisplayName -match 'Optima' } | Select-Object DisplayName, Enabled, Direction, Action
```

### 5. Copy your data to a safe place (before any update or repair)

```powershell
$k = Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue | Where-Object { $_.DisplayName -match 'Optima' } | Select-Object -First 1
$dst = "$env:USERPROFILE\Desktop\OptimaSN_data_copy_" + (Get-Date -Format yyyyMMdd_HHmmss)
robocopy "$($k.InstallLocation)\data" $dst /E /R:1 /W:1 /NFL /NDL /NJH /NJS | Out-Null
Write-Host "Data copied to: $dst" -ForegroundColor Green
```

### 6. Restore a backup

1. Stop OptimaSN (run block 2, but only the first three lines).
2. Find the backup in `data\backups\pre-upgrade-(date)` or in `C:\ProgramData\OptimaSN\Backups`.
3. Copy `optimasn.db` (and `optimasn.db-wal`, `optimasn.db-shm` if present) into the `data` folder, replacing the current ones.
4. Start OptimaSN again (run block 2).

### 7. Verify your download

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\OptimaSN-Setup-2.0.1.exe" -Algorithm SHA256
```

---

## Update log

**2026-11-29**
- Owner Investment module (direct and due investments, repayment, complete) with an Owner Capital card on the admin dashboard.
- Payment source choice (cash in hand or owner investment) on Stock In, vendor payments, operational costs and Excel import.
- Accounting: stock value and profit use each item's own purchase cost; no-QR (quantity/meter) stock uses per-lot cost.
- No-QR products: warranty saved at sale, shown on invoices, searchable on the Check page.
- Dashboard, sales page and CSV exports include no-QR sales.
- Excel import: blank payment means due; paid rows require a money source.
- Safer updates: automatic backup and rollback before every change, stronger warning on Undo.

---

## Support

For technical support, project inquiries, feature discussions or collaboration, contact the OptimaSN project team or [open an issue](https://github.com/SINOBI-Melloflex/Optima-SN/issues).

<div align="center">

**OptimaSN** - Unlimited Products. Unlimited Possibilities. One Platform. Complete Inventory Control.

Created with dedication by **SD SIFAT**

[Download for Windows](https://github.com/SINOBI-Melloflex/Optima-SN/releases/latest/download/OptimaSN-Setup-2.0.1.exe) | Linux (coming soon) | [Live Demo](https://optimasn.tail8cc524.ts.net/login) | [License Check](https://sinobi-melloflex.github.io/Optima-SN-License/check/)

(c) OptimaSN. All Rights Reserved.

</div>