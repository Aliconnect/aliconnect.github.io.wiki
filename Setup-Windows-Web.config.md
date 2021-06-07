# Web.config

<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Symbolic-Links' class='prev'><span>←</span> <small>Setup Windows Symbolic Links</small></a></nav><!-- DOCGEN END -->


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
```


<!-- DOCGEN START --><nav class='doctop'><a href='Setup-Windows-Symbolic-Links' class='prev'><span>←</span> <small>Setup Windows Symbolic Links</small></a></nav><!-- DOCGEN END -->

