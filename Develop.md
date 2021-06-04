# Develop
<!-- DOCGEN START -->
Voorgaand artikel [Learn](Learn)  
Hoofd artikel [Home](Home)  
<!-- DOCGEN END -->

<!-- CHAPTER START -->
## [Develop-Learn](Develop-Learn)

Toelichting Develop-Learn [Lees verder...](Develop-Learn)

## [Get started](Develop-Get-started)

1. [Login on aliconnect](https://login.aliconnect.nl)
1. [Create personal domain](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/register_your_personal_domain/)
1. [Create api-key](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/get_access_without_a_user/get_api_key/)
1. Setup a NodeJS Web server [Lees verder...](Develop-Get-started)

## [login](Develop-Javascript-Aliconnect-Login-2)

```html
<!DOCTYPE html>
<html>
<head>
  <title>App</title>
  <script type="text/javascript" src="https://aliconnect.nl/v1/api/js/aim_debug.js"></script>
  <script> [Lees verder...](Develop-Javascript-Aliconnect-Login-2)

## [Login Local](Develop-Javascript-Aliconnect-Login)

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Login Local</title>
  <script type="text/javascript"
          src="../../api/js/aim_debug.js"
          ws-url="wss://aliconnect.nl:444"
          translate="nl"
          client-url="https://aliconnect.nl/api/"
          libraries=""
          scope1="name email"
          callback="init"
  ></script>
</head>
<body>
  <div>
    <button onclick="signIn()">login</button>
    <button onclick="signOut()">logout</button>
    <span id="username"></span>
  </div>
  <div>
    <button onclick="signInCustomer()">login customer</button>
  </div>
  <div>
    <button onclick="requestDataFromCustomer()">request data from customer 265090</button>
  </div>
  <main id="main"></main>
  <script>
  /** js start **/
  /** js end **/
  </script>
</body>
</html>
``` [Lees verder...](Develop-Javascript-Aliconnect-Login)

## [Javascript Cloud Mailer](Develop-Javascript-Cloud-Mailer)

Javascript Cloud Mailer [Lees verder...](Develop-Javascript-Cloud-Mailer)

## [Javascript Cloud Printer](Develop-Javascript-Cloud-Printer)

Javascript Cloud Printer [Lees verder...](Develop-Javascript-Cloud-Printer)

## [Form Input Draw](Develop-Javascript-Form-Input-Draw)

Form Input Draw [Lees verder...](Develop-Javascript-Form-Input-Draw)

## [Develop-Javascript-Notification](Develop-Javascript-Notification)


```html
<!DOCTYPE html>
<html>
<head>
	<title>Notification</title>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<link rel="stylesheet" href="/lib/css/aim.css" />
	<link rel="stylesheet" href="/lib/css/icon.css" />
	<script type="text/javascript" charset="UTF-8" src="https://aliconnect.nl/api/js"></script>
	<script type="text/javascript" charset="UTF-8" src="/lib/js/aim.js"></script>
	<script type="text/javascript" charset="UTF-8" src="/lib/js/app.js"></script>
</head>
<body class="row aim om bg" view="rows">
	<div id="navtop" class="row top bar noselect np"></div>
	<nav id="navleft" class="col aco noselect np"></nav>
	<div class="seperator noselect"></div>
	<nav id="navtree" class="col aco atv noselect np"></nav>
	<div class="noselect seperator"></div>
	<div id="collist" class="row aco alv"></div>
	<div right class="noselect seperator"></div>
	<div id="colpage" class="col aco apv printcol">
		<button id="notification1">Notification 1 from this app</button>
		<button id="notification2">Notification 2 from this app, actions</button>
	</div>
	<div id="colinfo" class="col apv ainf"></div>
	<div id="rowinfo"><div id="statusbar"></div></div>
	<div id="colpanel" class="col pupanel shdw"></div>
	<iframe id="baseframe" name="baseframe" class="col " style="display:none;"></iframe>
	<script>
	if ('serviceWorker' in navigator) {
		navigator.serviceWorker.register('/lib/js/sw.js', { scope: '/' })
		.then(function(registration) {
			console.log('Registration successful, scope is:', registration.scope);
			navigator.serviceWorker
		})
		.catch(function(error) {
			console.log('Service worker registration failed, error:', error);
		});
	}
	Notification.requestPermission(function(result) {
		if (result === 'granted') {
			navigator.serviceWorker.ready.then(function(registration) {
				console.log('navigator.serviceWorker', registration);
			});
		}
	}); [Lees verder...](Develop-Javascript-Notification)

## [PDF 2 TEXT](Develop-Javascript-PDF-to-TXT)

## Html [Lees verder...](Develop-Javascript-PDF-to-TXT)

## [Where to find source files](Develop-Location-of-files)

# Github repository [Lees verder...](Develop-Location-of-files)

## [Hoe maak ik de app installeerbaar](Develop-Make-installable-app)

Voor het maken van een  Progressive Web App zijn een aantal vereiste [Lees verder...](Develop-Make-installable-app)

## [Get started](Develop-PHP-SOAP)

1. [Login on aliconnect](https://login.aliconnect.nl)
1. [Create personal domain](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/register_your_personal_domain/)
1. [Create api-key](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/get_access_without_a_user/get_api_key/)
1. Setup a NodeJS Web server [Lees verder...](Develop-PHP-SOAP)

## [Get started](Develop-PHP)

1. [Login on aliconnect](https://login.aliconnect.nl)
1. [Create personal domain](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/register_your_personal_domain/)
1. [Create api-key](https://aliconnect.aliconnect.nl/docs/develop/get_auth_tokens/get_access_without_a_user/get_api_key/)
1. Setup a NodeJS Web server [Lees verder...](Develop-PHP)

## [Setup](Setup)

Array [Lees verder...](Setup)

<!-- CHAPTER END -->