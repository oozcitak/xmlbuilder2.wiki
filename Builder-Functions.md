There are two functions exported by `xmlbuilder2` which are typically imported with:
```js
const { document, fragment } = require('xmlbuilder2');
```

### document
The `document` function creates and returns a new XML document. When called without arguments, `document` creates an empty XML document (one without any child nodes).

▸ **document**(`options?`: object, `contents?`: string | object)  
▸ **document**(`options?`: object)  
▸ **document**(`contents?`: string | object)

Name | Type | Description |
------ | ------ | ------ |
`options?` | object | builder options |
`contents?` | string &#124; object | a string containing an XML document in either XML or JSON format or a JS object representing nodes to insert  |


```js
const { document } = require('xmlbuilder2');

const doc = document();
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
```

`document` accepts an optional parameters object for customizing its behavior. These parameters are explained in [this wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Builder-Options).

```js
const { document } = require('xmlbuilder2');

const doc = document({ version: "1.1" });
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.1"?>
```

`document` also accepts an optional argument defining an XML document to be parsed as detailed in [this wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Parsing).

```js
const { document } = require('xmlbuilder2');

const doc = document('<root><foo><bar>foobar</bar></foo></root>');
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.0"?>
<root>
  <foo>
    <bar>foobar</bar>
  </foo>
</root>
```
```js
const { document } = require('xmlbuilder2');

const doc = document({ version: "1.1" }, '<ሥር><ኤለመንት/></ሥር>');
console.log(root.end({ prettyPrint: true }));
```
```xml
<?xml version="1.1"?>
<ሥር>
  <ኤለመንት/>
</ሥር>
```
___

### fragment
The `fragment` function creates and returns a document fragment node. `fragment` accepts the same types of arguments as with the `document` function.

▸ **fragment**(`options?`: object, `contents?`: string | object)  
▸ **fragment**(`options?`: object)  
▸ **fragment**(`contents?`: string | object)
