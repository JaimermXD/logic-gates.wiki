## `not(input: Input): Output`

Short way of using the NOT gate.

### Parameters

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`input` | [_Input_](https://github.com/JaimermXD/logic-gates/wiki/Input) | none | The gate's input. |

### Returns

[_Output_](https://github.com/JaimermXD/logic-gates/wiki/Output) - The gate's output.

### Example

```js
const { not } = require("@jaimermxd/logic-gates");

var res = not([false, true]);

console.log(res); // [ true, false ]
```

