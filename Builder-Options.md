This page documents the various options that can be used to customize the behavior of XML builder.

# Settings related to the XML declaration

* `version` - A version number string: `1.0` or `1.1`. This also changes character validation. Defaults to `1.0` if omitted.
* `encoding` - Encoding declaration, e.g. `UTF-8`. No encoding declaration will be produced if omitted.
* `standalone` - standalone document declaration: `true` or `false`. No standalone document declaration will be produced if omitted.

**Note:** XML declaration can be specified later with the `dec` function.

# Settings related to value conversions

* `keepNullNodes` - whether nodes with `null` values will be kept or ignored: `true` or `false`. Defaults to `false`, which silently ignores nodes with `null` values. When set to `true`, `null` will be treated as an empty string.
* `keepNullAttributes` - whether attributes with null values will be kept or ignored: `true` or `false`. Defaults to `false`, which silently ignores attributes with `null` values. When set to `true`, `null` will be treated as an empty string.
* `ignoreConverters` - whether converter strings will be ignored when converting JS objects: `true` or `false`. Defaults to `false`.
* `convert` - an object defining converter strings. Default converter strings are described below.

## Converter Strings

Converter strings are used to define XML nodes other than an element node when converting JS objects. Those strings can be customized with the `convert` option while initializing the builder. Default converter strings and their behavior are as follows.

* `att` -  When prepended to a JS object key, converts its key-value pair to an attribute. Defaults to `"@"`. Multiple attributes can also be grouped under the attribute key. For example:
```js
obj1 = { pilot: { '@callsign': 'Maverick', '@rank': 'Lieutenant' } }
obj2 = { pilot: { '@': { 'callsign': 'Maverick', 'rank': 'Lieutenant' } } }
```
are both converted into:
```xml
<pilot callsign="Maverick" rank="Lieutenant"/>
````
* `ins` - When prepended to a JS object key, converts its value to a processing instruction node. Defaults to `"?"`. Instruction target and value should be separated with a single space character. For example:
```js
obj = { 
  '?': 'background classified ref="NAM#123456"',
  pilot: 'Pete Mitchell'
}
```
becomes:
```xml
<?background classified ref="NAM#123456"?>
<pilot>Pete Mitchell</pilot>
````
* `text` - When prepended to a JS object key, converts its value to a text node. Defaults to `"#"`. For example:
```js
obj = { monologue: {
  '#': 'Talk to me Goose!',
} }
```
becomes:
```xml
<monologue>Talk to me Goose!</monologue>
````
_Note:_ Since JS objects cannot contain duplicate keys, multiple text nodes can be created by adding some unique text after each object key or grouping node contents in an array. For example: 
```js
obj1 = { monologue: {
  '#1': 'Talk to me Goose!',
  '#2': 'Talk to me...'
} }
obj2 = { monologue: {
  '#': [
    'Talk to me Goose!',
    'Talk to me...'
  ]
} }

```
both become:
```xml
<monologue>Talk to me Goose!Talk to me...</monologue>
````
_Note:_ `"#"` also allows mixed content. Example:
```js
obj = { monologue: {
  '#1': 'Talk to me Goose!',
  'cut': 'dog tag shot',
  '#2': 'Talk to me...'
} }
```
becomes:
```xml
<monologue>
  Talk to me Goose!
  <cut>dog tag shot</cut>
  Talk to me...
</monologue>
```

Since ‘xmlbuilder2’ expands arrays the same example can be written as:
```js
obj = { monologue: {
  '#': [
    'Talk to me Goose!',
    { 'cut': 'dog tag shot' },
    'Talk to me...'
  ]
} }
```

* `cdata` - When prepended to a JS object key, converts its value to a CDATA section node. Defaults to `"$"`. For example:
```js
obj = { 
  '$': '<a href="https://topgun.fandom.com/wiki/MiG-28"/>',
  aircraft: 'MiG-28'
}
```
becomes:
```xml
<![CDATA[<a href="https://topgun.fandom.com/wiki/MiG-28"/>]]>
<aircraft>MiG-28</aircraft>
````
* `comment` - When prepended to a JS object key, converts its value to a comment node. Defaults to `"!"`. For example:
```js
obj = {
  '!': 'Fictional; MiGs use odd numbers for fighters.',
  aircraft: 'MiG-28'
}
```
becomes:
```xml
<!--Fictional; MiGs use odd numbers for fighters.-->
<aircraft>MiG-28</aircraft>
```
* `raw` - When prepended to a JS object key, converts its value to a raw text node. Defaults to `"&"`. Character validation does not apply to raw text nodes.
For example:
```js
obj = { node: { '&': '<&>' } }
```
becomes:
```xml
<node><&></node>
```
_Note:_ Using raw nodes can potentially result in invalid XML documents.