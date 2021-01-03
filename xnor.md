## `xnor(input: Input): Output`

Short way of using the XNOR gate.

### Parameters

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`input` | _Input_ | none | The gate's input. |

### Returns

_Output_ - The gate's output.

### Example

```js
const { xnor } = require("@jaimermxd/logic-gates");

var res = xnor([false, true]);

console.log(res); // false
```

