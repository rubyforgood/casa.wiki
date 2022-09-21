<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Keeping a Branch up to Date](#keeping-a-branch-up-to-date)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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