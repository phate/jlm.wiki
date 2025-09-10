The jlm wiki serves as a collection of documents for working with the `jlm` codebase.

At its heart, the jlm compiler uses an intermediate representation based on Regionalized Value State Dependence Graphs (RVSDG). You can read about its theoretical foundations in the [Publication section](https://github.com/phate/jlm?tab=readme-ov-file#publications) of the README.

## Using jlm
Details about building jlm can be found in the [README](https://github.com/phate/jlm?tab=readme-ov-file#bootstrap).

Depending on how the build is configured, building will create (a subset of) the following binaries:
 - `jlm-opt` can take a program written in LLVM IR, convert it into RVSDG, do some transformation on it, and output back into LLVM IR.
 - `jlc` is a helper that acts as a drop-in replacement for other C compilers, and uses `clang` + `jlm-opt` under the hood.
 - `jlm-hls` takes LLVM IR and does High Level Synthesis (HLS) to produce hardware descriptions in Verilog.

They will be located in `build-release` for release builds, and `build-debug` for debug builds.

TODO: Write examples of using `jlm-opt` here.

### Running optimization passes
The `jlm-opt` binary has a list of passes that can be printed using `jlm-opt --help`.
Adding the passes to the invocation of `jlm-opt` causes them to be invoked on the program in the specified order.

## See also
We host [doxygen documentation](https://phate.github.io/jlm/namespaces.html), which is automatically built from the master branch. 