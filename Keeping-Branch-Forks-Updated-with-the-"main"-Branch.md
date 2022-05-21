[Keeping a Fork up to Date](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork).  

### Keeping a Branch up to Date  
You have two options:
 1. The first is a merge, but this creates an extra commit for the merge.
Checkout each branch:  
`git checkout YOUR_BRANCH_NAME`  
Then merge:  
`git merge origin/main`  
Then push:  
`git push origin YOUR_BRANCH_NAME`  

1. Alternatively, you can do a rebase:  
```
git fetch
git rebase origin/main
```