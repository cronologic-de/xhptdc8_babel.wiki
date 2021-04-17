# github Action
## Commit files
### Usage of `--force` 
Always use this flag when committing binary files. This is to resolve the issue when committing files like `.exe` for example:
> Your local changes to the following files will be overwritten by merge

The case here because the `.exe` & `\bin` are excluded in `.gitignore`

So, instead of committing:
```YAML
    - name: Commit x64 EXE
      uses: EndBug/add-and-commit@v7.0.0
      with:
          author_name: Internal Workflow Action
          message: ${{env.COMMIT_MSG}}
          add: ${{env.X64_EXE_REPO_PATH}}${{env.X64_EXE_NAME}}
```

we use `--force`
```YAML
    - name: Commit x64 EXE
      uses: EndBug/add-and-commit@v7.0.0
      with:
          author_name: Internal Workflow Action
          message: ${{env.COMMIT_MSG}}
          add: ${{env.X64_EXE_REPO_PATH}}${{env.X64_EXE_NAME}} --force
```
Useful Links: [here](https://appuals.com/how-to-fix-git-error-your-local-changes-to-the-following-files-will-be-overwritten-by-merge/)

---

# Go
## Build
### Error: unsupported GOOS/GOARCH pair
When setting a new value of GOOS/GOARCH, and getting this error, then:
1. Check this pair is already supported by Go installation on your machine
```CMD
go tool dist list
```
If you get the pair supported in the list, e.g.:
```CMD
windows/386
```
then, go to step #2

2. Check you didn't write either of them with _leading or trailing spaces_. You can display the values to check. 

Useful Links: [here](https://youtrack.jetbrains.com/issue/GO-9093)

### Set `gcc` compiler 
In order to build `x86` or `x64` versions of the application, with `CGO` support, one simple way is to change the `gcc` compiler in the path. To do that, you simply:
1. Make sure you have the corresponding `gcc` compiler installed, and get its `bin` path, e.g. 
for `x86`:
```CMD
F:\Work\msys64\mingw64\x86_64-w64-mingw32\bin
```

With gcc version:
```CMD
gcc --version

gcc (MinGW-W64 i686-posix-dwarf, built by Brecht Sanders) 10.3.0
Copyright (C) 2020 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

And, for `x64`:
```CMD
F:\Work\msys64\mingw64\bin
```

With gcc version:
```CMD
gcc --version

gcc (Rev6, Built by MSYS2 project) 10.2.0
Copyright (C) 2020 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

2. Check your windows `PATH` environment variable. Here you need a command line session opened in Windows, using `cmd` (Windows Run, cmd), to make all changes to `PATH` locally temporarily to the session, until build is done.
```CMD
set %PATH%
```
It will display the %PATH% values, e.g.
```CMD
Environment variable C:\Windows\system32; <<more paths>>; C:\Users\basse\go\bin;F:\Work\msys64\mingw64\x86_64-w64-mingw32\bin;
```

If you are building `x64`, you need to remove _F:\Work\msys64\mingw64\x86_64-w64-mingw32\bin_ from the path, and add _F:\Work\msys64\mingw64\bin_ instead, use _set PATH=_ to set a new one:
```CMD
set PATH=C:\Windows\system32; <<more paths>>; C:\Users\basse\go\bin;F:\Work\msys64\mingw64\bin;
```

### Use platform-specific application libraries with CGO
For our xHPTDC8 driver, we have two libraries: 
1. xhptdc8_driver.lib for x86 platform.
2. xhptdc8_driver_64.lib for x64 platform.

Beside setting the environment to build properly for both `gcc` and Go env, the code should also use the corresponding right driver library version, for this reason we use the following in the code:
```Go
/*
	#cgo CFLAGS: -Wall -g -I../../../../lib/include/
	#cgo 386   LDFLAGS: -L./ -l:../../../../lib/x86dummy/xhptdc8_driver
	#cgo amd64 LDFLAGS: -L./ -l:../../../../lib/x64dummy/xhptdc8_driver_64.lib
	#include "xhptdc8_interface.h"
*/
import "C"
```

Using the library version corresponding to the build constraint mentioned after `#cgo` directive.

Useful Links: [here](https://golang.org/cmd/cgo/)