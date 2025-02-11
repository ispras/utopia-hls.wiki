# DFCIR Language Operations

***
Operation arguments are denoted with symbolic names with a preceding `$`. Notation `$arg*` means a short form of `$arg-name : $arg-type`. Brackets <b>[[]]</b> (in bold) mean optional arguments. Brackets <b>[[]]*</b> (in bold) mean repetition of 0 or more times. Notation `width($arg)` refers to the bitwidth of the argument `$arg`.

## Declarations

### Kernel declaration (`dfcir.kernel`)

Declares a DFCIR kernel with the provided name and body. Only top-level `ModuleOp` can use this operation.

**Arguments:**
* _StrAttr : $name (attribute)_ - quoted symbolic name for the kernel.

**Results:**
None

**Traits:**
* _NoRegionArguments_
* _NoTerminator_
* _SingleBlock_

**Assembly form:**

```
dfcir.kernel $name {
 ...
}
```

**Examples:**
* kernel which takes unsigned 32-bit values and passes them to the output.
```
dfcir.kernel "Passthrough" {
  %input = dfcir.input<!dfcir.fixed<false, 32, 0>>("input")
  %output = dfcir.output<!dfcir.fixed<false, 32, 0>>("output") <= %input: !dfcir.stream<!dfcir.fixed<false, 32, 0>>
}
```

### Scalar input declaration (`dfcir.scalarInput`)

Declares a named scalar value input. Only `dfcir.kernel` can use this operation.

**Arguments:**
* _StrAttr : $name (attribute)_ - quoted symbolic name for the scalar value input.
* _"mlir::Type" : $resInnerType (implicit attribute)_ - the type of data passed through the scalar value.

**Results:**
* _Scalar< $resInnerType > : $res_ - resulting scalar value input.

**Interfaces:**
* _NamedOpVal_
* _InputOpInterface_
* _ConstantInputInterface_

**Assembly form:**

```
dfcir.scalarInput< $resInnerType > ( $name )
```

**Examples:**
* scalar value input named "size" which takes an unsigned 32-bit value.
```
dfcir.scalarInput<!dfcir.fixed<false, 32, 0>>("size")
```

### Input stream declaration (`dfcir.input`)

Declares a named stream input. May optionally have a strobing stream. Only `dfcir.kernel` can use this operation.

**Arguments:**
* _StrAttr : $name (attribute)_ - quoted symbolic name for the stream input.
* _Stream : $ctrl (optional operand)_ - strobing stream; accepts the current input if current value in $ctrl is not an empty bit vector, otherwise the current input is discarded.
* _"mlir::Type" : $resInnerType (implicit attribute)_ - the type of data passed through the stream.

**Results:**
* _Stream< $resInnerType > : $res_ - resulting stream input.

**Interfaces:**
* _NamedOpVal_
* _InputOpInterface_

**Assembly form:**

<pre>
dfcir.input< $resInnerType > ( $name <b>[[</b> , $stream* <b>]]</b> )
</pre>

**Examples:**
* input stream named "x" which takes an unsigned 32-bit value.
```
dfcir.input<!dfcir.fixed<false, 32, 0>>("x")
```
* input stream named "strobed" which takes an unsigned 32-bit value with strobbing on stream "%x".
```
dfcir.input<!dfcir.fixed<false, 32, 0>>("strobed", %x: !dfcir.stream<!dfcir.fixed<false, 1, 0>>)
```

### Scalar output declaration (`dfcir.scalarOutput`)

### Output stream declaration (`dfcir.output`)

### Constant declaration (`dfcir.constant`)

### Connection declaration (`dfcir.connect`)

***
## Computations

### Bit extraction (`dfcir.bits`)

Extracts a range of bits. The bitrange boundaries are inclusive, zero-based and should not exceed original value's bitwidth. The bits are extracted from the range `[max($left, $right); min($left, $right)]`. The result's width must be equal to `max($left, $right) - min($left, $right) + 1`.

**Arguments:**
* _Stream/Scalar/Const : $input (operand)_ - the value to extract bits from.
* _IntegerAttr : $left (attribute)_ - the left bitrange boundary.
* _IntegerAttr : $right (attribute)_ - the right bitrange boundary.

**Results:**
* _$resType : $res_ - bit extraction result.

**Assembly form:**

```
dfcir.bits ( $input*, $left, $right ) : $resType
```

**Driver type compatibility:**

| `$input` driver | `$res` driver                 |
| --------------- | ----------------------------- |
| `const`         | `stream` / `scalar` / `const` |
| `scalar`        | `scalar` / `const`            |
| `stream`        | `stream`                      |

**Data type compatibility:**

| `$input` type                 | `$res` type                                            |
| ----------------------------- | ------------------------------------------------------ |
| `fixed` / `float` / `rawbits` | `rawbits<max($left, $right) - min($left, $right) + 1>` |

**Examples:**
* extract 16 bits in range `[15:0]` from a 32-bit unsigned integer scalar value `%x` and treat the result as a stream of 16-bit bitvectors.
```
dfcir.bits(%x: !dfcir.scalar<!dfcir.fixed<false, 32, 0>>, 15, 0) : !dfcir.stream<!dfcir.rawbits<16>>
```

### Bit concatenation (`dfcir.cat`)

Concatenates bit representations of two values. The result's width must be equal to `width($first) + width($second)`.

**Arguments:**
* _Stream/Scalar/Const : $first (operand)_ - first value to be concatenated.
* _Stream/Scalar/Const : $second (operand)_ - second value to be concatenated.

**Results:**
* _$resType : $res_ - bit concatenation result.

**Assembly form:**

```
dfcir.cat ( $first*, $second* ) : $resType
```

**Driver type compatibility:**

| `$first` driver               | `$second` driver              | `$res` driver                 |
| ----------------------------- | ----------------------------- | ----------------------------- |
| `const`                       | `const`                       | `stream` / `scalar` / `const` |
| `scalar`                      | `scalar` / `const`            | `stream` / `scalar`           |
| `scalar` / `const`            | `scalar`                      | `stream` / `scalar`           |                
| `stream`                      | `stream` / `scalar` / `const` | `stream`                      |
| `stream` / `scalar` / `const` | `stream`                      | `stream`                      |

**Data type compatibility:**

| `$first` type                 | `$second` type                | `$res` type                                 |
| ----------------------------- | ----------------------------- | ------------------------------------------- |
| `fixed` / `float` / `rawbits` | `fixed` / `float` / `rawbits` | `rawbits< width($first) + width($second) >` |

**Examples:**
* concatenate 16-bit unsigned integer constant value `%x` and 16-bit unsigned integer scalar value `%y` to produce a stream of 32-bit bitvectors.
```
dfcir.cat(%x: !dfcir.const<!dfcir.fixed<false, 16, 0>>, %y: !dfcir.scalar<!dfcir.fixed<false, 16, 0>>) : !dfcir.stream<!dfcir.rawbits<32>>
```

### Data/driver reinterpretation (`dfcir.cast`)

Allows driver and data type casting. Only valid driver and data type casting is allowed (check tables `Driver type compatibility` and `Data type compatibility`). Casting may have a specified latency (`-1` if not specified or if symbol `?` is specified).

**Arguments:**
* _Stream/Scalar/Const : $first (operand)_ - first value to be concatenated.
* _IntegerAttr : $latency (optional attribute; -1 if not specified or if symbol `?` is specified)_ - cast's latency (in pipeline stages).

**Results:**
* _$resType : $res_ - casting result.

**Interfaces:**
* _Scheduled_
* _UnaryOpInterface_

**Assembly form:**

<pre>
dfcir.cast <b>[[</b> [$latency] <b>]]</b> ( $first* ) : $resType
</pre>

**Driver type compatibility:**

| `$first` driver | `$res` driver                 |
| --------------- | ----------------------------- |
| `const`         | `stream` / `scalar` / `const` |
| `scalar`        | `scalar` / `const`            |
| `stream`        | `stream`                      |

**Data type compatibility:**

| `$first` type                 | `$res` type                                                                                                |
| ----------------------------- | ------------------------------------------------------                                                     |
| `fixed` / `float` / `rawbits` | `rawbits`; the values are interpreted as raw bit vectors, which are expanded/shrunk (from the MSB) to fit the result type width |
| `rawbits`                     | `fixed` / `float` / `rawbits`; the values are expanded/shrunk (from the MSB) to fit the result type width and are interpreted as values of the specified type |
| ... | ... |

**Examples:**
* reinterpret 16-bit unsigned integer constant value `%x` as a stream of 16-bit rawbit vectors and truncate the result to 8 bits (latency is unknown).
```
dfcir.cat [?] (%x: !dfcir.const<!dfcir.fixed<false, 16, 0>>) : !dfcir.stream<!dfcir.rawbits<8>>
```

### Addition (`dfcir.add`)

Performs addition on two operands. Addition may have a specified latency (`-1` if not specified or if symbol `?` is specified).

**Arguments:**
* _Stream/Scalar/Const : $first (operand)_ - first value to be used in addition.
* _Stream/Scalar/Const : $second (operand)_ - second value to be used in addition.
* _IntegerAttr : $latency (optional attribute; -1 if not specified or if symbol `?` is specified)_ - cast's latency (in pipeline stages).

**Results:**
* _$resType : $res_ - addition result.

**Interfaces:**
* _Scheduled_
* _BinaryOpInterface_

**Assembly form:**

<pre>
dfcir.add <b>[[</b> [$latency] <b>]]</b> ( $first* , $second* ) : $resType
</pre>

**Driver type compatibility:**

| `$first` driver               | `$second` driver              | `$res` driver                 |
| ----------------------------- | ----------------------------- | ----------------------------- |
| `const`                       | `const`                       | `stream` / `scalar` / `const` |
| `scalar`                      | `scalar` / `const`            | `stream` / `scalar`           |
| `scalar` / `const`            | `scalar`                      | `stream` / `scalar`           |                
| `stream`                      | `stream` / `scalar` / `const` | `stream`                      |
| `stream` / `scalar` / `const` | `stream`                      | `stream`                      |

**Data type compatibility:**

| `$first` type                 | `$second` type                | `$res` type                                 |
| ----------------------------- | ----------------------------- | ------------------------------------------- |
| `fixed<sign, n, m>`           | `fixed<sign, n, m>`           | `fixed<sign, n, m`                          |
| `float<n, m>`                 | `float<n, m>`                 | `float<n, m>`                               |

**Examples:**
* add 16-bit unsigned integer constant value `%x` to a 16-bit unsigned integer stream value `%y` to get a stream of 16-bit unsigned integer values (latency is 5).
```
dfcir.add [5] (%x: !dfcir.const<!dfcir.fixed<false, 16, 0>>, %y: !dfcir.stream<!dfcir.fixed<false, 16, 0>>) : !dfcir.stream<!dfcir.fixed<false, 16, 0>>
```

### Subtraction (`dfcir.sub`)

### Multiplication (`dfcir.mul`)

### Division (`dfcir.div`)

### Division remainder (`dfcir.rem`)

### Module divison (`dfcir.mod`)

### Negative value (`dfcir.neg`)

### Logical "AND" (`dfcir.and`)

### Logical "OR" (`dfcir.or`)

### Logical "XOR" (`dfcir.xor`)

### Logical "NOT" (`dfcir.not`)

### "Less" comparison (`dfcir.less`)

### "Less or equal" comparison (`dfcir.lessEq`)

### "Greater" comparison (`dfcir.greater`)

### "Greater or equal" comparison (`dfcir.greaterEq`)

### "Equal" comparison (`dfcir.eq`)

### "Not equal" comparision (`dfcir.notEq`)

***
## Control

### Multibit Multiplexer (`dfcir.mux`)

### Stream offset (`dfcir.offset`)

### Simple counter (`dfcir.simpleCounter`)

### Create counter chain (`dfcir.createCc`)

### Add counter to counter chain (`dfcir.addCounter`)

***
## Timing

### Latency (`dfcir.latency`)

Defines a FIFO with specified number of pipeline stages.

**Arguments:**
* _Stream / Scalar / Const : $input (operand)_ - the input to set latency for.
* _IntegerAttr : $latency (attribute)_ - the number of pipeline stages.

**Results:**
* _$resType : $res_ - the same input value (with the same type) "delayed" for the specified amount of pipeline stages.

**Interfaces:**
* _Scheduled_

**Traits:**
// Add `SameOperandResultType`


**Assembly form:**

<pre>
dfcir.latency [$latency] ( $input* ) : $resType
</pre>

**Examples:**
* set a FIFO of 5 pipeline stages for the stream named `%x` of 32-bit unsigned integer values.
```
dfcir.latency[5] (%x: !dfcir.stream<!dfcir.fixed<false, 32, 0>>) : !dfcir.stream<!dfcir.fixed<false, 32, 0>>
```