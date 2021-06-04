# Markdown
<!-- DOCGEN START -->
Volgend artikel [Learn YAML Basics](Learn-YAML-Basics)  
Hoofd artikel [Learn](Learn)  
<!-- DOCGEN END -->
Markdown is a way to style text on the web. You control the display of the document; formatting words as bold or italic, adding images, and creating lists are just a few of the things we can do with Markdown. Mostly, Markdown is just regular text with a few non-alphabetic characters thrown in, like `#` or `*`.

# Examples
```
It's very easy to make some words **bold** and other words *italic* with Markdown.
You can even [link to Google!](http://google.com)
```
It's very easy to make some words **bold** and other words *italic* with Markdown.
You can even [link to Google!](http://google.com)

# Syntax guide
Here’s an overview of Markdown syntax that you can use anywhere on GitHub.com or in your own text files.

## Headers
```
# This is an <h1> tag
## This is an <h2> tag
###### This is an <h6> tag
```
## Emphasis
```
*This text will be italic*
_This will also be italic_
```
*This text will be italic*

```
**This text will be bold**
__This will also be bold__
```
**This text will be bold**

```
_You **can** combine them_
```
_You **can** combine them_

## Lists
### Unordered
```
* Item 1
* Item 2
  * Item 2a
  * Item 2b
```
* Item 1
* Item 2
  * Item 2a
  * Item 2b
### Ordered
```
1. Item 1
1. Item 2
1. Item 3
  1. Item 3a
  1. Item 3b
```
1. Item 1
1. Item 2
1. Item 3
  1. Item 3a
  1. Item 3b

### Images
```
![GitHub Logo](/images/logo.png)
Format: ![Alt Text](url)
```
### Links
```
http://github.com - automatic!
[GitHub](http://github.com)
```
### Blockquotes
```
As Kanye West said:

> We're living the future so
> the present is our past.
```
> We're living the future so
> the present is our past.
```
> Tip:This is a **Tip** blockquote
```
> Tip:This is a **Tip** blockquote
```
> Info:This is a **Info** blockquote
```
> Info:This is a **Info** blockquote
```
> Note:This is a **Note** blockquote
```
> Note:This is a **Note** blockquote
```
> Warning:This is a **Warning** blockquote
```
> Warning:This is a **Warning** blockquote
```
> Alert:This is a **Alert** blockquote
```
> Alert:This is a **Alert** blockquote
```
> Stop:This is a **Stop** blockquote
```
> Stop:This is a **Stop** blockquote

### Inline code
```
I think you should use an
`<addr>` element here instead.
```

I think you should use an
`<addr>` element here instead.


# AIM and GitHub Flavored Markdown

GitHub.com uses its own version of the Markdown syntax that provides an additional set of useful features, many of which make it easier to work with content on GitHub.com.

Note that some features of GitHub Flavored Markdown are only available in the descriptions and comments of Issues and Pull Requests. These include @mentions as well as references to SHA-1 hashes, Issues, and Pull Requests. Task Lists are also available in Gist comments and in Gist Markdown files.

## Task Lists

```
- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item
```
- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item


If you include a task list in the first comment of an Issue, you will get a handy progress indicator in your issue list. It also works in Pull Requests!

## Tables
You can create tables by assembling a list of words and dividing them with hyphens - (for the first row), and then separating each column with a pipe |:
```
First Header | Second Header
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column
```

First Header | Second Header
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column


## Automatic linking for URLs
Any URL (like `http://www.github.com/`) will be automatically converted into a clickable link as http://www.github.com/.

## Strikethrough
Any word wrapped with two tildes (like `~~this~~`) will appear ~~crossed out~~.

## Underline (only available within AIM)
Any word wrapped with one tildes (like `~this~`) will appear ~underlined~.


# Syntax highlighting
Here’s an example of how you can use syntax highlighting with GitHub Flavored Markdown:

```
&#96;&#96;&#96;JS
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
&#96;&#96;&#96;
```


## HTML
```HTML
<!-- Sample HTML code -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no">
</head>
<body>
  <nav class="navbar navbar-expand-md navbar-dark fixed-top bg-dark">
    <a class="nav-link" href="https://aliconnect.nl" target="_blank">
  </div>
</nav>
```

## SQL
```SQL
/* Sample SQL code */
-- SQL
INSERT into dt.names (Name, Value) VALUES ('John', 'Doe')
SELECT * FROM dt.names
```

## CSS
```CSS
/* Sample Style Sheet */
.test {
  background-color: 'red';
}
```

## ALF
```ALF
/* Sample ALF */
var a = {
  string1: 'string',
  string2: "string",
  'string 2': "string",
  "string 3": "string",
  number: 123,
}
```

## ST
```ST
PROGRAM stexample
  VAR
    x : BOOL;
  END_VAR
  x := TRUE;
  REPEAT
    x := FALSE;
  UNTIL x := FALSE;
  END_REPEAT;
END_PROGRAM;
```

### IF
Provides one or more options and selects one (or none) of its statement components for execution. ELEIF and ELSE are optional.
```ST
IF <condition(s)> THEN
 <code>
ELSIF <condition(s)> THEN
 <code>
ELSE
 <code>
END_IF
```
### CASE
Select one of several alternative program sections. ELSE are optional.
```ST
CASE <var> OF
 <int>:
 <code>
 <int>:
 <code>
 ELSE
 <code>
END_CASE
```
### FOR
Repeat a sequence of statements as long as a control variable is within the specified range of values
```ST
FOR <var> := <int> TO <int> BY <step> DO
 <code>
END_FOR
```
### REPEAT
Repeat a sequence of statements until condition(S) is true. Note minimum one execution.
```ST
REPEAT
 <code>
UNTIL <condition(S)>
END_REPEAT
```
### WHILE
Repeat a sequence of statements as long as condition(S) is true.
```ST
WHILE <condition(s)> DO
 <code>
END_WHILE
```
### EXIT
Terminates the FOR, WHILE or REPEAT loop in which it resides without regard to any condition
```ST
EXIT
```
### RETURN
Terminates Program, Function block call
```ST
RETURN
```


```ST
IF condition THEN
    Statement;
    ..
    Statement;
[ ELSEIF condition THEN
    Statement;
    ..
    Statement; ]
[ ELSE
    Statement;
    ..
    Statement; ]
END_IF;

CASE selector OF
label[,label]:
    statement;
label:
    statement;
label:
    statement;
ELSE
    statement;
END_CASE;


```

## Javascript
```JS
/* Sample Javascript */
var a = {
  string1: 'string',
  string2: "string",
  'string 2': "string",
  "string 3": "string",
  number: 123,
}

new Date();

decodeURIComponent('test');
elTest.onclick = (event)=>{}


AIM.obj.obj.fn();
Aim.obj.obj.fn();
Alarm = 10;

a[naam] = 123;
a['naam 2'] = 123;
a["naam 5"] = 123;
if (a == 1) {
  AIM.test.naam = nogwat();
  daar.staat.hij();
} else if {
  daar = null;
} else {

}
AIM.object.attribute = "string"; // Object definitions
function functionName (a,b) {

}
functionName = (a,b) => {

}
var b = functionName('string', 1) {

}
```

## PHP
```PHP
/* Sample PHP */
$a = [
  "string 1"=> 'string',
  'string 2'=> "string",
  'number'=> 123,
];
if ($a == 1) {
  Aim::test->naam = "";
  $AIM['test']['naam'] = "";
} else if {

} else {

}
AIM::object->attribute = "string"; // Object definitions
```

## JSON
```JSON
{
  "string": "string",
  "number": 1
}
```

## YAML
```YML
# Sample YAML
string: string
number: 1
```
