# Setup Windows SNMP Service

<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Server-IIS' class='prev'><span>←</span> <small>Setup Windows Server IIS</small></a><span> | </span><a href='Setup-Windows-Server-SSL' class='next'><small>Setup Windows Server SSL</small> <span>→</span></a></nav><!-- DOCGEN END -->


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


<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Server-IIS' class='prev'><span>←</span> <small>Setup Windows Server IIS</small></a><span> | </span><a href='Setup-Windows-Server-SSL' class='next'><small>Setup Windows Server SSL</small> <span>→</span></a></nav><!-- DOCGEN END -->

