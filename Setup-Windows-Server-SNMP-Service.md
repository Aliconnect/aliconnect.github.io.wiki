# Setup Windows SNMP Service
<!-- DOCGEN START -->
Volgend artikel [Setup Windows Server SSL](Setup-Windows-Server-SSL)  
Voorgaand artikel [Setup Windows Server IIS](Setup-Windows-Server-IIS)  
Hoofd artikel [Setup-Windows](Setup-Windows)  
<!-- DOCGEN END -->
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
        1. Extern IP-Adres `Elk IP-adres`

## Windows Server 2012
1. Run `Programmas en onderdelen`
1. `Windows onderdelen in- of uitschakelen`
1. `/Type installatie`: `Installatie die opde functie ...`
1. `Volgende`
1. `/Selectie van de server`: select server
1. `Volgende`
1. Onderdelen: `SNMP-service`
1. `Volgende`
1. `Sluiten`
1. Run `Windows`+`R`: `services.msc` als administrator
1. Navigate to the properties of the `SNMP service`
1. Select `Automatic` as startup type. The service always runs, even after turning your computer off and on again.
1. For monitoring purposes, select all of the services on the `Agent` tab to have all SNMP values available. *Let op, eerst service afsluiten, anders zie je de tabs niet*
1. Eigenschappen van SNMP Service
    1. Tab `Beveiliging`
        1. Verificatie-trap verzetten
        1. SNMP-pakketten alleen van deze hosts accepteren: `localhost`
            1. Configuratie van de SNMP-Service
                1. Community-rechten: `ALLEEN-LEZEN`
                1. Comunity-naam: `public`
        1. SNMP-pakketten van een willekeurige host accepteren
    1. Tab 'Agent`
        1. Contactpersoon: `Naam`
        1. Locatie: `Plaats`
        1. Service: `alles aanvinken`

> For example, add the community name public with READ ONLY rights and accept SNMP packets from at least the address of your monitoring server

![Profile](https://aliconnect.nl/api/docs/images/mvankampen.jpg) <br> Max van Kampen <br> CEO, Founder, Alicon, Aliconnect <br> [max.van.kampen@alicon.nl](mailto:max.van.kampen@alicon.nl)
