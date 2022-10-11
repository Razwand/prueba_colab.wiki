# About Collaborative Git

![image](https://user-images.githubusercontent.com/10197083/195139244-606f8d80-880a-45df-a4be-3b2e9de9f59e.png)


**Flow from branch to main [update main with branch]**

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
**Flow from main branch to custom branch [update branch with main]**
```console
git checkout <name_of_branch>
git fetch origin       
git merge origin/main
```
**Flow from forked repo to original repo [update original repo with forked repo]**
1. Update main branch of forked repo.
2. pull request.

**Flow from original repo to forked repo [update forked repo with original repo]**
1. Synchronize






