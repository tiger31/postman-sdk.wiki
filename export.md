<a name="module_utils/export"></a>

## utils/export
Variables exportation module


* [utils/export](#module_utils/export)
    * [._exportVariable(scope, name, variable, [options])](#module_utils/export._exportVariable)
    * [._exportObject(scope, obj, [options])](#module_utils/export._exportObject)
    * [._deepExportObject(scope, prefix, obj, [options])](#module_utils/export._deepExportObject)

<a name="module_utils/export._exportVariable"></a>

### utils/export.\_exportVariable(scope, name, variable, [options])
**Kind**: static method of [<code>utils/export</code>](#module_utils/export)

**Summary**: Exports variable to one of postman varaible scopes

**Access**: package

**See**: [Postman variable scopes](https://learning.postman.com/docs/sending-requests/variables/#variable-scopes)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| scope | <code>string</code> |  | Postman scope |
| name | <code>string</code> |  | Variable name. Postman variable will be accesible by this name |
| variable | <code>\*</code> |  | Varibale value, toString() value is used |
| [options] | <code>object</code> | <code>{}</code> | Options object |
| [options.printValue] | <code>boolean</code> | <code>false</code> | If set to true, 'key -> value' will be printed in console |

<a name="module_utils/export._exportObject"></a>

### utils/export.\_exportObject(scope, obj, [options])
**Kind**: static method of [<code>utils/export</code>](#module_utils/export)

**Summary**: Exports object to Postman scope without iteration over its netsted members. Nested objects are exported as .toString()

**Access**: package

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| scope | <code>string</code> |  | Postman scope |
| obj | <code>object</code> |  | Object to export |
| [options] | <code>object</code> | <code>{}</code> | Options @see [module:core/export._exportVariable](module:core/export._exportVariable) |

<a name="module_utils/export._deepExportObject"></a>

### utils/export.\_deepExportObject(scope, prefix, obj, [options])
Nulls are handled as non-object, see [typeof null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)

**Kind**: static method of [<code>utils/export</code>](#module_utils/export)

**Summary**: Exports object with nested objects to scope

**Access**: package

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| scope | <code>string</code> |  | Postman scope |
| prefix | <code>string</code> |  | Object name. Nested keys will be joined to it |
| obj | <code>object</code> |  | Object to export |
| [options] | <code>object</code> | <code>{}</code> | Options |
| [options.delimiter] | <code>string</code> | <code>&quot;&#x27;.&#x27;&quot;</code> | Delimeiter to join keys with |