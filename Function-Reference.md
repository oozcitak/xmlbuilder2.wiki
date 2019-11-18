In the examples below, first the JavaScript code is given followed by the resulting XML tree. `import` declarations and string conversion functions are omitted for brevity.

# Functions Exported by the Module
There are two functions exported by `xmlbuilder2` which are typically imported with:
```js
import { document, fragment } from 'xmlbuilder2';
```

## document()
The `document` function creates a new XML document. Function signatures are described below:

### document()
When called without arguments, `document` creates an empty XML document (one without any child nodes) and returns its document node.
```js
// doc will be initialized to the document node
const doc = document();
```
```xml
<?xml version="1.0"?>
```

### document(options?: object)
* `options` - builder options

`document` accepts an optional parameters object for customizing its behavior. These parameters are explained in [this wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Builder-Options).

```js
// create an empty XML document with XML version set to "1.1"
// doc will be initialized to the document node
const doc = document({ version: "1.1" });
```
```xml
<?xml version="1.1"?>
```

### document(contents?: string | object)
* `contents` - a string containing an XML document in either XML or JSON format or a JS object representing nodes to insert

`document` also accepts an optional argument defining an XML document to be parsed as detailed in [this wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Parsing).

```js
// parse the string into an XML document
// doc will be initialized to the document node
const doc = document('<root><foo><bar>foobar</bar></foo></root>');
```
```xml
<?xml version="1.0"?>
<root><foo><bar>foobar</bar></foo></root>
```

### document(options?: object, contents?: string | object)
* `options` - builder options
* `contents` - a string containing an XML document in either XML or JSON format or a JS object representing nodes to insert

```js
// parse the string into an XML document with XML version set to "1.1"
// doc will be initialized to the document node
const doc = document({ version: "1.1" }, '<ሥር><ኤለመንት/></ሥር>');
```
```xml
<?xml version="1.1"?>
<ሥር><ኤለመንት/></ሥር>
```

## fragment()
The `fragment` function creates and returns a document fragment node. `fragment` accepts the same types of arguments as with the `document` function.

# Functions Defined on XML Nodes

Once a document or document fragment node is created with the above two functions, further nodes can be created and inserted into the XML tree using the following functions which are defined on XML nodes.

## ele()
The `ele` function creates a new element node, appends it to its parent node's children and returns it. `ele` can be called in three different ways with arguments as described below:

### ele(namespace: string, name: string, attributes?: object)
* `namespace` - element namespace
* `name` - element local name or the concatenation of namespace prefix, the colon character (`":"`) and element's local name
* `attributes` - an optional JS object defining element attributes with object keys as attribute names, and object values as attribute values
```js
document().ele("http://my-schema.com", "m:root", { "att1": "value", "att2": "value2" });
```
```xml
<m:root xmlns:m="http://my-schema.com" att1="value1" att2="value2"/>
```

### ele(name: string, attributes?: object)
* `name` - element local name or the concatenation of namespace prefix, the colon character (`":"`) and element's local name
* `attributes` - an optional JS object defining element attributes with object keys as attribute names, and object values as attribute values
```js
document().ele("root", { "att1": "value", "att2": "value2" });
```
```xml
<root att1="value1" att2="value2"/>
```

### ele(obj: object)
* `obj` - a JS object representing nodes to insert
```js
document().ele({ "root": { "@att1": "value1", "@att2": "value2", "#": "text" }});
```
```xml
<root att1="value1" att2="value2">text</root>
```
When called with an object argument, the `ele` function recursively creates child nodes and attributes from the given JS object and returns the last top level element node created. Object conversion is a detailed topic as explained in its own [wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Object-Conversion).

## remove()
`remove` removes the node it is called upon from the child node collection of its parent node and returns the parent node.
```js
document()
  .ele("root")
    .ele("foo").up()
    .ele("bar").up()
  .first() // gets first child node: "foo"
  .remove() // removes "foo", returns "root"
```
```xml
<root><bar/></root>
```