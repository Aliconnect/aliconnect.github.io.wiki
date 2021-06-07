# Setup Windows

<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Office-Word-Web-app' class='prev'><span>←</span> <small>Setup Office Word Web app</small></a><span> | </span><a href='Systeem-configuratie' class='next'><small>Systeem configuratie</small> <span>→</span></a></nav><!-- DOCGEN END -->

Toelichting Setup-Windows
<!-- DOCGEN START CHAPTER -->
## [Windows logo key  + R, type `shell:startup`, the](Setup-Windows-Auto-start-application)


 [Lees verder...](Setup-Windows-Auto-start-application)

## [Automatic reboot and reload control software](Setup-Windows-Automatic-reboot-and-reload)


## Configure automatic donwload of software. [Lees verder...](Setup-Windows-Automatic-reboot-and-reload)

## [Setup AimNode FTP](Setup-Windows-Server-FTP)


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
1. `Maken` [Lees verder...](Setup-Windows-Server-FTP)

## [Setup PHP Windows IIS Webserver](Setup-Windows-Server-IIS)


### Aanmaken Regels
1. Panel left
    1. Windows Defender Firewall ...
        1. `Regels voor binnenkomende verbindingen`
1. Panel right
    1. `Acties/Nieuwe regel`
    1. Selecteer `Poort`
    1. `Volgende`
    1. TBD [Lees verder...](Setup-Windows-Server-IIS)

## [Setup Windows SNMP Service](Setup-Windows-Server-SNMP-Service)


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
        1. Service: `alles aanvinken` [Lees verder...](Setup-Windows-Server-SNMP-Service)

## [Setup AimNode SSL](Setup-Windows-Server-SSL)


## Aanvraag certificaat
1. IIS
  1. Server-Certificaten
    1. Certificaat aanvraag maken
      1. Name properties
        1. Algemene naam: *.aliconnect.nl
        1. Organisatie: ALicon Systems B.V.
        1. Organisatie-eenheid: IT
        1. Plaats: Oosterbeek
        1. Provincie: Gelderland
        1. Land/regio: NL
      1. Cryptographic Service Provider Properties
        1. Cryptographic Service Provider: Microsoft RSA SChannel Cryptographic Provider
        1. Bit length: 2048
      1. File name
        1. `D:\aliconnect\cert\__aliconnect_nl.txt` [Lees verder...](Setup-Windows-Server-SSL)

## [What Are Symbolic Links?](Setup-Windows-Symbolic-Links)


This trick can be used for all sorts of things, including syncing any folder with programs like Dropbox, Google Drive, and OneDrive. [Lees verder...](Setup-Windows-Symbolic-Links)

## [Web.config](Setup-Windows-Web.config)


# Web.config
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<system.web>
		<compilation debug="true" targetFramework="4.0" />
	</system.web>
	<system.webServer>
		<httpErrors errorMode="Custom" existingResponse="Replace">
			<remove statusCode="400" subStatusCode="-1" /><error statusCode="400" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="401" subStatusCode="-1" /><error statusCode="401" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="402" subStatusCode="-1" /><error statusCode="402" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="403" subStatusCode="-1" /><error statusCode="403" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="404" subStatusCode="-1" /><error statusCode="404" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="405" subStatusCode="-1" /><error statusCode="405" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="406" subStatusCode="-1" /><error statusCode="406" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="409" subStatusCode="-1" /><error statusCode="409" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="412" subStatusCode="-1" /><error statusCode="412" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="422" subStatusCode="-1" /><error statusCode="422" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="424" subStatusCode="-1" /><error statusCode="424" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="500" subStatusCode="-1" /><error statusCode="500" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
			<remove statusCode="501" subStatusCode="-1" /><error statusCode="501" responseMode="ExecuteURL" path="/node_modules/@aliconnect/node/api/error.php" />
		</httpErrors>
		<rewrite>
			<rules>
				<rule name="api2" stopProcessing="true">
					<match url="api/|^oauth2(.*)" />
					<conditions>
						<add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
					</conditions>
					<action type="Rewrite" url="/index.php" appendQueryString="true" />
				</rule>
				<rule name="sitesIsFile" stopProcessing="true">
					<match url="(.+)" />
					<conditions>
						<add input="{HTTP_HOST}" pattern="^(.+?)\." />
						<add input="{DOCUMENT_ROOT}/sites/{C:1}/{R:1}" matchType="IsFile" />
					</conditions>
					<action type="Rewrite" url="/sites/{C:1}/{R:1}" appendQueryString="true" />
				</rule>
				<rule name="sitesIsDirectory" stopProcessing="true">
					<match url="(.*)" />
					<conditions>
						<add input="{HTTP_HOST}" pattern="(.*)\.(localhost|.*\..*)" />
						<add input="{DOCUMENT_ROOT}/sites/{C:1}/{R:1}/index.html" matchType="IsFile" />
					</conditions>
					<action type="Rewrite" url="/sites/{C:1}/{R:1}/index.html" appendQueryString="true" />
				</rule>
				<rule name="blockSecrets" patternSyntax="Wildcard" stopProcessing="true">
					<match url="(.*)secret(.*)" />
					<action type="CustomResponse" statusCode="403" statusReason="Forbidden: Access is denied." statusDescription="You do not have permission to view this directory or page using the credentials that you supplied." />
				</rule>
				<rule name="final" stopProcessing="true">
					<match url="(.*)" />
					<conditions>
						<add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
						<add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
					</conditions>
					<action type="Rewrite" url="/index.php" appendQueryString="true" />
				</rule>
			</rules>
		</rewrite>
		<security>
			<requestFiltering>
				<requestLimits maxAllowedContentLength="4294967295" />
			</requestFiltering>
		</security>
		<httpProtocol>
			<customHeaders>
				<clear />
			</customHeaders>
		</httpProtocol>
		<staticContent>
			<mimeMap fileExtension=".yml" mimeType="text/plain; charset=utf-8" />
			<mimeMap fileExtension=".yaml" mimeType="text/plain; charset=utf-8" />
		</staticContent>
	</system.webServer>
	<location path="sites">
		<system.webServer>
			<httpProtocol>
				<customHeaders>
					<add name="Access-Control-Allow-Origin" value="*" />
				</customHeaders>
			</httpProtocol>
		</system.webServer>
	</location>
	<location path="lib">
		<system.webServer>
			<httpProtocol>
				<customHeaders>
					<add name="Access-Control-Allow-Origin" value="*" />
				</customHeaders>
			</httpProtocol>
		</system.webServer>
	</location>
	<location path="shared">
		<system.webServer>
			<httpProtocol>
				<customHeaders>
					<add name="Access-Control-Allow-Origin" value="*" />
				</customHeaders>
			</httpProtocol>
			<handlers>
				<clear />
				<add name="StaticFile" path="*" verb="*" modules="StaticFileModule,DefaultDocumentModule,DirectoryListingModule" resourceType="Either" requireAccess="Read" />
			</handlers>
		</system.webServer>
	</location>
</configuration>
``` [Lees verder...](Setup-Windows-Web.config)

<!-- CHAPTER DOCGEN END --><!-- DOCGEN START --><nav class='doctop'><a href='Setup-Office-Word-Web-app' class='prev'><span>←</span> <small>Setup Office Word Web app</small></a><span> | </span><a href='Systeem-configuratie' class='next'><small>Systeem configuratie</small> <span>→</span></a></nav><!-- DOCGEN END -->

