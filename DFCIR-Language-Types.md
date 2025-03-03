# DFCIR Language Types

***
## Driver Types

Driver types specify the "source" from which the data "comes from": whether it is a generic stream of potentially infinite data values (`dfcir.stream`), run-time CPU-specified constant (`dfcir.scalar`) or a numeric literal (`dfcir.const`).

### Stream (`dfcir.stream`)

Streams are generic drivers of potentially infinite data values of the provided data type.
Every other driver type (e.g. `!dfcir.scalar`) can be safely reinterpreted as a generic stream,
but not every generic stream can be safely reinterpreted as a different driver.

**Parameters:**
* _"mlir::Type" : $streamType_ - the type of data which passes through the stream.

**Interfaces:**
* _DFType_

**Assembly form:**
`!dfcir.stream< $streamType >`

**Examples:**
* `!dfcir.stream<!dfcir.fixed<false, 32, 0>>` - a stream of unsigned 32-bit integers.
* `!dfcir.stream<!dfcir.float<8, 24>>` - a stream of IEEE-754 32-bit floating point values.

### Scalar (`dfcir.scalar`)

Scalars are drivers with a single element, whose value is constant, but it is not a numeric literal. Scalar inputs/outputs in a kernel usually mean connections from/to CPU, which sets a constant value prior to/after the execution. A scalar can be safely reinterpreted as generic stream, but not vice versa.

**Parameters:**
* _"mlir::Type" : $scalarType_ - the type of value which is assigned to a scalar value.

**Interfaces:**
* _DFType_

**Assembly form:**
`!dfcir.scalar< $scalarType >`

**Examples:**
* `!dfcir.scalar<!dfcir.fixed<false, 32, 0>>` - an unsigned 32-bit scalar value.
* `!dfcir.scalar<!dfcir.float<8, 24>>` - an IEEE-754 32-bit floating point scalar value.

### Constant (`dfcir.const`)

Constants are drivers with a single element, whose value is constant and is a numeric literal. A constant can be safely reinterpreted as a scalar value or as a generic stream, but not vice versa.

**Parameters:**
* _"mlir::Type" : $constType_ - the type of value which is assigned to the constant.

**Interfaces:**
* _DFType_

**Assembly form:**
`!dfcir.const< $constType >`

**Examples:**
* `!dfcir.const<!dfcir.fixed<false, 32, 0>>` - an unsigned 32-bit constant value.
* `!dfcir.const<!dfcir.float<8, 24>>` - an IEEE-754 32-bit floating point constant value.

***
## Data Types

Data types specify the exact nature of the streamed data: its range of values and/or its structure (for complex types). Basic data types do not depend on other existing data types, while complex data types are built upon pre-existing data types.

### Basic Data Types

#### Fixed Point Value (`dfcir.fixed`)

Artbitrary width and precision fixed point value. The type specifies whether its corresponding values are signed (for signed values two's complement form is used) and the exact amounts of bits for integer and fraction parts respectively. If the type is signed, then an additional sign bit is added to the type's total bitwidth. Total type bitwidth takes into account the presence of the sign bit, the amount of bits for the integer part and the amount of bits for the fraction part. If the fraction part bits are absent, the type specifies only integer values.

**Parameters:**
* _"bool" : $sign_ - a boolean value which describes whether the values of the type are signed or not.
* _"unsigned" : $integerBits_ - the amount of bits for the integer part.
* _"unsigned" : $fractionBits_ - the amount of bits for the fraction part.

**Interfaces:**
* SVSynthesizable

**Assembly form:**
`!dfcir.fixed< $sign, $integerBits, $fractionBits >`

**Examples:**
* `!dfcir.fixed<false, 32, 0>` - an unsigned 32-bit constant value.
* `!dfcir.fixed<true, 16, 16>` - a signed 33-bit value where 16 bits are reserved for fraction.

#### Floating Point Value (`dfcir.float`)

Arbitrary width and precision floating point value, based on IEEE-754 format. The type specifies the exact amounts of bits for the exponent and fraction parts respectively. All floating point types are signed. Total type bitwidth takes into account the sign bit, the amount of bits for the exponent part and the amount of bits for the fraction part.

**Parameters:**
* _"unsigned" : $exponentBits_ - the amount of bits for the exponent part.
* _"unsigned" : $fractionBits_ - the amount of bits for the fraction part.

**Interfaces:**
* SVSynthesizable

**Assembly form:**
`!dfcir.float< $exponentBits, $fractionBits >`

**Examples:**
* `!dfcir.float<8, 23>` - IEEE-754 32-bit floating point value.
* `!dfcir.fixed<11, 52>` - IEEE-754 64-bit floating point value.

#### Raw Bit Vectors (`dfcir.rawbits`)

Arbitrary width untyped bit vector. The type specifies the exact amount of bits for the vector. Any other data type can be safely reinterpreted as an untyped bit vector. Most arithmetic operations are not allowed on untyped bit vectors, requiring an explicit cast to the concrete type instead.

**Parameters:**
* _"unsigned" : $bit_ - the amount of bits for the bit vector.

**Interfaces:**
* SVSynthesizable

**Assembly form:**
`!dfcir.rawbits< $bits >`

**Examples:**
* `!dfcir.rawbits<32>` - 32-bit untyped bit vector.

### Complex Data Types

#### Complex Value (`dfcir.complex`)

#### User-Defined Struct (`dfcir.struct`)

#### Vector of Elements (`dfcir.vector`)

