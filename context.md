<a name="module_utils/context"></a>

## utils/context
Context manipulation. Store sencetive data between requests

**Requires**: [<code>utils/export</code>](#module_utils/export)

* [utils/context](#module_utils/context)
    * [._getDefinedContextKeys(contextName)](#module_utils/context._getDefinedContextKeys) ⇒ <code>Array.&lt;string&gt;</code>
    * [.getContext(contextName, [options])](#module_utils/context.getContext) ⇒ <code>object</code>
    * [.setContext(contextName, obj, [options])](#module_utils/context.setContext)
    * [.clearContext(contextName, [options])](#module_utils/context.clearContext)

<a name="module_utils/context._getDefinedContextKeys"></a>

### utils/context.\_getDefinedContextKeys(contextName) ⇒ <code>Array.&lt;string&gt;</code>
**Kind**: static method of [<code>utils/context</code>](#module_utils/context)

**Summary**: Returns all keys from environment scope that start with given string (context name)

**Returns**: <code>Array.&lt;string&gt;</code> - keys - Matching keys

**Access**: package

| Param | Type | Description |
| --- | --- | --- |
| contextName | <code>string</code> | Context name |

<a name="module_utils/context.getContext"></a>

### utils/context.getContext(contextName, [options]) ⇒ <code>object</code>
**Kind**: static method of [<code>utils/context</code>](#module_utils/context)

**Summary**: Reads context from environment by context name

**Returns**: <code>object</code> - context - Context object

**Access**: public

| Param | Type | Description |
| --- | --- | --- |
| contextName | <code>string</code> | Context name |
| [options] | <code>object</code> | Currently unused |

<a name="module_utils/context.setContext"></a>

### utils/context.setContext(contextName, obj, [options])
**Kind**: static method of [<code>utils/context</code>](#module_utils/context)

**Summary**: Writes object to environment. Nested objects not supported

**Access**: public

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| contextName | <code>string</code> |  | Context name |
| obj | <code>object</code> |  | Flat object to save in environment |
| [options] | <code>object</code> | <code>{}</code> | Options |
| [options.clear] | <code>boolean</code> | <code>false</code> | If true, clears context before writing values |

<a name="module_utils/context.clearContext"></a>

### utils/context.clearContext(contextName, [options])
**Kind**: static method of [<code>utils/context</code>](#module_utils/context)

**Summary**: Clears context

**Access**: public

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| contextName | <code>string</code> |  | Context name |
| [options] | <code>object</code> | <code>{}</code> | Options |
| [options.soft] | <code>boolean</code> | <code>false</code> | If true, sets all existing context fields to empty string. Else completely erases variable from environment |