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

Useful Links: [here](https://youtrack.jetbrains.com/issue/GO-9093), [Steps building CGO for both x86 & x64](https://github.com/cronologic-de/xhptdc8_babel/blob/main/.github/workflows/infoTool_build.yml)

### Set `gcc` compiler 
In order to build `x86` or `x64` versions of the application, with `CGO` support, one simple way is to change the `gcc` compiler in the path. To do that, you simply:
1. Make sure you have the corresponding `gcc` compiler installed, and get its `bin` path, e.g. 
for `x86`:
```CMD
F:\Work\mingw32\bin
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

Useful Links: [Steps building CGO for both x86 & x64](https://github.com/cronologic-de/xhptdc8_babel/blob/main/.github/workflows/infoTool_build.yml)

### Use platform-specific application libraries with CGO
For our xHPTDC8 driver, we have two libraries: 
1. xhptdc8_driver.lib for x86 platform.
2. xhptdc8_driver_64.lib for x64 platform.

Beside setting the environment to build properly for both `gcc` and Go env, the code should also use the corresponding right driver library version, for this reason we use the following in the code:
```Go
/*
	#cgo CFLAGS: -Wall -g -I../../../../lib/include/
	#cgo 386   LDFLAGS: -L./ -l:../../../../lib/x86dummy/xhptdc8_driver.lib
	#cgo amd64 LDFLAGS: -L./ -l:../../../../lib/x64dummy/xhptdc8_driver_64.lib
	#include "xhptdc8_interface.h"
*/
import "C"
```

Using the library version corresponding to the build constraint mentioned after `#cgo` directive.

Useful Links: [here](https://golang.org/cmd/cgo/), [Steps building CGO for both x86 & x64](https://github.com/cronologic-de/xhptdc8_babel/blob/main/.github/workflows/infoTool_build.yml)

### Errors related to C compiler, when using #cgo

You can get errors like:
```CMD 
# xhptdc8_info/xhptdc8_info_display
xhptdc8_info_display\utilities.go:20:34: undefined: Crono_int_t
xhptdc8_info_display\utilities.go:20:58: undefined: Crono_float_t
```

Or,
```CMD
# xhptdc8_info/xhptdc8_info_display
f:/work/mingw32/bin/../lib/gcc/i686-w64-mingw32/10.3.0/../../../../i686-w64-mingw32/bin/ld.exe: $WORK\b040\_x002.o: in function `cgo_572e53a1aa8e_Cfunc_xhptdc8_close':
/tmp/go-build/cgo-gcc-prolog:52: undefined reference to `xhptdc8_close'
```

In this case, just make sure you have set `CGO_ENABLED=1` to solve it all.

### Build Go code that uses CGO and Custom Library
If you have Go code that uses your custom libraries and uses CGO, you should make sure that:

1. **You have the proper `gcc` compiler on the path**.

Check gcc version using:
```CMD
gcc --version
```

Useful Links: [here](https://github.com/cronologic-de/xhptdc8_babel/wiki/cheat_sheet#set-gcc-compiler). 

2. **You've set the proper `GOOS/GOARCH`** combination to go environment to match the target platform you are building your code for.

Check them in go environment settings using:
```CMD
go env GOOS GOARCH
```

Useful Links: [here](https://github.com/cronologic-de/xhptdc8_babel/wiki/cheat_sheet#error-unsupported-goosgoarch-pair).

3. **You have `CGO_ENABLED=1'**

Check it in go environment settings using:
```CMD
go env CGO_ENABLED
```

Useful Links: [here](https://github.com/cronologic-de/xhptdc8_babel/wiki/cheat_sheet#errors-related-to-c-compiler-when-using-cgo)

All steps are found in [Steps building CGO for both x86 & x64](https://github.com/cronologic-de/xhptdc8_babel/blob/main/.github/workflows/infoTool_build.yml)

4. **You use `import "C"` & the correct `CGO` directives/libraries**
In go code, like:
```Go
/*
	#cgo CFLAGS: -Wall -g -I../../../../lib/include/
	#cgo 386   LDFLAGS: -L./ -l:../../../../lib/x86dummy/xhptdc8_driver
	#cgo amd64 LDFLAGS: -L./ -l:../../../../lib/x64dummy/xhptdc8_driver_64.lib
	#include "xhptdc8_interface.h"
*/
import "C"
``` 

Useful Links: [here](https://github.com/cronologic-de/xhptdc8_babel/wiki/cheat_sheet#use-platform-specific-application-libraries-with-cgo), [CGO](https://golang.org/pkg/cmd/cgo/)

### Error cannot find -l _library_ for 386 Build
Getting an error like:
```CMD
# runtime/cgo
F:/Work/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/10.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: skipping incompatible F:/Work/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/10.2.0/../../../../x86_64-w64-mingw32/lib/libmingwthrd.a when searching for -lmingwthrd
F:/Work/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/10.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: skipping incompatible F:/Work/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/10.2.0/../../../../x86_64-w64-mingw32/lib\libmingwthrd.a when searching for -lmingwthrd
F:/Work/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/10.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: skipping incompatible F:/Work/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/10.2.0/../../../../x86_64-w64-mingw32/lib/libmingwthrd.a when searching for -lmingwthrd
F:/Work/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/10.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: cannot find -lmingwthrd
```
When building go code for 386, even after installing `gcc`, this error will most probably mean that the `gcc` is of x64 version and you need to make sure that the x86 (386) version is installed and is set to the windows path.

x64 MinGW compilers installation is sometimes tricky, as you find the folder `x86_64-w64-mingw32` installed in a folder like _F:\Work\msys64\mingw64\x86_64-w64-mingw32_, but it doesn't really have the 386 libraries nor gcc.exe Win32 on it. In this case you need to install a pure MinGW32.

Useful Links: [MinGW32 for x64 Platforms](http://winlibs.com/), [Steps building CGO for both x86 & x64](https://github.com/cronologic-de/xhptdc8_babel/blob/main/.github/workflows/infoTool_build.yml)

 