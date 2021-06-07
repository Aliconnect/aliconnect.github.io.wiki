# Setup AimNode FTP

<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Automatic-reboot-and-reload' class='prev'><span>←</span> <small>Setup Windows Automatic reboot and reload</small></a><span> | </span><a href='Setup-Windows-Server-IIS' class='next'><small>Setup Windows Server IIS</small> <span>→</span></a></nav><!-- DOCGEN END -->


## Setup Windows FTP gebruiker
1. `Windows`+`R` Run: `compmgmt.msc`
1. Folder `Systeemwerkset\Lokale gebruikers en groepen\Gebruikers`
1. Right click list: `Nieuw gebruiker…`
1. Gebruikersnaam: `Aim`
1. Volledige naam: `Aim`
1. Beschrijving: `Aim Gebruiker`
1. Wachtwoord: `{zie wachtwoordlijst}`
1. Gebruiker moet wachtwoord bij volgende aanmelding wijzigen: `no`
1. Wachtwoord verloopt nooit: `yes`
1. `Maken`


# Setup IIS

## Setup FTP Site
1. Run `Windows`+`R`: `inetmgr.exe`
1. Folder `/Connections/Sites/Website`
1. Right cick list panel
1. `FTP-site toevoegen`
    1. Site-informatie
        1. FTP-sitenaam: `aim`
        1. Fysiek-pad: `D:\aim`
    1. Binding- en SSL-instellingen
        1. FTP-site automatisch starten: `on`
        1. SSL: `Geen SSL`
    1. `Volgend`
    1. `Voltooien`

![Profile](https://aliconnect.nl/api/docs/images/mvankampen.jpg) <br> Max van Kampen <br> CEO, Founder, Alicon, Aliconnect <br> [max.van.kampen@alicon.nl](mailto:max.van.kampen@alicon.nl)


<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Automatic-reboot-and-reload' class='prev'><span>←</span> <small>Setup Windows Automatic reboot and reload</small></a><span> | </span><a href='Setup-Windows-Server-IIS' class='next'><small>Setup Windows Server IIS</small> <span>→</span></a></nav><!-- DOCGEN END -->

