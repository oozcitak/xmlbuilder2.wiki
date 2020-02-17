Following examples are adopted from [Martin Honnen's blog](https://blogs.msmvps.com/martin-honnen/2009/04/13/creating-xml-with-namespaces-with-javascript-and-the-w3c-dom/). Also see [namespaces](https://github.com/oozcitak/xmlbuilder2/wiki/Object-Conversion#namespaces) in JS object conversion wiki page.

### Default Namespace

A default namespace declaration attribute can be specified as follows:
```js
const { create } = require('xmlbuilder2');

const ns1 = 'http://example.com/ns1';
const doc = create()
  .ele(ns1, 'root')
    .ele(ns1, 'foo').txt('bar').doc();

const xmlString = doc.end({ headless: true });
console.log(xmlString);
```
which would result in the following:
```xml
<root xmlns="http://example.com/ns1"><foo>bar</foo></root>
```
### Namespace Declaration Attribute

A namespace declaration attribute can be specified as follows:
```js
const { create } = require('xmlbuilder2');

const ns1 = 'http://example.com/ns1'
const xsi = 'http://www.w3.org/2001/XMLSchema-instance'

const doc = create().ele(ns1, 'root')
  .att(xsi, 'xsi:schemaLocation', 'http://example.com/n1 schema.xsd')
  .ele(ns1, 'foo').txt('bar').doc()

const xmlString = doc.end({ headless: true, prettyPrint: true });
console.log(xmlString);
```
which would result in the following:
```xml
<root xmlns="http://example.com/ns1"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://example.com/n1 schema.xsd">
 <foo xmlns="">bar</foo>
</root>
```
### Element with Namespace

An element with a namespace declaration can be specified as follows:
```js
const { create } = require('xmlbuilder2');

const svgNs = 'http://www.w3.org/2000/svg'
const xlinkNs = 'http://www.w3.org/1999/xlink'

const doc = create().ele(svgNs, 'svg')
  .att('http://www.w3.org/2000/xmlns/', 'xmlns:xlink', xlinkNs)
  .ele(svgNs, 'script')
    .att('type', 'text/ecmascript')
    .att(xlinkNs, 'xlink:href', 'foo.js')
  .doc()

const xmlString = doc.end({ headless: true, prettyPrint: true });
console.log(xmlString);
```
which would result in the following:
```xml
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <script xmlns="" type="text/ecmascript" xlink:href="foo.js"/>
</svg>
```
### Attribute with Namespace

An attribute with a namespace declaration can be specified as follows:
```js
const { create } = require('xmlbuilder2');

const ns1 = 'http://example.com/ns1'
const doc = create()
  .ele('root').att(ns1, 'att', 'val').doc()

const xmlString = doc.end({ headless: true, prettyPrint: true });
console.log(xmlString);
```
which would result in the following:
```xml
<root xmlns:ns1="http://example.com/ns1" ns1:att="val"/>
```
