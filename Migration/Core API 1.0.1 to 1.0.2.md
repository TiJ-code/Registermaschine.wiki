With the release of [Core v1.0.2](https://github.com/TiJ-code/Registermaschine/releases/tag/release-v1.0.2) a lot of small minor breaking API changes were introduced.

These classes were modified by this release:
- `dk.tij.registermaschine.api.config.ConfigInstruction`
  - Changed the datatype of constructor parameter `opcode` from `byte` to `int`.
  - Changed the return datatype of method `opcode()` from `byte` to `int`. **(Implicit, since the class is a Record)** 
- `dk.tij.registermaschine.api.compiling.ICompiledInstruction`
  - Changed the return datatype of method `opcode()` datatype from `byte` to `int`.
- `dk.tij.registermaschine.api.instructions.AbstractInstruction`
  - Changed the datatype of constructor parameter `opcode` from `byte` to `int`.
  - Changed the datatype of public field `OpCode` from `byte` to `int`.
- `dk.tij.registermaschine.api.instructions.IInstructionSet`
  - Changed the datatype of parameter `opcode` of the `getHandler()` method from `byte` to `int`.
  - Changed the datatype of parameter `opcode` of the `getMnemonic()` method from `byte` to `int`.
  - Changed the datatype of parameter `opcode` of the `contains()` method from `byte` to `int`.
  - Changed the return datatype of method `getOpcode` from `byte` to `int`.
  
