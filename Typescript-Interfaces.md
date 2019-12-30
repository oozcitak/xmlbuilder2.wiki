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
  * node: [DOM Node](https://dom.spec.whatwg.org/#interface-node) Interface
  * document: [DOM Document](https://dom.spec.whatwg.org/#document) Interface
  * documentType: [DOM DocumentType](https://dom.spec.whatwg.org/#documenttype) Interface
  * documentFragment: [DOM DocumentFragment](https://dom.spec.whatwg.org/#documentfragment) Interface
  * attr: [DOM Attr](https://dom.spec.whatwg.org/#interface-attr) Interface
  * text: [DOM Text](https://dom.spec.whatwg.org/#text) Interface
  * cdataSection: [DOM CDATASection](https://dom.spec.whatwg.org/#cdatasection) Interface
  * comment: [DOM Comment](https://dom.spec.whatwg.org/#comment) Interface
  * processingInstruction: [DOM ProcessingInstruction](https://dom.spec.whatwg.org/#processinginstruction) Interface
  * element: [DOM Element](https://dom.spec.whatwg.org/#element) Interface