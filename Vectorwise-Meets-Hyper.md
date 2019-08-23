In the following, we provide an overview of the project's source code, as well as suggest fixes for some common errors.

## Code Structure
### Entry Point
**src/hybrid/run.cpp**: this is the entry point for the experiments. To evaluate additional queries, add them to: `::unordered_set<std::string> q = {"1h",  "1v",  "1hv", "6h",  "6v", "6hv", "18h", "18v", "18hv"};`. This program will firstly compile the API header used by the Hyper code. Then, for each query it will compile the LLVM code if necessary, and run selected queries.

### Query Processing Algorithms
**src/benchmark/tpch/queries/qNUMBER.cpp**: in these files, you'll find the algorithms for processing queries using Hyper, Vectorwise or a combination of both. Furthermore, in the same file, in function _getQuery()_ you'll find the declaration of Vectorwise pipeline. 

**include/benchmark/tpch/Queries.hpp**: new queries or new algorithms (e.g. hybrid execution for a new query) can be declared here. Once this is done, you can create a new _.cpp_ or extend the existing one in **src/benchmark/tpch/queries**.

### Code Generation
**include(src)/hybrid/code\_generator.hpp(.cpp)**: contains functionality for generating Hyper code for TPC-H queries. At the moment, it is pretty useless and just writes the complete code into a .cpp-file. However, it can be extended to a complete code generation functionality. Refer to _cpp\_code\_generator_ from _Hawk-VLDBJ_ repository for an example.

### Code Compilation
**include(src)/hybrid/compilation\_engine.hpp(.cpp)**: contains functionality for compiling API header and cpp-code into a shared library. It provides two options for creating the shared library: from cpp to object files and then into shared library, or from cpp to LLVM code and then into shared library. We use clang compiler to create LLVM code. The implementation is motivated by _Hawk-VLDBJ_.

### Relevant Data and Function Definitions
**include/hybrid/hybrid\_datatypes.hpp**: contains definitions of several custom datatypes (e.g. signatures of compiled Hyper functions and help-structures for interpretation of Vectorwise data).

### Exception Handling
**include(src)/hybrid/hybrid\_exception.hpp(.cpp)**: custom exception to differentiate between issues caused by hybrid approaches and remaining functionality. Technically, it is a simple runtime exception with custom message.

### API Header
**include/hybrid/minimal\_api.hpp**: in order to speed up the compilation of hyper code, we use the concept of pre-compiled headers. Therefore, in this file we declare all dependencies of the compiled code and pre-compile this header before the first execution.

### Shared Library
**include(src)/hybrid/shared\_library.hpp(.cpp)**: a wrapper around _dlfcn_ that simplifies the usage of shared libraries.

## Common Errors
1. **_what():  Could not create dir 'cached': db-engine-paradigms/../data//cached/_**  
This error always occurs when the data is loaded for the first time. Just start the program again.

2. **_fatal error: file 'db-engine-paradigms/include/../*.hpp' has been modified since the precompiled header       'include/hybrid/minimal\_api.hpp.pch' was built_**  
If one of the headers included in the API header was changed, you'll have to remove the precompiled header and run the program again.

3. **_Some error similar to this:_**  
```
==12729==ERROR: AddressSanitizer: heap-use-after-free on address 0x606000001ca0 at pc 0x5555557e227e bp 0x7fffffffb320 sp 0x7fffffffaac8
READ of size 2 at 0x606000001ca0 thread T0
    #0 0x5555557e227d in __interceptor_strlen.part.24 (/home/pshevche/Documents/ovgu/hiwi/develop/db-engine-paradigms/build/debug/run_hybrid+0x28e27d)
    #1 0x7ffff70e2018 in std::basic_ostream<char, std::char_traits<char> >& std::operator<< <std::char_traits<char> >(std::basic_ostream<char, std::char_traits<char> >&, char const*) (/usr/lib/x86_64-linux-gnu/libstdc++.so.6+0x114018)
    #2 0x5555558c261a in main /home/pshevche/Documents/ovgu/hiwi/develop/db-engine-paradigms/src/hybrid/run.cpp:328
    #3 0x7ffff6440b96 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x21b96)
    #4 0x5555557b1959 in _start (/home/pshevche/Documents/ovgu/hiwi/develop/db-engine-paradigms/build/debug/run_hybrid+0x25d959)
```  
This error usually happens, if a symbol with the given name can't be found in a shared library. In our particular implementation, it is often caused by changing the signature of the compiled function. In order to fix the issue, you'll have to find the new name of the symbol. One way to do it is by running `nm -g src/hybrid/*.so`

4. **_error: PCH file was compiled for the target CPU XY but the current translation unit is being compiled for target YZ_**  
The reason behind this error is that the API header and the source code were compiled with different compiler settings. Make sure that the compilation flags in _compilation\_engine.cpp:precompileAPIHeader_, _compilation\_engine.cpp:compileQueryCPP_ and _compilation\_engine.cpp:linkQueryLib_ are the same. Once fixed, remove the pre-compiled header and re-run the program.  
Alternatively, this issue can occur if you copy the code to a remote machine together with the pre-compiled header. If the architectures of your and remote machines are different, you can observe such error. In this case, just remove the pre-compiled header at remote and re-run the evaluation.