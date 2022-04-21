### Step 1: Fork and create the repository of Mata Elang to your PC

```
git clone -branch <BRANCH_NAME> <REPOSITORY_URL>
``` 

Reference page : [Using Git](https://docs.github.com/en/get-started/using-git) in GitHub Docs

### Step 2: Start coding

- See the detail of Coding in the [Coding Standards](https://github.com/mata-elang-stable/developersguide/wiki/coding-standards).

### Step 3: Testing

- See the detail of Test in the [Teste Requirements](https://github.com/mata-elang-stable/developersguide/wiki/test-requirements).

### Step 4: Commit

```
git add <FILE> | <DIRECTORY>
git commit -m '<COMMIT_MESSAGE>'
```

- Make sure to add a comment when you commit
- Please describe the changes in detail in the comments

### Step 5: Merge the changes and push to the original repository

- Merge the source codes changed by the other developers and push to the original repository.

```
git fetch
git push
```

### Step 6: Pull request

```
git push --set-upstream origin <BRANCH_NAME>
```

### Step 7: Review

### Step 8: Merge

After passing the review process, the source code will be merged into master branch and released to the public.

[>> Back to HOME](https://github.com/mata-elang-stable/developersguide/wiki)
