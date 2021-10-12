Note: if you click the deploy button, you have responsibility for making sure that any problems that arise are fixed!!

1. If possible, work with a pair!
1. Announce in slack #casa that you're deploying / reply to the "deploy now" slack reminder
1. **DATABASE BACKUP:** Take a [prod](https://data.heroku.com/datastores/ac706322-f54a-49f4-a077-ac528cd504b0#durability) heroku database backup  
    - [If you ever need to restore from backup, click here](https://devcenter.heroku.com/articles/heroku-postgres-backups#restoring-backups)
1. Look at heroku and make sure the latest qa is in staging https://dashboard.heroku.com/pipelines/ab5437b7-b7da-4204-bcfc-33bac4466347
1. Check [staging](https://casa-r4g-staging.herokuapp.com/) 
    - as Volunteer, log in, create case contact, follow up on case contact
    - as Supervisor, check that a volunteer has cases and those cases have case contacts
    - as Admin, Check that a supervisor has volunteers and repeat the steps for supervisor, If there are changes to imports, test the imports
    - > let's remember to double check that court dates are all still present after deploy this week @FireLemons
    - I guess we want to check the count before and after the migration
1. Check #casa-bots for errors from staging! Even if there is no error on the UI.
1. Check in on [metrics](https://github.com/rubyforgood/casa/wiki/Metrics-%5Bprod%5D), [email metrics](https://app-smtp.sendinblue.com/statistics) and [bugsnag](https://app.bugsnag.com/ruby-for-good/casa/errors), [scout metrics](https://scoutapm.com/apps/347782?time=d:7-day)
1. Click [the "promote" button](https://dashboard.heroku.com/pipelines/ab5437b7-b7da-4204-bcfc-33bac4466347)
1. Manually verify in prod - see the logs at [papertrail](https://my.papertrailapp.com/systems/casa-production/events) (login to heroku to auto-login)
1. Email the stakeholders from the **casa@rubyforgood** email saying the deploy is done + a list of stuff that changed + screenshots
1. Move all github issues on [the board](https://github.com/rubyforgood/casa/projects/1) from QA to Done
1. Update the meeting planning doc https://docs.google.com/document/d/1eUv8XoiOljDLK951MgKXNs1Zr5hs_1K41qZHgw5RY8o/edit#heading=h.9np08bylf0hn
1. Post to slack that you are DONE!

