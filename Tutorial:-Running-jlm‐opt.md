After building `jlm-opt` (see the [README](https://github.com/phate/jlm?tab=readme-ov-file#bootstrap) for build details),
you can use it to optimize LLVM IR files.

This page shows step-by-step how you can convert a C file to LLVM IR, optimize the file with `jlm-opt`, and produce an executable.
Along the way it will also show how to dump `jlm-opt`'s internal RVSDG representation to a graph format for visualization.

### Dependencies
Since we build `jlm-opt` with LLVM 18, all the LLVM tools we use should also be version 18.

Install the tools and `clang` 18 for your system, e.g, using:
 - Ubuntu: `apt-get install llvm-18-dev clang-18`
 - Arch Linux: `pacman -S llvm18 clang18`

To find the location of LLVM binaries on your system, use `llvm-config-18 --bindir`.

### Our example C file
In this tutorial we will use the following C file, saved to disk as `tutorial.c`:
```c
#include <stdio.h>

int sum_of_squares(int max) {
    int sum = 0;
    for (int i = 0; i < max; i++) {
        sum += i * i;
    }
    return sum;
}

int main(int argc, char** argv) {
    int s = sum_of_squares(10);
    printf("sum: %d\n", s);
    return 0;
}
```

### Compiling C to LLVM IR
With the C file ready, we can use `clang` 18 to convert it to LLVM IR.
```sh
clang-18 tutorial.c -S -emit-llvm -Xclang -disable-O0-optnone -o tutorial.ll 
```

If the binary `clang-18` is not found, try instead using:
```sh
`llvm-config-18 --bindir`/clang <arguments>
```

The command produces a file called `tutorial.ll`, containing unoptimized LLVM IR for our C code.
The `-Xclang -disable-O0-optnone` prevents `clang` from adding a "do not optimize" attribute to the functions.

If the C file needs special include paths or compiler options to work, add them to the above `clang` command.

### Passing the LLVM IR through `jlm-opt`
The file `tutorial.ll` can be processed by `jlm-opt` like so:
```sh
jlm-opt tutorial.ll -o tutorial-jlm.ll
```
This converts the LLVM IR to RVSDG, and then immediately converts it back to LLVM IR.
The resulting `tutorial-jlm.ll` has slight differences, and some unsupported attributes are lost, but otherwise the LLVM IR is mostly untouched.

### Visualizing the RVSDG with GraphViz
The output format can be changed using
```sh
jlm-opt tutorial.ll --output-format=dot -o tutorial-jlm.dot
```
and the resulting file can be visualized using the [online viewer](https://dot-tree-viz.vercel.app/).
Opening up the root region and the body of `sum_of_squares` looks like:
<img width="1543" height="918" alt="image" src="https://github.com/user-attachments/assets/449ebc4e-b6b8-490c-8499-1f9d5ef5ba14" />

### Running optimizations
In order to make `jlm-opt` do something, we need to specify optimization to be performed.
The full list of passes can be seen using `jlm-opt --help`, but we will run a single pass for now.

We can perform memory state encoding using the region aware ModRef summarizer using:
```sh
jlm-opt tutorial.ll --AAAndersenRegionAware --output-format=dot -o tutorial-aaara.dot
```

Again we use the `dot` output format to visualize:
<img width="1128" height="1115" alt="image" src="https://github.com/user-attachments/assets/45a0510d-bb9f-445b-9901-2932045fafde" />

As we can see, there is no longer a single memory state edge routed through everything.

### Compiling and executing the final LLVM IR
After using `jlm-opt` to optimize, the resulting LLVM IR can be turned into an object file using `clang -c`:
```sh
clang-18 -c tutorial-jlm.ll -o tutorial.o
```
If you specify flags like `-O2` here, it will enable optimizations in the backend, but not all the optimizations that would normally run when compiling C with `clang -O2`.

The resulting `tutorial.o` can then be linked together with other object files and libraries using `clang` again.
```
clang-18 tutorial.o -o tutorial
./tutorial # Prints sum: 285
```

### Running LLVM IR through LLVM's `mem2reg`
jlm currently has some trouble converting local stack varables (alloca instructions) into virtual registers.
To make `jlm-opt`'s job easier, we can process the LLVM IR with LLVM's `mem2reg` pass first.
This can be done as follows:

```sh
clang-18 tutorial.c -S -emit-llvm -Xclang -disable-O0-optnone -o tutorial.ll
opt-18 tutorial.ll -passes=mem2reg -S -o tutorial-m2r.ll
jlm-opt tutorial-m2r.ll <OPTIMIZATIONS> -o tutorial-m2r-jlm.ll
```

Again, if the program `opt-18` is not found, try ``` `llvm-config-18 --bindir`/opt ```.

The `jlm-opt` command can be customized to use whatever optimization sequence and output format you want.

For example, using `--AAAndersenRegionAware --output-format=dot` yields:
<img width="1864" height="561" alt="image" src="https://github.com/user-attachments/assets/e2cfcb82-9c38-4dcc-bf72-08647603c966" />
