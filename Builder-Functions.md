There are two functions exported by `xmlbuilder2` which are typically imported with:
```js
const { document, fragment } = require('xmlbuilder2');
```

### document
The `document` function creates and returns a new XML document. When called without arguments, `document` creates an empty XML document (one without any child nodes). `document` accepts an optional parameters object for customizing its behavior. These parameters are explained in [this wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Builder-Options). `document` also accepts an optional argument defining an XML document to be parsed as detailed in [this wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Parsing).

<details>
<summary><code><strong>document</strong>(<code>options</code>: object, <code>contents</code>: string | object)</code></summary>
<br/>

Creates a new XML document by parsing the `contents` argument with the given `options` and returns the document node.

* `options` - builder options
* `contents` - a string containing an XML document in either XML or JSON format or a JS object representing nodes to insert

```js
const { document } = require('xmlbuilder2');

const doc = document({ version: "1.1" }, '<ሥር><ኤለመንት/></ሥር>');
console.log(doc.end({ prettyPrint: true }));
```
```xml
<?xml version="1.1"?>
<ሥር>
  <ኤለመንት/>
</ሥር>
```

</details>

<details>
<summary><code><strong>document</strong>(<code>options</code>: object)</code></summary>
<br/>

Creates an empty XML document with the given `options` and returns the document node.

* `options` - builder options

```js
const { document } = require('xmlbuilder2');

const doc = document({ version: "1.1" });
console.log(doc.end({ prettyPrint: true }));
```
```xml
<?xml version="1.1"?>
```

</details>

<details>
<summary><code><strong>document</strong>(<code>contents</code>: string | object)</code></summary>
<br/>

Creates a new XML document by parsing the `contents` argument with the default options and returns the document node.

* `contents` - a string containing an XML document in either XML or JSON format or a JS object representing nodes to insert

```js
const { document } = require('xmlbuilder2');

const doc = document('<root><foo><bar>foobar</bar></foo></root>');
console.log(doc.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <foo>
    <bar>foobar</bar>
  </foo>
</root>
```

</details>

<details>
<summary><code><strong>document</strong>()</code></summary>
<br/>

Creates an empty XML document with the default options and returns the document node.

```js
const { document } = require('xmlbuilder2');

const doc = document();
console.log(doc.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
```

</details>

___

### fragment
The `fragment` function creates and returns a document fragment node. `fragment` accepts the same types of arguments as with the `document` function.

<details>
<summary><code><strong>fragment</strong>(<code>options</code>: object, <code>contents</code>: string | object)</code></summary>
<br/>

Creates a new document fragment by parsing the `contents` argument with the given `options` and returns the document fragment node.

* `options` - builder options
* `contents` - a string containing an XML document in either XML or JSON format or a JS object representing nodes to insert

```js
const { fragment } = require('xmlbuilder2');

const frag = fragment({ version: "1.1" }, '<ሥር><ኤለመንት/></ሥር>');
console.log(frag.end({ prettyPrint: true }));
```
```xml
<ሥር>
  <ኤለመንት/>
</ሥር>
```

</details>

<details>
<summary><code><strong>fragment</strong>(<code>options</code>: object)</code></summary>
<br/>

Creates an empty document fragment with the given `options` and returns the document fragment node.

* `options` - builder options

```js
const { fragment } = require('xmlbuilder2');

const frag = fragment({ version: "1.1" });
frag.ele('ኤለመንት');
console.log(frag.end({ prettyPrint: true }));
```
```xml
<ኤለመንት/>
```

</details>

<details>
<summary><code><strong>fragment</strong>(<code>contents</code>: string | object)</code></summary>
<br/>

Creates a new document fragment by parsing the `contents` argument with the default options and returns the document fragment node.

* `contents` - a string containing an XML document in either XML or JSON format or a JS object representing nodes to insert

```js
const { fragment } = require('xmlbuilder2');

const frag = fragment('<foo>foo</foo><foo>foobar</foo><bar/>');
console.log(frag.end({ prettyPrint: true }));
```
```xml
<foo>foo</foo>
<foo>foobar</foo>
<bar/>
```

</details>

<details>
<summary><code><strong>fragment</strong>()</code></summary>
<br/>

Creates an empty document fragment with the default options and returns the document fragment node.

```js
const { fragment } = require('xmlbuilder2');

const frag = fragment();
frag.ele('node');
console.log(frag.end({ prettyPrint: true }));
```
```xml
<node/>
```

</details>
