The major update to Registermaschine Core API v2.0.0 introduces substantial changes that will affect existing implementations, especially those built around the *instruction model.*

# Instruction Model

## Execution & Configuration

With the introduction of support for multiple instruction handlers per configured instruction, the instruction-processing mechanism has undergone fundamental redesign.
The former `AbstractInstruction` class has been replaced by a more lightweight and flexible `IStepHandler` interface.

As a result, the core abstraction for instructions now centres around the concept of executable steps. An instruction is composed of one or more `IStepHandler` instances that share a common execution context within a `ChainedInstruction`.

### XML Configuration Changes

**Instruction sets (i.e., XML configurations) are automatically migrated to the new XML schema.**

##### Example transformation:

*before*
```xml
<instruction  
        id="add"  
        opcode="0x01"  
        description="Adds register B to A"  
        handler="core.instructions.AdditionInstruction">  
    <operand type="register" concept="result" implicitValue="r0"/>  
    <operand type="register" concept="operand" implicitValue="r0"/>  
    <operand type="register" concept="operand"/>  
</instruction>
```
*after*
```xml
<instruction  
        id="add"  
        opcode="0x01"  
        description="Adds register B to A">  
    <operand type="register" concept="result"  name="result" implicitValue="r0"/>  
    <operand type="register" concept="operand" name="add1" implicitValue="r0"/>  
    <operand type="register" concept="operand" name="add2"/>  
  
    <chain>  
        <step handler="core.instructions.AdditionStepHandler">  
            <in ref="add1"/>  
            <in ref="add2"/>  
            <out to="result"/>  
        </step>  
    </chain>  
</instruction>
```

### Java Handler Migration

While XML configurations are migrated automatically, the corresponding Java handler implementations must be updated manually from `AbstractInstruction` to `IStepHandler`.
**`AbstractInstruction.java` has been completely deleted from Registermaschine Core API v2.0.0**.

##### Example migration:
Below is an example of how the core addition operation is migrated:

*Previous implementation* `AdditionInstruction.java`
```java
package dk.tij.registermaschine.core.instructions;

import dk.tij.registermaschine.core.compilation.api.compiling.ICompiledOperand;
import dk.tij.registermaschine.core.compilation.api.compiling.OperandConcept;
import dk.tij.registermaschine.core.instructions.api.AbstractInstruction;
import dk.tij.registermaschine.core.runtime.api.IExecutionContext;
import dk.tij.registermaschine.core.conditions.api.ICondition;

import java.util.Arrays;

public final class AdditionInstruction extends AbstractInstruction {
    public AdditionInstruction(byte opcode, int operandCount, ICondition condition) {
        super(opcode, operandCount, condition);
    }

    @Override
    public void validate(ICompiledOperand[] operands) {
        super.validate(operands);
        if (Arrays.stream(operands).noneMatch(o -> o.concept() == OperandConcept.RESULT))
            throw new RuntimeException(String.format("Instruction Handler %s expects 1 result operand",
                    this.getClass().getSimpleName()));
    }

    @Override
    public void executeInstruction(IExecutionContext context, ICompiledOperand[] operands) {
        long sum = 0;
        ICompiledOperand destination = null;

        for (ICompiledOperand op : operands) {
            if (op.concept() == OperandConcept.RESULT) {
                destination = op;
            } else if (op.concept() == OperandConcept.OPERAND) {
                sum += getValueFromOperand(context, op);
            }
        }

        boolean overFlow = (sum > Integer.MAX_VALUE) ||
                           (sum < Integer.MIN_VALUE);

        if (destination != null) {
            context.setFlags(sum < 0, sum == 0, overFlow);
            context.setRegister(destination.value(), (int) sum);
        }
    }
}
```

*New implementation* AdditionStepHandler.java`
```java
package dk.tij.registermaschine.core.instructions;

import dk.tij.registermaschine.core.compilation.api.compiling.ICompiledOperand;
import dk.tij.registermaschine.core.instructions.api.IStepHandler;
import dk.tij.registermaschine.core.runtime.api.IExecutionContext;

public class AdditionStepHandler implements IStepHandler {
    @Override
    public int requiredInputs() {
        return 2;
    }

    @Override
    public void execute(IExecutionContext context, ICompiledOperand[] operands, int[] inputIndices, int outputIndex) {
        long sum = 0;

        for (int inputIdx : inputIndices) {
            sum += context.getRegister(operands[inputIdx].value());
        }

        int intSum = (int) sum;

        boolean overflow = (sum > Integer.MAX_VALUE) || (sum < Integer.MIN_VALUE);

        context.setFlags(intSum < 0, intSum == 0, overflow);
        context.setRegister(operands[outputIndex].value(), intSum);
    }
}
```

##### Key Differences:
- Operand validation is now handled by the framework rather than manually in each handler.
- Input and output expectations are configured directly in the `IStepHandler` via the `requiredInputs()` and `hasOutput()` methods.
- Furthermore, there exists only once `IStepHandler` instance per extension without the need to introduce the singleton concept yourself. `IStepHandler` should mostly be stateless, and only act upon the operands given.
The simplified model enhances modularity, making the instruction pipeline more flexible, reusable, and easier to extend.

### Instruction Container
The instruction container abstraction (`IInstructionSet`) has been fundamentally restructured to support the new execution architecture. The new design reflexts the framework's transition from *single monolithic instruction handlers (`AbstractInstruction`)* to *composable step-based instructions* (`ChainedInstruction` with `IStepHandler` steps).

The `IInstructionSet` interface now manages two distinct yet linked entities:

| **Entity**           | **Purpose**                                                                 |
| -------------------- | --------------------------------------------------------------------------- |
| `ConfigInstruction`  | Static representation of the instruction defined in the configuration files |
| `ChainedInstruction` | Dynamic execution structure, linking one or more `IStepHandler` instances   |

Instead of mapping mnemonics or opcodes directly to `AbstractInstruction` handlers, the instruction set now maintains both configuration and execution chains in parallel. This allows for a richer, multi-step execution model while preservering backward traceability to configuration metadata.

##### `IInstructionSet` Breaking Changes:

| **Category**       | **Before**                                                         | **After**                                                                                                 |
| ------------------ | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| **Registration**   | `registrInstruction(ConfigInstruction)`                            | `register(ConfigInstruction, ChainedInstruction)`                                                         |
| **Handler Access** | `getHandler(String`)<br>`getHandler(byte)`                         | `getConfigInstruction(String)`<br>`getConfigInstruction(int)`<br>`get(int opcode)` → `ChainedInstruction` |
| **Prohibition**    | `prohibitInstructionHandler(Class<? extends AbstractInstruction>)` | `prohibitInstructionHandler(Class<? extends IStepHandler>)`                                               |
| **Lookup**         | `contains(byte)`                                                   | `contains(int opcode)`                                                                                    |
| **Lists**          | `getInstructions()` → `List<ConfigInstruction>`                    | `getConfigInstructions()` → `List<ConfigInstruction>`<br>`getInstructions()` → `List<ChainedInstruction>` |
##### Identifier Changes
- All byte-based lookups transitioned to `int` opcodes

##### Example Migration
*before*
```java
public class InstructionSet implements IInstructionSet {
    private final Map<Byte, AbstractInstruction> handlers = new HashMap<>();

    @Override
    public void registerInstruction(ConfigInstruction configInstruction) {
        handlers.put(configInstruction.opcode(), newInstance(configInstruction.handlerClass()));
    }

    @Override
    public AbstractInstruction getHandler(String mnemonic) {
        return handlers.get(resolveOpcode(mnemonic));
    }
}
```
*after*
```java
public class InstructionSet implements IInstructionSet {
    private final Map<Integer, ConfigInstruction> configMap = new HashMap<>();
    private final Map<Integer, ChainedInstruction> chainMap = new HashMap<>();

    @Override
    public void register(ConfigInstruction configInstruction, ChainedInstruction chainedInstruction) {
        configMap.put(configInstruction.opcode(), configInstruction);
        chainMap.put(configInstruction.opcode(), chainedInstruction);
    }

    @Override
    public ConfigInstruction getConfigInstruction(int opcode) {
        return configMap.get(opcode);
    }

    @Override
    public ChainedInstruction get(int opcode) {
        return chainMap.get(opcode);
    }
}
```

##### Migration Implications
- Implementers of `IInstructionSet` must now manage **two synchronised layers** - configuration and execution - instead of a single handler mapping.
- Because instructions may share step handlers within different execution chains, object identity and life-cycle management are centralised by the framework. Custom implementations should avoid maintaining state or singleton logic for `IStepHandler` instances.
- Since opcode mappings are now integer-based, any code relying on byte casting or offsets must be updated accordingly.
This redesign unifies instruction configuration and execution under a more modular, composable model that provides greatly enhanced flexibility and extensibility.
