1. Create a new repo on github
1. Create a repo locally
   - `mkdir github-actions-test-repo`
   - `cd github-actions-test-repo`
   - `git init`
1. Add your bot script as a submodule and commit
   - `git submodule add git@github.com:username/bot-repo-name.git`
   - `git add bot-repo-name`
   - `git add .gitmodules`
   - `git commit -m "initial commit"`

# WIP

```
on:
  workflow_dispatch: # Enable manually running the action

jobs:
  add_help_wanted_labels:
    runs-on: ubuntu-latest
    name: Add help wanted labels
    steps:
      - uses: actions/checkout@main
        with:
          submodules: 'true'
      - uses: ./add-label-to-cards/
        id: add-help-wanted-labels
        name: Add help wanted labels
        with:
          token: ${{secrets.GITHUB_TOKEN}}
          label_to_add: 'Help Wanted'
          column_id: '16739169'
```