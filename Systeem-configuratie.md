# Systeem configuratie
<!-- DOCGEN START -->
Volgend artikel [Tutorial](Tutorial)  
Voorgaand artikel [Setup-Windows](Setup-Windows)  
Hoofd artikel [Setup](Setup)  
<!-- DOCGEN END -->

# Instellen locatie api data server

als optie in html

```html
<script src="https://aliconnect.nl/api/js/aim_debug.js"
        --server-url="//schiphol.aliconnect.nl/api" ></script>
```


als configuratie in javascript

```js
$().setconfig({
  client: {
    servers: [
      {
        url: "https://rws-tms.aliconnect.nl/api"
      }
    ]
  },
})
```


in config json
```json
{
  "client": {
    "servers": [
      {
        "url": "https://rws-tms.aliconnect.nl/api"
      }
    ]
  }
}
```


alles werkt nu uitgaande van 1 client configuratie. Uiteindelijk willen we kunnen verbinden met meerdere clients.
Die ieder hun eigen authenticatie certificaat hebben.
Data moet opgehaald worden op een server en krijgt een `@id` terug. Deze bevat een origin.
De origin verwijst naar een data server en bij iedere origin hoort een login certificaat.
