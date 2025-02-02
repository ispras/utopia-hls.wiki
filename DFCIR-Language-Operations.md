# DFCIR Language Operations

***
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
dfcir.scalarInput< $resInnterType > ($name)
```

**Examples:**
* scalar value input named "size" which takes an unsigned 32-bit value.
```
dfcir.scalarInput<!dfcir.fixed<false, 32, 0>>("size")
```

### Input declaration (`dfcir.input`)

### Scalar output declaration (`dfcir.output`)

### Constant declaration (`dfcir.constant`)

### Connection declaration (`dfcir.connect`)

***
## Computations

### Bit extraction (`dfcir.bits`)

### Bit concatenation (`dfcir.cat`)

### Data/driver reinterpretation (`dfcir.cast`)

### Addition (`dfcir.add`)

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