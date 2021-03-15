# Library Structure

## Separate Utility DLLs
 
Answering the question:
Which is better:
a) Output a single .dll that contains both the original driver and the utility functions in a single dll
b) Create a separate dll, users link with both dlls.

We have the following alternatives:
1. Completely Separate DLLs, with the same functions signatures (interface).
2. One DLL has both, with a different function name for every implementation, e.g. with a prefix "test_".
3. One DLL has both, with a parameter in every function's argument to determine the mode, test or live.

In the dummy interface, including the driver original source code is not preferred for the following reasons:
1. Intellectual Properties
2. Confusion
The alternative is to create a "dummy" structure and use it.

