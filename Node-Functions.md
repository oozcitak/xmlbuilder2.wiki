Once a document or document fragment node is created with `document` or
`fragment` functions, further nodes can be created and inserted into the XML
tree using the following functions which are defined on XML nodes.

## Node Creation

###  att

Creates or updates an element attribute and returns the current element node.

▸ **att**(`namespace`: string, `name`: string, `value`: string)

Name | Type | Description |
------ | ------ | ------ |
`namespace` | string | namespace of the attribute |
`name` | string | attribute name |
`value` | string | attribute value  |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").att("http://example.com/ns1", "att", "val");
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root xmlns:ns1="http://example.com/ns1" ns1:att="val"/>
```

▸ **att**(`name`: string, `value`: string)

Name | Type | Description |
------ | ------ | ------ |
`name` | string | attribute name |
`value` | string | attribute value  |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").att("att", "val");
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root att="val"/>
```

▸ **att**(`obj`: object)

Name | Type | Description |
------ | ------ | ------ |
`obj` | object | a JS object containing element attributes and values  |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").att({ "att1": "val1", "att2": "val2" });
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root att1="val1" att2="val2"/>
```

___

###  com

Creates a new comment node and appends it to the list of child nodes and returns
the current element node.

▸ **com**(`content`: string)

Name | Type | Description |
------ | ------ | ------ |
`content` | string | node content  |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").com("val");
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <!--val-->
</root>
```

___

###  dat

Creates a new CDATA node and appends it to the list of child nodes and returns
the current element node.

▸ **dat**(`content`: string)

Name | Type | Description |
------ | ------ | ------ |
`content` | string | node content  |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").dat("val");
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <![CDATA[val]]>
</root>
```

___

###  dec

Creates or updates the XML declaration and returns the current element node.

▸ **dec**(`options`: object)

▪ **options**: *object*

declaration options

Name | Type | Description |
------ | ------ | ------ |
`version` | "1.0" &#124; "1.1" | a version number string, e.g. `"1.0"` |
`encoding?` | undefined &#124; string | encoding declaration, e.g. `"UTF-8"` |
`standalone?` | undefined &#124; false &#124; true | standalone document declaration |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").dec({ "encoding": "UTF-8", standalone: true });
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<root/>
```

___

###  dtd

Creates a new DocType node and inserts it into the document. If the
document already contains a DocType node it will be replaced by the new
node. Otherwise it will be inserted before the document element node.

Returns the current element node.

▸ **dtd**(`options?`: object)

▪ **options**: *object*

Name | Type | Description |
------ | ------ | ------ |
`pubID?` | string | Public identifier of the DTD  |
`sysID?` | string | System identifier of the DTD  |


```js
const { document } = require('xmlbuilder2');

const root = document().ele("HTML").dtd({ 
  pubID: "-//W3C//DTD HTML 4.01//EN",
  sysID: "http://www.w3.org/TR/html4/strict.dtd"} );
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<HTML/>
```

___

###  ele

Creates a new element node and appends it to the list of child nodes. Returns
the new element node. 

_Note:_ If multiple element nodes are created with a single `ele`
call, returns the last top level element node created.

▸ **ele**(`namespace`: string, `name`: string, `attributes?`: object)

Name | Type | Description |
------ | ------ | ------ |
`namespace` | string | element namespace |
`name` | string | element name |
`attributes?` | object | a JS object with element attributes  |


```js
const { document } = require('xmlbuilder2');

const child = document().ele("root").ele("http://example.com/ns1", "child", {
  "att": "val"
});
console.log(child.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <child xmlns="http://example.com/ns1" att="val"/>
</root>
```

▸ **ele**(`name`: string, `attributes?`: object))

Name | Type | Description |
------ | ------ | ------ |
`name` | string | element name |
`attributes?` | object | a JS object with element attributes  |

```js
const { document } = require('xmlbuilder2');

const child = document().ele("root").ele("child", { "att": "val" });
console.log(child.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <child att="val"/>
</root>
```

▸ **ele**(`obj`: object)

Name | Type | Description |
------ | ------ | ------ |
`obj` | object | a JS object representing nodes to insert  |

```js
const { document } = require('xmlbuilder2');

const baz = document().ele("root").ele({
  foo: {
     bar: "foobar"
  },
  baz: ""
});
console.log(baz.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <foo>
    <bar>foobar</bar>
  </foo>
  <baz/>
</root>
```

___

###  import

Imports a node as a child node of this node. Descendant nodes and
attributes will also be imported. Returns the current element node.

_Note:_ The node will be cloned before being imported and this clone will be 
inserted into the document; not the original node.

_Note:_ If the imported node is a document, its document element node will be
imported. If the imported node is a document fragment its child nodes will be
imported. 

▸ **import**(`node`: XMLBuilderNode)

Name | Type | Description |
------ | ------ | ------ |
`node` | XMLBuilderNode | the node to import |


```js
import { document, fragment } from "xmlbuilder2";

const root = document().ele("root");
const frag = fragment().ele("node1").up().ele("node2").up();
root.import(frag);
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <node1/>
  <node2/>
</root>
```

___

###  ins

Creates a new processing instruction node and appends it to the list of
child nodes. Returns the current element node.

▸ **ins**(`target`: string, `content?`: undefined | string)

Name | Type | Description |
------ | ------ | ------ |
`target` | string | instruction target |
`content?` | undefined &#124; string | node content  |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").ins('bar', 'version="13.0"');
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <?bar version="13.0"?>
</root>
```
___

###  remove

Removes this node from the XML document and returns the parent element node.

▸ **remove**()

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").ele("foo").remove();
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root/>
```

___

###  removeAtt

Removes an attribute or a list of attributes optionally with specific namespace.
Returns the current element node.

▸ **removeAtt**(`name`: string | string[])

Name | Type | Description |
------ | ------ | ------ |
`name` | string &#124; string[] | attribute name or an array with attribute names |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root")
  .att({ "att1": "val1", "att2": "val2", "att3": "val3" })
  .removeAtt(["att1", "att3"]);
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root att2="val2"/>
```

▸ **removeAtt**(`namespace`: string, `name`: string | string[])

Name | Type | Description |
------ | ------ | ------ |
`namespace` | string | namespace of the attribute to remove |
`name` | string &#124; string[] | attribute name or an array with attribute names |

___

###  txt

▸ **txt**(`content`: string)

Creates a new text node and appends it to the list of child nodes.
Returns the current element node.

Name | Type | Description |
------ | ------ | ------ |
`content` | string | node content  |

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root").txt("val");
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>val</root>
```


## Traversal

###  doc

Returns the document node. `doc` can be called from anywhere in the document.

▸ **doc**()

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root");
const doc = root.doc();
```


___

###  first

Returns the first child node.

▸ **first**()

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root")
  .ele("node1").up()
  .ele("node2").up();
const node1 = root.first();
```
___

###  last

Returns the last child node.

▸ **last**()

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root")
  .ele("node1").up()
  .ele("node2").up();
const node2 = root.last();
```

___

###  next

Returns the next sibling node.

▸ **next**()

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root")
  .ele("node1").up()
  .ele("node2").up();
const node1 = root.first();
const node2 = node1.next();
```

___

###  prev

Returns the previous sibling node.

▸ **prev**()

```js
const { document } = require('xmlbuilder2');

const root = document().ele("root")
  .ele("node1").up()
  .ele("node2").up();
const node2 = root.last();
const node1 = node2.prev();
```

___

###  root

Returns the root element node. Root element node is the document element node of
the XML document. `root` can be called from anywhere in the document.

▸ **root**()

```js
const { document } = require('xmlbuilder2');

const grandChild = document().ele("root").ele("child").ele("grandchild");
const root = grandchild.root();
```

___

###  traverseAncestors

Returns a new iterator which traverses through ancestor nodes of an element node 
in reverse tree order. For example, for the following tree:
```
     a (document node)
    / \
   b   c
  / \
 d   e
```
`e.traverseAncestors()` visits `b, a`

▸ **traverseAncestors**()

___

###  traverseAttributes

Returns a new iterator which traverses through attribute nodes of an element node.

▸ **traverseAttributes**()

___

###  traverseChildren

Returns a new iterator which traverses through the child nodes of an element node.

▸ **traverseChildren**()

___

###  traverseDescendants

Returns a new iterator which traverses through descendant nodes of an element node in tree order.
For example, for the following tree:
```
     a (document node)
    / \
   b   c
  / \
 d   e
```
`a.traverseDescendants()` visits `b, d, e, c`

▸ **traverseDescendants**()

___

###  up

Returns the parent element node.

▸ **up**()

```js
const { document } = require('xmlbuilder2');

const grandChild = document().ele("root").ele("child").ele("grandchild");
const child = grandchild.up();
const root = child.up();
```

## Conversion

Following functions can be used to convert an XML document into a string or an
object. Please see
[serialization settings](https://github.com/oozcitak/xmlbuilder2/wiki/Serialization#serialization-settings)
in the wiki for the settings object used by these functions.

_Note:_ `end` function converts the **entire** XML document, 
where `toString` and `toObject` functions convert only the node they are called with.

###  end

Converts the entire XML document into its string or object representation. `end`
can be called from anywhere in the document.

▸ **end**(`writerOptions?`: object)

___

###  toObject

Converts the node into its object representation.

▸ **toObject**(`writerOptions?`: object)

___

###  toString

Converts the node into its string representation.

▸ **toString**(`writerOptions?`: object)
