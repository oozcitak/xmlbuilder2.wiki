## Implementation Changes

Please note the following changes if you are upgrading from [xmlbuilder-js](https://github.com/oozcitak/xmlbuilder-js).

### `create` and `begin` functions are replaced by `document`
`xmlbuilder-js` exports two functions for creating a new XML document: `create` and `begin`. `create` creates a document with a root element node and returns this node and `begin` creates and returns an empty XML document. In `xmlbuilder2` there is a single `document` function which creates an empty XML document and returns the document node.

```js
const xmlbuilder = require("xmlbuilder");
const root = builder.create("root");

// equivalent code in xmlbuilder2
const { document } = require("xmlbuilder2");
const root = document().ele("root");
```

### `begin` with callback is removed
`xmlbuilder-js` can create an XML document in chunks by passing a callback function to its `begin` function. This functionality does not exist in `xmlbuilder2`.

### `ele` function does not accept a string argument for a default text node
In `xmlbuilder-js` the `ele` function can create a default text node if a string is passed as its third argument. In `xmlbuilder2` text nodes are always explicity created with the `txt` function.

```js
const xmlbuilder = require("xmlbuilder");
const root = builder.begin().ele("root", { att: "val" }, "text node");

// equivalent code in xmlbuilder2
const { document } = require("xmlbuilder2");
const root = document().ele("root", { att: "val" }).txt("text node");
```

### raw text nodes are removed
`xmlbuilder-js` allows bypassing of XML character escaping rules with the `raw` function. This functionality does not exist in `xmlbuilder2` as it can potentially result in invalid XML documents.

### JS object conversion syntax of processing instruction nodes is changed
In `xmlbuilder-js`, a processing instruction node is created from a JS object key/value pair when the key starts with `"?"`. In `xmlbuilder2` both the instruction target and value is extracted from the object value.

```js
const xmlbuilder = require("xmlbuilder");
const root = builder.create("root").ele({ "?target": "content" });

// equivalent code in xmlbuilder2
const { document } = require("xmlbuilder2");
const root = document().ele("root").ele({ "?": "target content" });
```

### JS object conversion syntax of CDATA section nodes is changed
In `xmlbuilder-js`, a CDATA section node is created from a JS object value when its key starts with `"#cdata"`. In `xmlbuilder2` the key should be `"$"`.

```js
const xmlbuilder = require("xmlbuilder");
const root = builder.create("root").ele({ "#cdata": "value" });

// equivalent code in xmlbuilder2
const { document } = require("xmlbuilder2");
const root = document().ele("root").ele({ "$": "value" });
```

### JS object conversion syntax of comment nodes is changed
In `xmlbuilder-js`, a comment node is created from a JS object value when its key starts with `"#comment"`. In `xmlbuilder2` the key should be `"!"`.

```js
const xmlbuilder = require("xmlbuilder");
const root = builder.create("root").ele({ "#comment": "value" });

// equivalent code in xmlbuilder2
const { document } = require("xmlbuilder2");
const root = document().ele("root").ele({ "!": "value" });
```

## New Features

Following features are new in `xmlbuilder2`.

### XML document parser
`xmlbuilder2` can parse documents from an XML document string, JS object or a JSON string. In all cases the value to be parsed should be passed to the `document` function.

```js
const { document } = require('xmlbuilder2');

// parse an XML document string
const xmlStr = '<root att="val"><foo><bar>foobar</bar></foo></root>';
const doc = document(xmlStr);

// parse a JS object
const xmlObj = { root: { '@att': 'val', foo: { bar: 'foobar' } } };
const doc = document(xmlObj);

// parse a JSON string
const jsonStr = `{ "root": { "@att": "val", "foo": { "bar": "foobar" } } }`;
const doc = document(jsonStr);
```

### XML document serializer
Similarly, `xmlbuilder2` can serialize documents into an XML document string, JS object or a JSON string with the `end` function.

```js
const { document } = require('xmlbuilder2');

// create the XML document
const doc = document().ele("root", { att: "val" }).ele("foo").ele("bar").txt("foobar");

// serialize as an XML document string
doc.end({format: "text" }); // '<root att="val"><foo><bar>foobar</bar></foo></root>'

// serialize as a JS object
doc.end({ format: "object"}); // { root: { '@att': 'val', foo: { bar: 'foobar' } } }

// serialize as a JSON string
doc.end({ format: "json"}); // `{ "root": { "@att": "val", "foo": { "bar": "foobar" } } }`
```

### Support for document fragment nodes
`xmlbuilder2` can create document fragment nodes with the `fragment` function.

```js
const { fragment } = require('xmlbuilder2');

// create a document fragment node
const frag = fragment().ele("node").up().ele("node", { att: "val" }).up();

// parse a fragment from an XML document string
const xmlStr = '<node/><node att="val"/>';
const frag = fragment(xmlStr);

// parse a JS object
const xmlObj = { node: [ {}, { "@att": "val"} ] };
const frag = fragment(xmlObj);

// parse a JSON string
const jsonStr = `{ "node": [ {}, { "@att": "val"} ] }`;
const frag = fragment(jsonStr);
```
