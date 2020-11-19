For deploying to staging or prod

Note: if you click the deploy button, you have responsibility for making sure that any problems that arise are fixed!!

1. If possible, work with a pair!
1. Manual safety check: check that the code in the previous env looks ok (check [qa](https://casa-qa.herokuapp.com/) if deploying staging; check [staging](https://casa-r4g-staging.herokuapp.com/) if deploying prod) -if you ever need to restore from backup, see https://devcenter.heroku.com/articles/heroku-postgres-backups#restoring-backups
1. **DATABASE BACKUP:** log into [heroku ui](https://dashboard.heroku.com/teams/rubyforgood/apps) and take a heroku database backup of staging or [prod](https://data.heroku.com/datastores/8e25aaa1-414a-4908-8de7-57f9a542de8c#durability) (staging for the practice and the habit; prod for the paranoia)
1. announce in slack #casa that you're deploying
1. click the "promote" button
1. if the deploy was to staging, log in and click around- especially volunteer court reports, admin reports, and admin imports
1. if the deploy was to prod... manually verify to the extent you feel is reasonable 😅
1. Post to slack: done deploying to <env>
1. for a prod deploy: email the stakeholders saying the deploy is done + a list of stuff that changed + screenshots
1. Move all github issues on the board from QA to Done

Case contacts count https://data.heroku.com/dataclips/idfolumrbaubogbmewdoeyahhdtj