# YAML Basics

<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Markdown' class='prev'><span>←</span> <small>Learn-Markdown</small></a><span> | </span><a href='Learn-Config' class='next'><small>Learn Config</small> <span>→</span></a></nav><!-- DOCGEN END -->


YAML Basics uitleg

There’s another small quirk to YAML. All YAML files (regardless of their association with Ansible or not) can optionally begin with `---` and end with `...`. This is part of the YAML format and indicates the start and end of a document.

All members of a list are lines beginning at the same indentation level starting with a `"- "` (a dash and a space):

```yml
---
# A list of tasty fruits
- Apple
- Orange
- Strawberry
- Mango
...
```
A dictionary is represented in a simple key: value form (the colon must be followed by a space):

```yml
# An employee record
martin:
  name: Martin D'vloper
  job: Developer
  skill: Elite
```
More complicated data structures are possible, such as lists of dictionaries, dictionaries whose values are lists or a mix of both:

```yml
# Employee records
- martin:
  name: Martin D'vloper
  job: Developer
  skills:
  - python
  - perl
  - pascal
- tabitha:
  name: Tabitha Bitumen
  job: Developer
  skills:
  - lisp
  - fortran
  - erlang
```
Dictionaries and lists can also be represented in an abbreviated form if you really want to:
```yml
---
martin: {name: Martin D'vloper, job: Developer, skill: Elite}
['Apple', 'Orange', 'Strawberry', 'Mango']
```
These are called “Flow collections”.

Ansible doesn’t really use these too much, but you can also specify a boolean value (true/false) in several forms:

```yml
create_key: yes
needs_agent: no
knows_oop: True
likes_emacs: TRUE
uses_cvs: false
```
Values can span multiple lines using `|` or `>`. Spanning multiple lines using a “Literal Block Scalar” `|` will include the newlines and any trailing spaces. Using a “Folded Block Scalar” `>` will fold newlines to spaces; it’s used to make what would otherwise be a very long line easier to read and edit. In either case the indentation will be ignored. Examples are:

```yml
include_newlines: |
            exactly as you see
            will appear these three
            lines of poetry

fold_newlines: >
            this is really a
            single line of text
            despite appearances
```
While in the above > example all newlines are folded into spaces, there are two ways to enforce a newline to be kept:

```yml
fold_some_newlines: >
    a
    b

    c
    d
      e
    f
same_as: "a b\nc d\n  e\nf\n"
```
Let’s combine what we learned so far in an arbitrary YAML example. This really has nothing to do with Ansible, but will give you a feel for the format:

```yml
---
# An employee record
name: Martin D'vloper
job: Developer
skill: Elite
employed: True
foods:
    - Apple
    - Orange
    - Strawberry
    - Mango
languages:
    perl: Elite
    python: Elite
    pascal: Lame
education: |
    4 GCSEs
    3 A-Levels
    BSc in the Internet of Things
```
That’s all you really need to know about YAML to start writing Ansible playbooks.

# Gotchas
While you can put just about anything into an unquoted scalar, there are some exceptions. A colon followed by a space (or newline) `": "` is an indicator for a mapping. A space followed by the pound sign `" #"` starts a comment.

Because of this, the following is going to result in a YAML syntax error:

```yml
foo: somebody said I should put a colon here: so I did

windows_drive: c:
```

…but this will work:

```yml
windows_path: c:\windows
```
You will want to quote hash values using colons followed by a space or the end of the line:

```yml
foo: 'somebody said I should put a colon here: so I did'

windows_drive: 'c:'
```
…and then the colon will be preserved.

Alternatively, you can use double quotes:

```yml
foo: "somebody said I should put a colon here: so I did"

windows_drive: "c:"
```
The difference between single quotes and double quotes is that in double quotes you can use escapes:

```yml
foo: "a \t TAB and a \n NEWLINE"
```
The list of allowed escapes can be found in the YAML Specification under “Escape Sequences” (YAML 1.1) or “Escape Characters” (YAML 1.2).

The following is invalid YAML:

```yml
foo: "an escaped \' single quote"
```
Further, Ansible uses “{{ var }}” for variables. If a value after a colon starts with a “{“, YAML will think it is a dictionary, so you must quote it, like so:

```yml
foo: "{{ variable }}"
```
If your value starts with a quote the entire value must be quoted, not just part of it. Here are some additional examples of how to properly quote things:

```yml
foo: "{{ variable }}/additional/string/literal"
foo2: "{{ variable }}\\backslashes\\are\\also\\special\\characters"
foo3: "even if it's just a string literal it must all be quoted"
```
Not valid:
```yml
foo: "E:\\path\\"rest\\of\\path
```
In addition to `'` and `"` there are a number of characters that are special (or reserved) and cannot be used as the first character of an unquoted scalar: `[] {} > | * & ! % # `` @ ,`.

You should also be aware of `?` `:` `-`. In YAML, they are allowed at the beginning of a string if a non-space character follows, but YAML processor implementations differ, so it’s better to use quotes.

In Flow Collections, the rules are a bit more strict:

```yml
a scalar in block mapping: this } is [ all , valid
flow mapping: { key: "you { should [ use , quotes here" }
```

Boolean conversion is helpful, but this can be a problem when you want a literal yes or other boolean values as a string. In these cases just use quotes:

```yml
non_boolean: "yes"
other_string: "False"
```
YAML converts certain strings into floating-point values, such as the string 1.0. If you need to specify a version number (in a requirements.yml file, for example), you will need to quote the value if it looks like a floating-point value:

```yml
version: "1.0"
```

# Anchors and references
The `&` defines and names an anchor, and the `*` uses it.

```yml
---
foo: &anchor
  K1: "One"
  K2: "Two"
bar: *anchor
```
is identical to
```yml
foo:
  K1: "One"
  K2: "Two"
bar:
  K1: "One"
  K2: "Two"
```

## Extend

```yml
foo: &anchor
  K1: "One"
  K2: "Two"
bar:
  <<: *anchor
  K2: "I Changed"
  K3: "Three"
```

is identical to

```yml
foo:
  K1: "One"
  K2: "Two"
bar:
  K1: "One"
  K2: "I Changed"
  K3: "Three"
```
You can *extend* objects as well. The `<<` marker means extend, so `<<: *anchor` means, basically, inject anchor into bar, then extend
## Extend inline
What if you wanted to take only SOME keys from foo and inject them into bar? Well - now you can!

```yml
foo:
  <<: &anchor
    K1: "One"
  K2: "Two"
bar:
  <<: *anchor
  K3: "Three"
```

is identical to

```yml
foo:
  K1: "One"
  K2: "Two"
bar:
  K1: "One"
  K3: "Three"
```

What we have done there is inject a new object into foo, AND save it as an anchor, which we can then use to inject the same object into bar.


<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Markdown' class='prev'><span>←</span> <small>Learn-Markdown</small></a><span> | </span><a href='Learn-Config' class='next'><small>Learn Config</small> <span>→</span></a></nav><!-- DOCGEN END -->

