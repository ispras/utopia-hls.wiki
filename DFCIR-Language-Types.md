# DFCIR Language Types

***
## Driver Types

Driver types specify the "source" from which the data "comes from": whether it is a generic stream of potentially infinite data (`dfcir.stream`), run-time CPU-specified constant (`dfcir.scalar`) or a numeric literal (`dfcir.const`).

### Stream (`dfcir.stream`)

### Scalar (`dfcir.scalar`)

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

