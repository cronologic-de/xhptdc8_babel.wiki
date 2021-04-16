# github Action
## commit files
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