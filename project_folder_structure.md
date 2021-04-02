# Library Folder Structure
## Layout 
    ./util          # util "Library Main Folder" that gathers Library projects: Library and supplementary projects
    ├── util/       # util "Library Project" files
    ├──   src/      # util source code that can be built using any C++ IDE/tool 
    ├──   msvscpp/  # Microsoft Visual Studio Project/Solution files  
    ├── projectN/   # Supplementary "ProjectN" (e.g. util_test) 
    ├──   src/      # ProjectN "Source Code" that can be built using any C++ IDE/tool
    ├──   msvscpp/  # Microsoft Visual Studio Project/Solution files 
    ├── include/    # All (shared) headers that can be used by other projects in the library 
    ├── bin/        # Binary output of the project, mainly built using github actions 
    ├── docs/       # Documentation 
    ├── msvscpp/    # Microsoft Visual Studio Solution that gathers ALL projects of the Library and supplementary projects 
    ├── toolN/      # "ToolN Project Folder" of any other tool that builds C++ code 
    └── README.md   # Readme file 

- _util_ is a sample name, that is replaced with the library name

## Specifications
| Folder/File  | Description |
| ------- | ----------- |
| Library Main Folder |  |
| Library Project |  |
| src |  |
| msvscpp |  |
| include |  |
| bin |  |
| docs |   |
| ProjectN |  |
| ToolN Project Folder |  |
