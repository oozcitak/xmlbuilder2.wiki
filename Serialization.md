`xmlbuilder2` can serialize an XML document into a number of different formats by using the `end` function. Examples on this page work on the XML document representation below stored in the variable `doc`:

```js
const { document } = require('xmlbuilder2');

const xmlString = `
<?xml version="1.0"?>
<topgun>
  <pilots>
    <pilot callsign="Iceman" rank="Lieutenant">Tom Kazansky</pilot>
    <pilot callsign="Maverick" rank="Lieutenant">Pete Mitchell</pilot>
    <pilot callsign="Goose" rank="Lieutenant (j.g.)">Nick Bradshaw</pilot>
  </pilots>
  <hangar>
    <aircraft>F-14 Tomcat</aircraft>
    <aircraft>MiG-28</aircraft>
  </hangar>
</topgun>`;

const doc = document(xmlString);
```

### JS Objects

The above document representation stored in the variable `doc` can be serialized into a JS object by calling the `end` function with the `format` argument set to `"object"`:
```js
const obj = doc.end({ format: "object" });
```
which will result in the following JS object:
```js
{
  topgun: {
    pilots: {
      pilot: [
        { '@callsign': 'Iceman', '@rank': 'Lieutenant', '#': 'Tom Kazansky' },
        { '@callsign': 'Maverick', '@rank': 'Lieutenant', '#': 'Pete Mitchell' },
        { '@callsign': 'Goose', '@rank': 'Lieutenant (j.g.)', '#': 'Nick Bradshaw' }
      ]
    },
    hangar: {
      aircraft: [
        'F-14 Tomcat',
        'MiG-28'
      ]
    }
  }
}
```

### XML String

Similarly, the document can be serialized into an XML string by setting the `format` to `"text"`:
```js
const serializedXML = doc.end({ format: "text", prettyPrint: true });
```
which will result in the following string:
```xml
<?xml version="1.0"?>
<topgun>
  <pilots>
    <pilot callsign="Iceman" rank="Lieutenant">Tom Kazansky</pilot>
    <pilot callsign="Maverick" rank="Lieutenant">Pete Mitchell</pilot>
    <pilot callsign="Goose" rank="Lieutenant (j.g.)">Nick Bradshaw</pilot>
  </pilots>
  <hangar>
    <aircraft>F-14 Tomcat</aircraft>
    <aircraft>MiG-28</aircraft>
  </hangar>
</topgun>
```
Here `prettyPrint` is an optional argument which indents the output string according to the depth of the XML tree. See the end of this page for different pretty printing settings. Also note that `"text"` is the default serialization format, hence can be omitted in this case.

### JSON

The document can also be serialized into a JSON string by setting the `format` to `"json"`:
```js
const jsonString = doc.end({ format: "json", prettyPrint: true });
```
which will result in the following string:
```js
{
  "topgun": {
    "pilots": {
      "pilot": [
        {
          "@callsign": "Iceman",
          "@rank": "Lieutenant",
          "#": "Tom Kazansky"
        },
        {
          "@callsign": "Maverick",
          "@rank": "Lieutenant",
          "#": "Pete Mitchell"
        },
        {
          "@callsign": "Goose",
          "@rank": "Lieutenant (j.g.)",
          "#": "Nick Bradshaw"
        }
      ]
    },
    "hangar": {
      "aircraft": [
        "F-14 Tomcat",
        "MiG-28"
      ]
    }
  }
}
```

### Map

This format is similar to JS object, however ES6 maps are used. The `format` argument is `"map"`:
```js
const obj = doc.end({ format: "map" });
```
which will result in the following object:
```js
new Map([
  [ "topgun", new Map([
    [ "pilots", new Map([
      [ "pilot", [
        new Map([['@callsign', 'Iceman'], ['@rank', 'Lieutenant'], ['#', 'Tom Kazansky']]),
        new Map([['@callsign', 'Maverick'], ['@rank', 'Lieutenant'], ['#', 'Pete Mitchell']]),
        new Map([['@callsign', 'Goose'], ['@rank', 'Lieutenant (j.g.)'], ['#', 'Nick Bradshaw']])
      ] ]
    ]) ],
    [ "hangar", new Map([
      [ "aircraft", [ 'F-14 Tomcat', 'MiG-28' ] ]
    ]) ]
  ]) ]
])
```

### Serialization Settings

In addition to `format` there are a number of settings for customizing the output of serializers.

Key | Type | Default | Description
-----------|------------|---------------|------------
format | string | "text" | Output format. Either "object", "text", "json" or "map".
headless | boolean | false | Suppresses the XML declaration from the output.
prettyPrint | boolean | false | Pretty-prints the XML tree.
indent | string | "  " | Determines the indentation string for pretty printing. Defaults to two space characters.
newline | string | "\n" | Determines the newline string for pretty printing.
offset | number | 0 | Defines a fixed number of indentations to add to every line.
width | number | 80 | Determines the maximum column width.
allowEmptyTags | boolean | false | Produces closing tags for empty element nodes. With this option set to `true`, closing tags will be produced for element nodes without child nodes, e.g. `<node></node>`. Otherwise, empty element nodes will be self-closed, e.g. `<node/>`.
indentTextOnlyNodes | boolean | false | Indents contents of text-only element nodes. Defaults to `false` which keeps a text node on the same line with its containing element node, e.g. `<node>some text</node>`. Otherwise, it will be printed on a new line. _Note:_ Element nodes with mixed content are always indented regardless of this setting.
spaceBeforeSlash | boolean | false | Inserts a space character before the slash character of self-closing tags. With this options set to `true`, a space character will be inserted before the slash character of self-closing tags, e.g. `<node />`.
noDoubleEncoding | boolean | false | Prevents existing html entities from being re-encoded.


