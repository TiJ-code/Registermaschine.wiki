# API Breaking Changes in Core v1.0.2

With the release of [Core v1.0.2](https://github.com/TiJ-code/Registermaschine/releases/tag/release-v1.0.2),
a minor breaking change has been introduced to the API.

This release updates the opcode representation throughout the API by changing the datatype from `byte` to `int`.
This change was made to provide a larger opcode range and improve consistency across the instruction handling and compilation APIs.

The following classes and interfaces have been modified:
- `dk.tij.registermaschine.api.config.ConfigInstruction`
  - Changed the constructor parameter `opcode` datatype from `byte` to `int`.
  - Changed the return datatype of the `opcode()` method from `byte` to `int`. *(Implicit change, as `ConfigInstruction` is a Java `Record`.)* 
- `dk.tij.registermaschine.api.compiling.ICompiledInstruction`
  - Changed the return datatype of the `opcode()` method datatype from `byte` to `int`.
- `dk.tij.registermaschine.api.instructions.AbstractInstruction`
  - Changed the constructor parameter `opcode` datatype from `byte` to `int`.
  - Changed the public field `OpCode` datatype from `byte` to `int`.
- `dk.tij.registermaschine.api.instructions.IInstructionSet`
  - Changed the `opcode` parameter datatype of the `getHandler()` method from `byte` to `int`.
  - Changed the `opcode` parameter datatype of the `getMnemonic()` method from `byte` to `int`.
  - Changed the `opcode` parameter datatype of the `contains()` method from `byte` to `int`.
  - Changed the return datatype of the `getOpcode` method from `byte` to `int`.
  
