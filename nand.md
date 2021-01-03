## `nand(input: Input): Output`

Short way of using the NAND gate.

### Parameters

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`input` | _Input_ | none | The gate's input. |

### Returns

_Output_ - The gate's output.

### Example

```js
const { nand } = require("@jaimermxd/logic-gates");

var res = nand([false, true]);

console.log(res); // true
```

