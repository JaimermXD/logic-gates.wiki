## `or(input: Input): Output`

Short way of using the OR gate.

### Parameters

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`input` | [_Input_](https://github.com/JaimermXD/logic-gates/wiki/Input) | none | The gate's input. |

### Returns

[_Output_](https://github.com/JaimermXD/logic-gates/wiki/Output) - The gate's output.

### Example

```js
const { or } = require("@jaimermxd/logic-gates");

var res = or([false, true]);

console.log(res); // true
```

