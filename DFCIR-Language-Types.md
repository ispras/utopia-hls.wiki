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
* __DFType__

**Assembly form:**
`!dfcir.stream<$streamType>`

**Examples:**
* `!dfcir.stream<!dfcir.fixed<false, 32, 0>>`
* `!dfcir.stream<!dfcir.float<8, 24>>`

### Scalar (`dfcir.scalar`)

Scalars are drivers with a single element, whose value is constant, but it is not a numeric literal. Scalar inputs/outputs in a kernel usually mean connections from/to CPU, which sets a constant value prior to/after the execution. A scalar can be safely reinterpreted as generic stream, but not vice versa.

**Parameters:**
* _"mlir::Type" : $scalarType_ - the type of value which is assigned to a scalar value.

**Interfaces:**
* __DFType__

**Assembly form:**
`!dfcir.scalar<$scalarType>`

**Examples:**
* `!dfcir.scalar<!dfcir.fixed<false, 32, 0>>`
* `!dfcir.scalar<!dfcir.float<8, 24>>`

### Constant (`dfcir.const`)

***
## Data Types

Data types specify the exact nature of the streamed data: its range of values and/or its structure (for complex types). Basic data types do not depend on other existing data types, while complex data types are built upon pre-existing data types.

### Basic Data Types

#### Fixed Point Integer (`dfcir.fixed`)

#### Floating Point Value (`dfcir.float`)

#### Raw Bit Vectors (`dfcir.rawbits`)

### Complex Data Types

#### Complex Value (`dfcir.complex`)

#### User-Defined Struct (`dfcir.struct`)

#### Vector of Elements (`dfcir.vector`)

