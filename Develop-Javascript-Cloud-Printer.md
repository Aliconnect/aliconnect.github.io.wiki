# Javascript Cloud Printer

<!-- DOCGEN START --><nav class='doctop'><a href='Develop-Javascript-Cloud-Mailer' class='prev'><span>←</span> <small>Develop Javascript Cloud Mailer</small></a><span> | </span><a href='Develop-Javascript-Form-Input-Draw' class='next'><small>Develop Javascript Form Input Draw</small> <span>→</span></a></nav><!-- DOCGEN END -->


Introductie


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


<!-- DOCGEN START --><nav class='doctop'><a href='Develop-Javascript-Cloud-Mailer' class='prev'><span>←</span> <small>Develop Javascript Cloud Mailer</small></a><span> | </span><a href='Develop-Javascript-Form-Input-Draw' class='next'><small>Develop Javascript Form Input Draw</small> <span>→</span></a></nav><!-- DOCGEN END -->

