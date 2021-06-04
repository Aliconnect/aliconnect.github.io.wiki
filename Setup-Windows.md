# Setup-Windows
<!-- DOCGEN START -->
Volgend artikel [Systeem configuratie](Systeem-configuratie)  
Voorgaand artikel [Setup Office Word Web app](Setup-Office-Word-Web-app)  
Hoofd artikel [Setup](Setup)  
<!-- DOCGEN END -->
Toelichting Setup-Windows
<!-- CHAPTER START -->
## [Windows logo key  + R, type `shell:startup`, the](Setup-Windows-Auto-start-application)

`shell:common startup` all users
 [Lees verder...](Setup-Windows-Auto-start-application)

## [Automatic reboot and reload control software](Setup-Windows-Automatic-reboot-and-reload)

A node server or controller can be configured to load the control software at boot. Th controller can also be rebooted remotely so it wil load the most recent version of the software. [Lees verder...](Setup-Windows-Automatic-reboot-and-reload)

## [Setup AimNode FTP](Setup-Windows-Server-FTP)

# Setup Windows [Lees verder...](Setup-Windows-Server-FTP)

## [Setup PHP Windows IIS Webserver](Setup-Windows-Server-IIS)

## Setup Windows Firewall
1. Run `Windows`+`R`: `wf.msc`
1. Setup binnenkomende berichten voor
1. Aanmaken regel `WSS`
    1. `Protocollen en poorten`
        1. Type protocol: `TCP`
        1. Lokale poorten: `81,82,444,445, 1883, 1884, 8443, 8444, 161, 162`
        1. Externe poorten: `Alle Poorten` [Lees verder...](Setup-Windows-Server-IIS)

## [Setup Windows SNMP Service](Setup-Windows-Server-SNMP-Service)

## Setup Windows Firewall
1. Run `Windows`+`R`: `wf.msc`
1. Setup binnenkomende berichten voor
1. Aanmaken regel `SNMP`
    1. `Protocollen en poorten`
        1. Type protocol: `UDP`
        1. Lokale poorten: `161, 162`
        1. Externe poorten: `Alle Poorten`
1. Selecteer `SNMP Service (UDP In)`
1. Eigenschappen SNMP Service (UDP In)
    1. Bereik
        1. Lokaal IP-Adres: `Elk IP-adres`
        1. Extern IP-Adres `Elk IP-adres` [Lees verder...](Setup-Windows-Server-SNMP-Service)

## [Setup AimNode SSL](Setup-Windows-Server-SSL)

# Setup Windows [Lees verder...](Setup-Windows-Server-SSL)

## [What Are Symbolic Links?](Setup-Windows-Symbolic-Links)

For example, let’s say you have a program that needs its files at C:\Program. You’d really like to store this directory at D:\Stuff, but the program requires that its files be at C:\Program. You could move the original directory from C:\Program to D:\Stuff, and then create a symbolic link at C:\Program pointing to D:\Stuff. When you relaunch the program, it will try to access its directory at C:\Program. Windows will automatically redirect it to D:\Stuff, and everything will just work as if it were in C:\Program. [Lees verder...](Setup-Windows-Symbolic-Links)

## [Web.config](Setup-Windows-Web.config)

- `{CACHE_URL}` `http://dms.aliconnect.nl:80/js/dms.js`
- `{DOCUMENT_ROOT}` `C:\\aliconnect\\webroot`
- `{HTTP_URL}` `js/dms.js`
- `{HTTP_HOST}` `dms.aliconnect.nl`
- `{PATH_INFO}` `js/dms.js`
- `{PATH_TRANSLATED}` `C:\\aliconnect\\webroot\\js\\dms.js`
- `{QUERY_STRING}` `par1=1`
- `{REQUEST_FILENAME}` `C:\\aliconnect\\webroot\\js\\dms.js`
- `{REQUEST_URI}` `/js/dms.js`
- `{SCRIPT_FILENAME}` `C:\\aliconnect\\webroot\\js\\dms.js`
- `{SCRIPT_NAME}` `/js/dms.js`
- `{SCRIPT_TRANSLATED}` `\\\\?\\C:\\aliconnect\\webroot\\js\\dms.js`
- `{UNENCODED_URL}` `/js/dms.js`
- `{URL}` `/js/dms.js`
- `{URL_PATH_INFO}` ``
- `{APP_POOL_ID}` `DefaultAppPool`
- `{APPL_MD_PATH}` `LM/W3SVC/1/ROOT`
- `{APPL_PHYSICAL_PATH}` `C:\\aliconnect\\webroot\\`
- `{GATEWAY_INTERFACE}` `CGI/1.1`
- `{SERVER_SOFTWARE}` `Microsoft-IIS/10.0`
- `{SSI_EXEC_DISABLED}` `` [Lees verder...](Setup-Windows-Web.config)

<!-- CHAPTER END -->