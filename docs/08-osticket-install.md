# 08: osTicket Help Desk: Install on Windows 11 (IIS, PHP, MySQL)

## Goal
Stand up osTicket, an open-source help desk ticketing system, on a Windows 11 VM the way a help desk admin would: web server, PHP runtime, database, then lock it down. This is the base for practicing real ticket workflows (SLAs, departments, agents).

## 1. The VM
| Setting | Value |
|---|---|
| VM | 103 `osTicket` |
| OS | Windows 11 |
| Address | 192.168.1.24 |
| Access | RDP from my Mac (Windows App), local user `labadmin` |

Before installing anything I shut the VM down and took a Proxmox snapshot named `clean_win11`, so I can roll back to a clean Windows install in seconds.

![Snapshot list](img/08-snapshot.png)

## 2. Install files
I downloaded the course's install bundle inside the VM and extracted it to the Desktop:

| File | Purpose |
|---|---|
| PHPManagerForIIS_V1.5.0.msi | Manage PHP from inside IIS |
| rewrite_amd64_en-US.msi | IIS URL Rewrite module |
| php-7.3.8-nts-Win32-VC15-x86.zip | PHP runtime |
| VC_redist.x86.exe | Visual C++ runtime PHP needs |
| mysql-5.5.62-win32.msi | Database server |
| HeidiSQL_12.3.0.6589_Setup.exe | Database admin GUI |
| osTicket-v1.15.8.zip | The help desk app |

![Install files](img/08-install-files.png)

> These versions are old on purpose (they match the lab guide). In production I'd use current supported PHP and MySQL/MariaDB releases.

## 3. IIS with CGI
Enabled **Internet Information Services** and **World Wide Web Services → Application Development Features → CGI** in Windows Features. PHP runs through FastCGI, which is why CGI is required.

**Verification:** `http://127.0.0.1/` shows the IIS welcome page.

![IIS welcome page](img/08-iis-welcome.png)

## 4. PHP Manager and URL Rewrite
Installed both MSIs from the bundle.

**Verification:** both icons appear in IIS Manager at the server level.

![IIS modules](img/08-iis-modules.png)

## 5. PHP 7.3.8 and VC_redist
Extracted PHP directly into `C:\PHP` (not a subfolder) and installed the Visual C++ runtime.

**Verification:**
```powershell
Test-Path C:\PHP\php-cgi.exe   # True
C:\PHP\php.exe -v              # PHP 7.3.8
```

![PHP version](img/08-php-version.png)

## 6. MySQL 5.5.62
Typical install, then the configuration wizard: Standard Configuration, installed as a Windows service, lab-only root password.

**Verification:**
```powershell
Get-Service MySQL*   # Running
```

![MySQL service](img/08-mysql-service.png)

## 7. Register PHP in IIS
IIS Manager → PHP Manager → Register new PHP version → `C:\PHP\php-cgi.exe`, then `iisreset`.

**Verification:** PHP Manager shows version 7.3.8 and the executable path; `iisreset` reports a clean restart.

![PHP registered](img/08-php-registered.png)

## 8. Deploy osTicket and enable extensions
Copied the `upload` folder from the osTicket zip to `C:\inetpub\wwwroot` and renamed it `osTicket`. The installer at `http://localhost/osTicket/` flagged missing extensions:

![Installer before](img/08-installer-before.png)

In PHP Manager I enabled `php_imap`, `php_intl`, and `php_opcache`.

**Verification:** everything green except APCu (optional, not in the bundle).

![Installer after](img/08-installer-after.png)

## 9. Config file and database
```powershell
Rename-Item C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php ost-config.php
```
Temporarily gave `Everyone` Full Control on `ost-config.php` so the installer could write it (removed in cleanup).

![Config ACL](img/08-config-acl.png)

In HeidiSQL I connected as root and created the `osTicket` database.

![HeidiSQL database](img/08-heidisql-db.png)

Then I finished the web installer (help desk name, admin account, database details).

![Installed](img/08-installed.png)

## 10. Cleanup and hardening
```powershell
Remove-Item C:\inetpub\wwwroot\osTicket\setup -Recurse -Force
icacls C:\inetpub\wwwroot\osTicket\include\ost-config.php /reset
```
- Deleting `setup` stops anyone from rerunning the installer and overwriting the help desk.
- `icacls /reset` removes `Everyone: FullControl` and restores inherited permissions, so normal users and the web server (IIS_IUSRS) can only read the config file.

**Verification:** the ACL shows only Read & Execute for Users/IIS_IUSRS, and the staff panel at `http://localhost/osTicket/scp/` loads with no security warnings.

![Cleanup](img/08-cleanup.png)
![Staff dashboard](img/08-dashboard.png)

## Troubleshooting
### `http://localhost` returned 404 after enabling IIS
**Symptom:** the W3SVC service was Running and `iisstart.htm` existed, but every request returned 404.

**Diagnosis:**
```powershell
Get-WindowsOptionalFeature -Online | Where-Object {$_.FeatureName -like "IIS-*" -and $_.State -eq "Enabled"} | Select-Object FeatureName
```
Only `IIS-WebServerRole`, `IIS-WebServer`, `IIS-ApplicationDevelopment`, and `IIS-CGI` were on. The **Common HTTP Features** (Default Document, Static Content) were missing, so IIS had no way to serve a page.

**Fix:**
```powershell
Enable-WindowsOptionalFeature -Online -All -FeatureName IIS-DefaultDocument,IIS-StaticContent,IIS-HttpErrors,IIS-HttpLogging,IIS-RequestFiltering,IIS-ManagementConsole
```

![IIS fix](img/08-iis-fix.png)

### `php -v` printed nothing
The first run returned no output because the Visual C++ runtime wasn't installed yet. PHP is built against it and silently fails to start without it. After VC_redist finished, `php -v` worked.

### OPcache stayed red after enabling it
PHP Manager wrote `extension=php_opcache.dll`, but OPcache is a Zend extension and must be loaded with `zend_extension=`:
```powershell
(Get-Content C:\PHP\php.ini) -replace '^extension=php_opcache.dll','zend_extension=php_opcache.dll' | Set-Content C:\PHP\php.ini
iisreset
```

## What I learned
- Check what's actually installed (`Get-WindowsOptionalFeature`) instead of trusting the checkbox I thought I clicked.
- A 404 from a running service means the server answered; the problem is what it's allowed to serve, not the network.
- Silent failures often mean a missing dependency (VC++ runtime).
- Grant broad permissions only for the moment they're needed, then take them back.
- Snapshot before big changes.

## Next steps
- Post-install configuration: roles, departments, teams, agents, users, SLAs, help topics.
- Work real tickets through their lifecycle and document it (doc 09).
