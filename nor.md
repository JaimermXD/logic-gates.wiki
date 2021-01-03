## `nor(input: Input): Output`

Short way of using the NOR gate.

### Parameters

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`input` | _Input_ | none | The gate's input. |

### Returns

_Output_ - The gate's output.

### Example

```js
const { nor } = require("@jaimermxd/logic-gates");

var res = nor([false, true]);

console.log(res); // false
```

