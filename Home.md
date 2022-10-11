# About Collaborative Git

**Flow from branch to main**

1. Create & Move to branch
```console
 git checkout -b <name_of_branch>
```
2. Work in branch & update branch in GitHub
```console
git add .
git commit -m " whatever "
git push origin <name_of_branch>
```
3. Merge with main branch
```console
git checkout main
git merge <name_of_branch>
git push
```

**Flow from forked repo to original repo**
1. Update main branch of forked repo.
2. pull request.

**Flow from main branch to custom branch <name_of_branch>: UPDATE**

```console
git checkout <name_of_branch>      
git fetch origin        
git merge origin/master
```






