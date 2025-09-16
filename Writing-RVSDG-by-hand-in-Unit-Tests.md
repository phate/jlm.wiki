When writing RVSDG transformation passes or analyses, is is helpful to also provide unit tests.
These tests often need a piece of RVSDG to operate on, which we can write by hand.

First, see the page about [[Adding and Running Unit Tests]].

## Unit Tests with RVSDG

Inside your unit test `.cpp` file, make sure you include the headers you need. A good starting point containing most of what you may need is:
```c++
#include <test-operation.hpp>
#include <test-registry.hpp>
#include <test-types.hpp>

#include <jlm/llvm/ir/operators/delta.hpp>
#include <jlm/llvm/ir/operators/lambda.hpp>
#include <jlm/llvm/ir/RvsdgModule.hpp>
#include <jlm/llvm/ir/types.hpp>
#include <jlm/rvsdg/control.hpp>
#include <jlm/rvsdg/gamma.hpp>
#include <jlm/rvsdg/Phi.hpp>
#include <jlm/rvsdg/simple-node.hpp>
#include <jlm/rvsdg/theta.hpp>
#include <jlm/rvsdg/view.hpp>
```

All tests that create their own RVSDG graph start with the same lines:

```c++
static void
TestRvsdgGraph()
{
  using namespace jlm;
  using namespace jlm::llvm;

  RvsdgModule rvsdgModule(jlm::util::FilePath(""), "", "");
  auto & graph = rvsdgModule.Rvsdg();
  auto & rootRegion = graph.GetRootRegion();
```

Within this graph you can create the nodes you want for your test.

### Types
When creating graphs it is important that the RVSDG types are correct. An input can not take its value from an output that is of the wrong type.
Here are some common types you may want to use:
```c++
// Generic value type that is only used in tests
const auto valueType = jlm::tests::ValueType::Create();

// The opaque pointer type, corresponding to llvm
const auto pointerType = PointerType::Create();

// Integers types of different sizes (number of bits)
const auto int1Type = rvsdg::BitType::Create(1);
const auto int32Type = rvsdg::BitType::Create(32);
const auto int64Type = rvsdg::BitType::Create(64);

// State types representing IO states and memory states
const auto ioStateType = IOStateType::Create();
const auto memoryStateType = MemoryStateType::Create();

// A function that takes two pointers and returns an int, i.e. the signature:
//     int32_t func(void* p, void* q);
// It also takes an IO state and memory state as inputs, and returns them as outputs.
// Without these, the function will not be able to read or write memory, or perform side effects.
const auto funcType = rvsdg::FunctionType::Create(
    { pointerType, pointerType, ioStateType, memoryStateType },
    { int32Type, ioStateType, memoryStateType });
```

### Creating Graph Imports
Creating an import is a simple way of getting a value of a chosen type "out of thin air".
Imports can only be created on the top level `rvsdg::Graph`.

The simplest import is a `rvsdg::GraphImport`:
```c++
// Take in a 32 bit int called "x"
const auto myInt = &rvsdg::GraphImport::Create(rvsdg, int32Type, "x");
```

When working with LLVM modules, imports have two types. This is because values are not actually imported, only references to the value.
The first type is the type of the target, such as a 32 bit int. The second type is the type of the reference. For regular values, the reference type is always the `pointerType`.
```c++
// Corresponds to the C code:
//     extern int32_t global;
const auto global = &GraphImport::Create(rvsdg, int32Type, pointerType, "global", linkage::external_linkage);
```

When importing functions, both the value type and the reference type are of the function type:
```c++
const auto func = &GraphImport::Create(rvsdg, funcType, funcType, "func", linkage::external_linkage);
```

The `GraphImport` classes are subclasses of `rvsdg::Output`, and can thus be used as inputs to other nodes or as region results.

### Creating Nullary Nodes (constants)
A nullary node is a node with no inputs, such as a constant integer value.
To create a constant 32-bit integer with the value 12 in the root region, use:
```c++
const auto & twelveNode = IntegerConstantOperation::Create(rootRegion, 32, 12);
```

#### The SimpleNode class

It is worth noting that all `Operation`s have to be wrapped inside a node to exist in the RVSDG.
There is a single class for representing all simple nodes (nodes without subregions), which is called `SimpleNode`.
The instance `twelveNode` from the previous section is one such `SimpleNode`.
It has a single output of type `rvsdg::BitType(32)`.
Access it using `twelveNode.output(0)`. (There is only a single output, so it has the index 0).

Different subclasses of `Operation` provide their own helper functions for creating `SimpleNode`s containing that exact operation.
There is also a generic helper function called `rvsdg::CreateOpNode<MyOperation>` which is used below.

### Creating binary operations
Let's create a plus operation for adding together the imported `myInt` and the constant 12.
```c++
const auto & addNode = rvsdg::CreateOpNode<IntegerAddOperation>({myInt, twelveNode.output(0)}, 32);
const auto result = addNode.output(0);
```

When creating nodes with inputs, we do not need to specify which region we are creating the node in.
The node is created in the same region as the outputs it takes its inputs from.

### Creating Graph Exports
Outputs that are unused risk being removed by dead node elimination.
To avoid this, graph exports can be added.
```c++
// Export the result of the addition we added above
rvsdg::GraphExport::Create(result, "result");
```

Just like for `GraphImport`, there is also an LLVM version which allows specifying some extra linkage info.

### Visualizing the RVSDG
To have a quick look at the RVSDG you have created so far, you can dump it to `stdout` using `rvsdg::view()`:
```c++
#include <cstdio>

  ...

rvsdg::view(graph, stdout);
```

### Creating Gamma Nodes (if/switch statements)
The first input of a Gamma Node is always of the type called `ControlType`.
The type must have as many alternatives as there are subregions in the gamma, 
and the value of the control input is used to pick which subregion of of the gamma node to execute.

To convert an arbitrary integer into a `ControlType`, we can use the `MatchOperation`.
The match operation converts specific integers into specific control values,
using a mapping.

For example, to make the integer 0 map to subregion 1, and all other integers map to subregion 0, use:
```c++
const auto matchResult = rvsdg::MatchOperation::Create(x, // the origin of the integer being matched
                                                       { { 0, 1 } }, // mapping the integer 0 to subregion 1
                                                       0, // default subregion, if no mapping matched
                                                       2  // number of subregion alternatives
    );
```

Any values that are needed inside any subregion of the gamma must be routed into the gamma as an *entry variable*.
Values that leave the gamma must be added as *exit variables*.

For example, to translate the C code
```c
if (x) {
    z = y + y;
} else {
    z = y;
}
```

create a `MatchOperation` and a `GammaNode` like so:
```c++
const auto matchResult = rvsdg::MatchOperation::Create(x, { { 0, 1 } }, 0, 2);
const auto gamma = rvsdg::GammaNode::create(matchResult, 2);
const auto entryVarY = gamma->AddEntryVar(y);

const auto yInsideSubregion0 = entryVarY.branchArgument[0];
const auto yInsideSubregion1 = entryVarY.branchArgument[1];
const auto & addNode = rvsdg::CreateOpNode<IntegerAddOperation>({yInsideSubregion0, yInsideSubregion0}, 32);

const auto zAfterGamma = gamma->AddExitVar({ addNode.output(0), yInsideSubregion1 });
```

### Creating Theta Nodes (loops)
TODO. Use ControlType for the predicate. 1 means keep looping.

### Creating Lambda Nodes (functions) + Load and Store nodes
In an RVSDG created from LLVM IR, the top level module consists of only lambda nodes (functions), delta nodes (global variables) and phi nodes (wrapper around mutually recursive functions and globals). All other types of nodes, such as theta, gamma and simple nodes, are inside lambda or delta nodes. If the test needs to emulate a genuine LLVM module, you can create lambda nodes and place your operations inside it.

We will create RVSDG representing the following function:
```c
int increment(int* p) {
    int oldValue = *p;
    int newValue = p + 1;
    *p = newValue;
    return oldValue;
}
```

First define the type of the function. A function that takes a single pointer and produces a single int32 has a type like:
```c++
const auto funcType = rvsdg::FunctionType::Create(
    { pointerType, ioStateType, memoryStateType },
    { int32Type, ioStateType, memoryStateType });
```
The `ioStateType` and `memoryStateType` are additional arguments and results, that are not a part of the C function signature.

TODO

## More examples

The file `tests/jlm/llvm/opt/DeadNodeEliminationTests.cpp` ([link](https://github.com/phate/jlm/blob/master/tests/jlm/llvm/opt/DeadNodeEliminationTests.cpp)) contains several test functions each creating small and specific RVSDG graphs.

Large functions containing some math can be found in `tests/jlm/llvm/opt/alias-analyses/LocalAliasAnalysisTests.cpp` ([link](https://github.com/phate/jlm/blob/master/tests/jlm/llvm/opt/alias-analyses/LocalAliasAnalysisTests.cpp))

See also the files `tests/TestRvsdg.hpp` ([link](https://github.com/phate/jlm/blob/master/tests/TestRvsdg.hpp)) and `tests/TestRvsdg.cpp` ([link](https://github.com/phate/jlm/blob/master/tests/TestRvsdg.cpp)) which contain classes defining RVSDG graphs, for use by tests.
These graphs are larger, and based on corresponding C code that can be seen in the documentation for each class. 