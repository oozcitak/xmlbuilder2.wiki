Since `xmlbuilder2` implements the DOM specification, it should be readily usable with any external library compatible with DOM interfaces.

### xpath

For example, by using the [`xpath`](https://github.com/goto100/xpath) module:

```js
import { document } from "xmlbuilder2";
import { select } from "xpath";

const doc = document("<book><title>The Book</title></book>");
const nodes = select("//title", doc);

console.log(nodes[0].localName); // "title"
console.log(nodes[0].firstChild.data); // "The Book"
console.log(nodes[0].toString()); // "<title>The Book</title>"
```
namespaces are supported:
```js
import { document } from "xmlbuilder2";
import { select } from "xpath";

const doc = document("<book><title xmlns='myns'>Harry Potter</title></book>")
const node = select("//*[local-name(.)='title' and namespace-uri(.)='myns']", doc)
    
console.log(node[0].namespaceURI); // "myns"
```

### XSD Validation

Using [`libxml-xsd`](https://github.com/albanm/node-libxml-xsd) for schema validation:

