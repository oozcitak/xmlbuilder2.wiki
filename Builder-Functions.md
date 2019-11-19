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

