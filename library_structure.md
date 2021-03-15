# Library Structure

## Separate Utility DLLs
 
Answering the question:
Which is better:
1. Output a single .dll that contains both the original driver and the utility functions in a single dll
2. Create a separate dll, users link with both dlls.

We have the following alternatives:
1. Completely Separate DLLs, with the same functions signatures (interface).
2. One DLL has both, with a different function name for every implementation, e.g. with a prefix "test_".
3. One DLL has both, with a parameter in every function's argument to determine the mode, test or live.

### Comparison
| Topic | Separate DLL | Single DLL, Different Functions | Single DLL, Single Function |
| ------------- | ------------- | ------------- | ------------- |
| Coding Complexity |
| Usage Complexity |

### xhptdc8_manager Structure
In the utility interface, including the driver original source code is not preferred for the following reasons:
1. Intellectual Properties.
2. Confusion.

### Objects/Files To Be Shared Any Way
1. Resource File. Including all the error messages returned by the driver, supporting multi-languages.
2.  

The alternative is to create a "dummy" structure and use it.

