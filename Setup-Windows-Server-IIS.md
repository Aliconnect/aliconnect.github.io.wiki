# Setup PHP Windows IIS Webserver

<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Server-FTP' class='prev'><span>←</span> <small>Setup Windows Server FTP</small></a><span> | </span><a href='Setup-Windows-Server-SNMP-Service' class='next'><small>Setup Windows Server SNMP Service</small> <span>→</span></a></nav><!-- DOCGEN END -->


### Aanmaken Regels
1. Panel left
    1. Windows Defender Firewall ...
        1. `Regels voor binnenkomende verbindingen`
1. Panel right
    1. `Acties/Nieuwe regel`
    1. Selecteer `Poort`
    1. `Volgende`
    1. TBD

## Setup server hoge prestatie
1. Run `Windows`+`R`: `powercfg.cpl`
1. Select Hoge prestaties

# Setup IIS Web Platform
1. https://www.microsoft.com/web/downloads/platform.aspx
1. Setup: `WebPlatformInstaller_x64_en-US.msi`

# Setup PHP 7.3.n
1. Zoek naar PHP 7.3
1. `Add`
1. `Install`

## If not installed

### Setup PHP Manager for IIS
1. download and run https://github.com/phpmanager/phpmanager/releases

# Setup URL Rewrite 2.1
1. Run `Windows`+`E`
1. download 2.1 https://www.iis.net/downloads/microsoft/url-rewrite
1. Run `Windows`+`R`: `rewrite_amd64.msi`
1. Complete Setup


# Setup Microsoft Drivers 5.8 (x64) for PHP v7.4 for SQL Server in IIS
1. Search for PHP v7.4
1. Add `Setup Microsoft Drivers 5.8 (x64) for PHP v7.4 for SQL Server in IIS`
1. Install

## If not working

1. https://docs.microsoft.com/en-us/sql/connect/php/download-drivers-php-sql-server?view=sql-server-ver15
1. Or directly download file on https://go.microsoft.com/fwlink/?linkid=2120362
1. Extract Files
1. Copy `php_sqlsrv_74_nts_x64.dll` to `C:\Program Files\PHP\v7.4\ext`

# Setup PHP ini file
1. `Windows`+`R` Run: `notepad` as administrator
1. Select folder: `c:\Program Files\PHP\{version}`
1. Change file type: `all files`
1. Open: `php.ini`

Change section `[WebPIChanges]`. Use created folder names
```
[AIM]
error_log="C:\aliconnect\webroot\log\php_errors.log"
upload_tmp_dir="C:\aliconnect\webroot\log\temp\"
session.save_path="C:\aliconnect\webroot\log\session\"
upload_max_filesize = 20M
session.cookie_samesite = Lax
memory_limit = -1
post_max_size = 20M
extension=php_sqlsrv_74_nts_x64.dll
extension=yaml
```

# Override mode voor handlers
Override mode staat standaard op Deny. Deze mode is nodig zodat de Web.config code werkt voor het blokkeren van executabel files in de shared folder.
1. `Windows`+`E` Open File Explorer
1. Locatie: `%windir%\System32\inetsrv\config\`
    1. Systeem vraagt wellicht of je toegang wilt tot deze map, bevestig dit
1. Open: `applicationHost.config` (met Atom of Notepad)
1. find `handlers`
1. Wijzig `Deny` naar `Allow` `<section name="handlers" overrideModeDefault="Allow" />`
1. find `GET`,
1. Change all instances to `GET,HEAD,POST in GET,HEAD,POST,PUT,DELETE,PATCH`
1. Save file `CTRL`+`S`
1. Close editor `ALT`+`F4`
1. Restart IIS

# Mime Type
1. Run `Windows`+`R`: `inetmgr.exe`
1. Folder `/Verbindingen/server`
1. Listitem `/IIS/MIME-typen`
1. Add MIME-type Extension: `md`, MIME-type: `text/plain`
1. Add MIME-type Extension: `gltf`, MIME-type: `model/gltf_binary`
1. Add MIME-type Extension: `glb`, MIME-type: `model/glb_binary`
1. Add MIME-type Extension: `3mf`, MIME-type: `model/3mf_binary`

# Default document
1. Run `Windows`+`R`: `inetmgr.exe`
1. Folder `/Connections/Sites/Website`
1. Listitem `/Home/Default Document`
1. Move `index.php` to the top of the list, atleast `index.html`

# Setup Default website
Voorkom DefaultAppPool probleem
1. Run `Windows`+`R`: `inetmgr.exe`
1. Folder `/Connections/Sites/Website`
1. `/Geavanceerde instellingen`
1. `/Procesmodel/Id`: `NetworkService`
1. `OK`

## Enable Basic Authentication on folder
### Setup Windows Server 2012
1. Add user in windows with password.
1. On the taskbar, click **Server Manager**.
1. In **Server Manager**, click the **Manage** menu, and then click **Add Roles and Features**.
1. In the **Add Roles and Features** wizard, click **Next**. Select the installation type and click **Next**. Select the destination server and click **Next**.
1. On the **Server Roles** page, expand **Web Server (IIS)**, expand **Web Server**
1. expand **Security**.
1. select **URL Authorization**.<br>
![URL Authentication](https://docs.microsoft.com/en-us/iis/configuration/system.webServer/security/authorization/index/_static/image2.png)
1. select **Basic Authentication**.<br>
![Basic Authorization](https://docs.microsoft.com/en-us/iis/configuration/system.webserver/security/authentication/basicauthentication/_static/image2.png)
1. Click **Next**.
1. On the **Select features** page, click **Next**.
1. On the **Confirm installation selections** page, click **Install**.
1. On the **Results** page, click **Close**.
### Setup IIS
1. Open your IIS manager
1. select the directory you want to protect.
1. Under the "IIS" section select **Authentication** / **Verificatie**.
1. **Disable Anonymous Auth**.
1. **Enable** the desired Auth method (usually **Basic Auth**) and it will be valid for this directory only.
1. Select **Authorisation** / **Authorisatie**
1. **Change** all users to the required User account.

Give that user Read, Execute, List Permissions on the directory needed, then login via the newly created user.


# YAML1

https://pecl.php.net/package/yaml/2.0.4/windows

[Kies PHP 7.3 NonThread Safe (NTS) x64](https://windows.php.net/downloads/pecl/releases/yaml/2.0.4/php_yaml-2.0.4-7.4-nts-vc15-x64.zip)

Kopieer uit zip php_yaml.zip naar C:\Program Files\PHP\v7.3\ext

Wijzig PHP.ini
Open notepad mbv `ctrl`+`r` met administrator rechten
Open `C:\Program Files\PHP\v7.3\php.ini`

```
[ExtensionList]
...
extension=yaml
```

```
[WebPIChanges]
error_log=D:\aliconnect\webroot\log\php_errors.log
upload_tmp_dir=D:\php\temp
session.save_path=D:\php\session
```


<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Server-FTP' class='prev'><span>←</span> <small>Setup Windows Server FTP</small></a><span> | </span><a href='Setup-Windows-Server-SNMP-Service' class='next'><small>Setup Windows Server SNMP Service</small> <span>→</span></a></nav><!-- DOCGEN END -->

