## `XnorGate`

Class for the XNOR gate.

### Hierarchy

* `BaseGate`

  ↳ `XnorGate`

### Constructor

```js
new XnorGate(input: Input): XnorGate
```

#### Parameters

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`input` | [_Input_](https://github.com/JaimermXD/logic-gates/wiki/Input) | none | The gate's input. |

#### Returns

_XnorGate_ - The gate object.

### Properties

#### `input`

The gate's input.  
**Type:** [_Input_](https://github.com/JaimermXD/logic-gates/wiki/Input)

___

#### `output`

The gate's output.  
**Type:** [_Output_](https://github.com/JaimermXD/logic-gates/wiki/Output)

___

#### `truthTable`

The gate's truth table.  
**Type:** [_TruthTable_](https://github.com/JaimermXD/logic-gates/wiki/TruthTable)

### Methods

#### `static` `create(input: Input): BaseGate`

Create an instance of the gate.

**Parameters**

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`input` | [_Input_](https://github.com/JaimermXD/logic-gates/wiki/Input) | none | The gate's input. |

**Returns**

_BaseGate_ - The gate object.

___

#### `static` `getTruthTable(inputs?: number = 2): TruthTable`

Get the gate's truth table for the specified number of inputs.

**Parameters**

Name | Type | Default | Description |
:------: | :------: | :------: | :------: |
`inputs` | _number_ | 2 | The number of inputs for the truth table. |

**Returns**

[_TruthTable_](https://github.com/JaimermXD/logic-gates/wiki/TruthTable) - The truth table.

### Example

```js
const { XnorGate } = require("@jaimermxd/logic-gates");

var gate = XnorGate.create([false, true]);

console.log(gate.input); // [ false, true ]
console.log(gate.output); // false
console.log(gate.truthTable);

/*
[
  [ false, false, true ],
  [ false, true, false ],
  [ true, false, false ],
  [ true, true, true ]
]
*/

var table = XnorGate.getTruthTable(3);

console.log(table);

/*
[
  [ false, false, false, true ],
  [ false, false, true, false ],
  [ false, true, false, false ],
  [ false, true, true, true ],
  [ true, false, false, false ],
  [ true, false, true, true ],
  [ true, true, false, true ],
  [ true, true, true, false ]
]
*/
```