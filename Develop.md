# Develop

<!-- DOCGEN START -->
<nav class='doctop'>
<a class='up' href='Home' title='Home'></a>
<a class='prev' href='Learn' title='Learn'></a>
</nav>
<!-- DOCGEN END -->


<!-- CHAPTER START -->
## [Develop Learn](Develop-Learn)

Toelichting [Lees verder...](Develop-Learn)

## [Get started](Develop-Get-started)

# Build control application
 [Lees verder...](Develop-Get-started)

## [login](Develop-Javascript-Aliconnect-Login-2)

  </script>
</head>
<body>
</body>
</html>
``` [Lees verder...](Develop-Javascript-Aliconnect-Login-2)

## [Login Local](Develop-Javascript-Aliconnect-Login)

```js
const aimConfig = {
  auth: {
    clientId: 'c52aba40-11fe-4400-90b9-cee5bda2c5aa',
    redirectUri: 'https://aliconnect.nl/graph/',
    redirectUri: 'http://localhost:8080',
  }
};
/** js start **/
/** js end **/
``` [Lees verder...](Develop-Javascript-Aliconnect-Login)

## [Javascript Cloud Mailer](Develop-Javascript-Cloud-Mailer)

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Aliconnect mailer</title>
  <link rel="stylesheet" href="https://aliconnect.nl/api/css/web.css"/>
  <script src="https://aliconnect.nl/api/js/aim.js"></script>
	<script src="https://aliconnect.nl/api/js/web.js"></script>
  <script>
  AIM.extend({
    config: {
      aim: {
        servers: [
          {
            url: 'https://aliconnect.nl/api',
          }
        ]
      }
    },
    on: {
      init() {
        mailButton.onclick = event => {
          // return console.log(AIM('to').value);
          let to = String(AIM('to').value).split(';').filter(Boolean).map(val => {
            return val.match(/.*<.*>/) ? (()=>{ val = val.match(/(.*)<(.*)>/); return {name: val[1].trim(), address: val[2].trim()} })()  : {address: val.trim()};
          });
          to.forEach(to => {
            let content = AIM('html').innerHTML.replace(/%name/g, to.name || to.address);
            AIM.mail({
              'send': 0,
      				'to': to.address,
              'track': 12345,
      				// 'bcc': 'max.van.kampen@alicon.nl',
      				'Subject': AIM('subject').value,
      				// 'attachements'=> [
      				// 	[
      				// 		'filename'=> $_SERVER['DOCUMENT_ROOT'].'/favicon.png',
      				// 		'name'=> '/favicon.png',
      				// 	],
      				// ],
      				'chapters': [
      					{
      						'title': AIM('title').value,
                  'content': content,
                  'src':  AIM('src').value,
                  'href':  'https://login.aliconnect.nl/?request_type=href&address=' + to.address + '&redirect_uri=' + AIM('href').value,
      					},
      					// {
      					// 	'title': 'title jhghj jhgkjh',
                //   'content': 'bla bla',
      					// 	'src': 'https://aliconnect.nl/docs/index/2-Learn/2-Standards/ISA%20International%20Standard%20for%20Automation/images/state-diagram-unit.jpg',
      					// },
      					// {
      					// 	'title': 'title2',
      					// 	'content': 'bla bla',
      					// 	'href': 'https://aliconnect.nl',
      					// },
      				], [Lees verder...](Develop-Javascript-Cloud-Mailer)

## [Javascript Cloud Printer](Develop-Javascript-Cloud-Printer)


```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Aliconnect cloud printer</title>
  <link rel="stylesheet" href="https://aliconnect.nl/api/css/web.css"/>
  <script src="https://aliconnect.nl/api/js/aim.js"></script>
	<script src="https://aliconnect.nl/api/js/web.js"></script>
  <script>
  AIM.extend({
    config: {
      aim: {
        servers: [
          {
            url: 'https://aliconnect.nl/api',
          }
        ]
      }
    },
    on: {
      init() {
        console.log(AIM.get.printer_id, AIM.get.printer_id);
        if (AIM.get.printer_id) {
          AIM('printer_id').innerText = AIM.get.printer_id;
          AIM('printer_command').innerText = '"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --kiosk-printing -incognito --app=https://aliconnect.nl?request_type=printer&printer_id=' + AIM.get.printer_id;
          printButton.onclick = AIM('html').print.bind(this, AIM.get.printer_id);
        } else {
          AIM('printer_id').innerText = 'Start deze website met ?printer_id={your_printer_id}';
        }
      }
    }
  })
  </script>
</head>
<body class="doc-content page">
  <h1>Cloud printer example</h1>
  <section>
    <p>
      Cloud printer example
    </p>
    <div id="printer_id"></div>
    <div id="printer_command">"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --kiosk-printing -incognito --app=https://aliconnect.nl?request_type=printer&printer_id=1</div>
  </section>
  <section>
    <h2>Document</h2>
    <div id="html" contenteditable="" style="border:solid 1px gray;">
      <div>Type hier uw tekst</div>
    </div>
    <div>
      <button id="printButton">Print</button>
    </div>
  </section>
</body>
</html>
```
 [Lees verder...](Develop-Javascript-Cloud-Printer)

## [Form Input Draw](Develop-Javascript-Form-Input-Draw)


# Basis voor een HTML file `index.html` [Lees verder...](Develop-Javascript-Form-Input-Draw)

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

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no">
  <title>PDF to TXT</title>
  <link rel="shortcut icon" href="https://aliconnect.nl/favicon.png">
  <link rel="stylesheet" type="text/css" href="../../api/css/web_debug.css">
  <script type="text/javascript"
          src="../../api/js/aim_debug.js"
          libraries=""
  ></script>
  <script src="//mozilla.github.io/pdf.js/build/pdf.js"></script>
  <script src="//mozilla.github.io/pdf.js/build/pdf.worker.js" async></script>
</head>
<script>
/** js start **/
/** js end **/
</script>
<body>
</body>
</html>
``` [Lees verder...](Develop-Javascript-PDF-to-TXT)

## [Where to find source files](Develop-Location-of-files)

- API source files: The published API source files can be found on [api.aliconnect.nl/](https://api.aliconnect.nl/)
- API Github repository: [//github.com/aliconnect/api](https://github.com/aliconnect/api)
- API Wiki repository: [//github.com/aliconnect/api/wiki](https://github.com/aliconnect/api/wiki)
 [Lees verder...](Develop-Location-of-files)

## [Hoe maak ik de app installeerbaar](Develop-Make-installable-app)

- The web app is not already installed
- Meets a user engagement heuristic
- Be served over HTTPS
- Includes a `manifest.json` that includes:
    - `short_name` or `name`
    - `start_url`
    - `display` - must be one of `fullscreen`, `standalone`, or `minimal-ui`
    - `prefer_related_applications` must not be present, or be `false`
    - `icons` - must include a 192px and a 512px icon
- Registers a service worker with a `fetch` handler [Lees verder...](Develop-Make-installable-app)

## [Get started](Develop-PHP-SOAP)

# Build control application [Lees verder...](Develop-PHP-SOAP)

## [Get started](Develop-PHP)

# Build control application
 [Lees verder...](Develop-PHP)

## [Setup](Setup)

Array [Lees verder...](Setup)

<!-- CHAPTER END -->