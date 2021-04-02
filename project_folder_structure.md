# Library Folder Structure
## Layout 
    ./util          # util "Library Main Folder" that gathers Library projects: Library and supplementary projects
    ├── util/       # util "Library Project" files
    |   ├── src/    # util source code that can be built using any C++ IDE/tool 
    |   └── msvscpp/# Microsoft Visual Studio Project/Solution files  
    ├── projectN/   # Supplementary "ProjectN" (e.g. util_test) 
    |   ├── src/    # ProjectN "Source Code" that can be built using any C++ IDE/tool
    |   └── msvscpp/# Microsoft Visual Studio Project/Solution files 
    ├── include/    # All (shared) headers that can be used by other projects in the library 
    ├── bin/        # Binary output of the project, mainly built using github actions 
    ├── docs/       # Documentation 
    ├── msvscpp/    # Microsoft Visual Studio Solution gathers ALL projects of the Library and supplementary projects 
    ├── toolN/      # "ToolN Project Folder" of any other tool that builds C++ code 
    └── README.md   # Readme file 

- _util_ is a sample name, that is replaced with the library name

## Specifications
| Folder/File  | Description |
| ------- | ----------- |
| **Library Main Folder** | Gathers all library files and projects, the library and supplementary projects. Folder name is the library name.|
| **Library Project** | Project of the main library. A project folder has both the _source code_ that can be built using any tool or IDE, as well as the _tool project files_. For Microsoft Visual Studio, the sub-folder _tool project folder_. |
| **src** | Has the _source code_ files that can be built using any tool or IDE. It shouldn't contain any tool-specific project files. i.e. it shouldn't have _*.vcxproj_, _Release_, _*.sln_, etc...  |
| **msvscpp** | Has the building tool-specific project files, e.g. for MSVS: _*.vcxproj_, _Release_, _*.sln_, etc... Every tool should have its own folder like _msvscpp_. Folder of MSVS is always named `msvscpp`. |
| **include** | All (shared) headers that can be used by other projects _in the library_. If the header is used by external libraries (e.g. Dummy DLL), then it should be created in `.\lib\include` instead. |
| **bin** | Binary output of the project, mainly built using github actions. Building project shouldn't _normally_ output its binary files to this folder.  |
| **docs** | Documentation. |
| **ProjectN** | Same structure of `Library Project` mentioned above, one folder per every project (DLL, or EXE). |
| **Tool**_N_ **Project Folder** | Same like `msvscpp`, a folder for every tool, with its name _fixed_ for the tool in every library folder. |
