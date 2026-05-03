> _Last reviewed: 2022-09-20_

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [How to test new github actions](#how-to-test-new-github-actions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## How to test new github actions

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

1. Create a `.yml` file like this in `.github/workflows/` for each script to test

```
on:
  workflow_dispatch: # Enable manually running the action

jobs:
  add_help_wanted_labels:
    runs-on: ubuntu-latest
    name: Add help wanted labels # (Optional) The name of the workflow as it will appear in the Actions tab of the GitHub repository
    steps:
      - uses: actions/checkout@main # actions/checkout@{NAME OF THE BRANCH WITH CODE TO BE TESTED}
        with:
          submodules: 'true' # Enable actions/checkout to access submodules with depth 1
      - uses: ./add-label-to-cards/ # Path to custom script
        id: add-help-wanted-labels
        name: Add help wanted labels
        with: # Place arguments to be passed to the script here
          token: ${{secrets.GITHUB_TOKEN}}
          label_to_add: 'Help Wanted' # Argument
          column_id: '16739169' # Another argument
```