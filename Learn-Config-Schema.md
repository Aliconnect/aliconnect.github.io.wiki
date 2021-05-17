Basis voor een HTML file `index.html`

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

# Radio
```js
/** js start **/
const properties = {
  MyNumber: {
    legend: 'Name',
    type: 'number',
    format: 'radio',
    defaultValue: 2,
    enum: [1,2,3],
  },
  MyEnumColor: {
    legend: 'Name2',
    type: 'number',
    format: 'radio',
    defaultValue: 2,
    enum: [1,2,3],
    options: {
      1: { title: 'Red', color: 'red' },
      2: { title: 'Green', color: 'green' },
      3: { title: 'Blue', color: 'blue' },
    }
  },
  MyOptionsColor: {
    type: 'number',
    format: 'radio',
    defaultValue: 2,
    enum: {
      1: { title: 'Red', color: 'red' },
      2: { title: 'Green', color: 'green' },
      3: { title: 'Blue', color: 'blue' },
    }
  },
  MyColor: {
    type: 'string',
    format: 'radio',
    defaultValue: 'red',
    enum: {
      red: { title: 'Red', color: 'red' },
      green: { title: 'Green', color: 'green' },
      blue: { title: 'Blue', color: 'blue' },
    }
  },
}
/** js end **/
```

# Text
```js
const properties = {
  Prename: {
    legend: 'Name',
    required: true,
  },
  Middlename: {
  },
  Surname: {
    required: true,
    defaultValue: 'My own surname'
  },
  Prename2: {
    legend: 'Name2',
    required: true,
  },
  Middlename2: {
  },
  Surname2: {
    required: true,
    defaultValue: 'My own surname'
  },
}
```
