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

2. Check you didn't write either of them with spaces. You can display the values to check. 

Useful Links: [here](https://youtrack.jetbrains.com/issue/GO-9093)