`xmlbuilder2` works on top of a DOM implementation. Each node created by `xmlbuilder2` is actually a DOM node. However, the exported type definitions do not include the DOM interfaces to keep the intellisense list clean when the library is used in a TypeScript project. If required, DOM interfaces can be accessed with the `as` property of nodes. For example:

```js
const { document } = require('xmlbuilder2');

const node = document().ele('root').ele('node');
const tagName = node.as.element.tagName;
```
Note that an exception will be thrown if `as` is called with the wrong interface:
```js
const { document } = require('xmlbuilder2');

const node = document().ele('root').ele('node');
const text = node.as.text; // error
```
The `as` property can expose the following DOM interfaces:
  * node: DOM Node Interface
  * document: DOM Document Interface
  * documentType: DOM DocumentType Interface
  * documentFragment: DOM DocumentFragment Interface
  * attr: DOM Attr Interface
  * text: DOM Text Interface
  * cdataSection: DOM CDATASection Interface
  * comment: DOM Comment Interface
  * processingInstruction: DOM ProcessingInstruction Interface
  * element: DOM Element Interface