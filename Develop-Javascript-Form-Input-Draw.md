# Form Input Draw

<!-- DOCGEN START --><nav class='doctop'><a href='Develop-Javascript-Cloud-Printer' class='prev'><span>←</span> <small>Develop Javascript Cloud Printer</small></a><span> | </span><a href='Develop-Javascript-Notification' class='next'><small>Develop Javascript Notification</small> <span>→</span></a></nav><!-- DOCGEN END -->


Introductie

# Basis voor een HTML file `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <link  href="../../../api/css/web_debug.css" rel="stylesheet" />
  <script src="../../../api/js/aim_debug.js" type="text/javascript"></script>
</head>
<body>
  <script>
  (function () {
    /** js start **/
    const properties = {};
    /** js end **/
    $(document.body).append(
      $('section').class('apv').append(
        $('h1').text('View page'),
        $('div').class('apv').append(
          $('div').properties(properties),
        ),
        $('h1').text('Edit form'),
        $('div').class('apv').append(
          $('form').properties(properties),
        ),
      )
    );
  })();
  </script>
</body>
</html>
```

# Draw
```js
/** js start **/
const properties = {
  draw: {
    legend: 'Name',
    format: 'draw',
  },
}
/** js end **/
```


<!-- DOCGEN START --><nav class='doctop'><a href='Develop-Javascript-Cloud-Printer' class='prev'><span>←</span> <small>Develop Javascript Cloud Printer</small></a><span> | </span><a href='Develop-Javascript-Notification' class='next'><small>Develop Javascript Notification</small> <span>→</span></a></nav><!-- DOCGEN END -->

