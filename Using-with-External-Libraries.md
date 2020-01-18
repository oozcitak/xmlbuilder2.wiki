Since `xmlbuilder2` implements the DOM specification, it should be readily usable with any external library compatible with DOM interfaces.

### xpath

For example, by using the [`xpath`](https://github.com/goto100/xpath) module:

```js
const { document } = require('xmlbuilder2');
const { select } = require('xpath');

const doc = document("<book><title>The Book</title></book>");
const nodes = select("//title", doc.as.document);

console.log(nodes[0].localName); // "title"
console.log(nodes[0].firstChild.data); // "The Book"
console.log(nodes[0].toString()); // "<title>The Book</title>"
```

Namespaces are supported:
```js
const { document } = require('xmlbuilder2');
const { select } = require('xpath');

const doc = document("<book><title xmlns='myns'>Harry Potter</title></book>")
const node = select("//*[local-name(.)='title' and namespace-uri(.)='myns']", doc.as.document)
    
console.log(node[0].namespaceURI); // "myns"
```


