# Functions Exported by the Module
There are two functions exported by `xmlbuilder2` which are typically imported with:
```js
import { document, fragment } from 'xmlbuilder2';
```

## document()
The `document` function creates a blank XML document and returns its document node. `document` accepts a parameters object for customizing its behavior. These parameters are explained in [this wiki page](https://github.com/oozcitak/xmlbuilder2/wiki/Builder-Options).

## fragment()
The `fragment` function creates and returns an empty document fragment node. `fragment` also accepts the same parameters object as with the `document` function.

# Functions Defined on XML Nodes

Once a document or document fragment node is created with the above two functions, further nodes can be created and inserted int the XML tree using the following functions which are defined on each XML node.

## ele()
The `ele` function creates a new element node, appends it to its parent node's children and returns it.
