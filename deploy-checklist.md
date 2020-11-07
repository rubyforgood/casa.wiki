For deploying to staging or prod

1. If possible, work with a pair!
1. Manual safety check: check that the code in the previous env looks ok (check [qa](https://casa-qa.herokuapp.com/) if deploying staging; check [staging](https://casa-r4g-staging.herokuapp.com/) if deploying prod)
1. **DATABASE BACKUP:** log into [heroku ui](https://dashboard.heroku.com/teams/rubyforgood/apps) and take a heroku database backup of staging or [prod](https://data.heroku.com/datastores/8e25aaa1-414a-4908-8de7-57f9a542de8c#durability) (staging for the practice and the habit; prod for the paranoia)
1. announce in slack #casa that you're deploying
1. click the "promote" button
1. log in as volunteer. On staging, create a case contact. On prod, do not create or change data.
1. log in as supervisor. click around
1. log in as admin. click around. download a report
1. log in as state-admin (coming soon)
1. log in as all-casa-admin. click around
1. file bugs as needed (hopefully it will not be needed!)
1. put in slack that everything seems good and you're done
1. for a prod deploy: email the stakeholders saying the deploy is done + a list of stuff that changed + screenshots