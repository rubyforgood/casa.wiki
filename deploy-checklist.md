Note: if you click the deploy button, you have responsibility for making sure that any problems that arise are fixed!!

1. If possible, work with a pair!
1. Reply to the "deploy now" slack reminder to record deploy details
1. **DATABASE BACKUP:** Take a [prod](https://data.heroku.com/datastores/ac706322-f54a-49f4-a077-ac528cd504b0#durability) heroku database backup  
    - [If you ever need to restore from backup, click here](https://devcenter.heroku.com/articles/heroku-postgres-backups#restoring-backups)
1. ~~Look at heroku and make sure the latest qa is in staging https://dashboard.heroku.com/pipelines/ab5437b7-b7da-4204-bcfc-33bac4466347~~
1. Check [qa](https://casa-qa.herokuapp.com/) 
    - check each new feature and make sure they work and don't cause errors
    - find possible new features [here](https://github.com/rubyforgood/casa/pulse)
1. Check #casa-bots for errors from staging! Even if there is no error on the UI. Use `in:#casa-bots from:@Bugsnag` in the search box  
1. Check in on [metrics](https://github.com/rubyforgood/casa/wiki/Metrics-%5Bprod%5D), [email metrics](https://app-smtp.sendinblue.com/statistics) and [bugsnag](https://app.bugsnag.com/ruby-for-good/casa/errors), [scout metrics](https://scoutapm.com/apps/347782?time=d:7-day)
1. Log into [prod](https://casavolunteertracking.org/all_casa_admins/sign_in) as an all casa admin and update the patch notes  
1. Log out  
1. ~~Click [the "promote" button](https://dashboard.heroku.com/pipelines/ab5437b7-b7da-4204-bcfc-33bac4466347)~~
1. Deploy prod from the main branch  
![image](https://user-images.githubusercontent.com/8918762/208218442-7b5b146f-b63a-49b4-83b6-0ba3bab4fb72.png)
1. Log into [prod](https://casavolunteertracking.org/) as a casa admin and double check at the patch notes in the inbox  
1. ~~Manually verify in prod - see the logs at [papertrail](https://my.papertrailapp.com/systems/casa-production/events) (login to heroku to auto-login)~~
1. Email the stakeholders from the **casa@rubyforgood** email saying the deploy is done + a list of stuff that changed + screenshots
1. Update the meeting planning doc https://docs.google.com/document/d/1eUv8XoiOljDLK951MgKXNs1Zr5hs_1K41qZHgw5RY8o/edit#heading=h.9np08bylf0hn
1. Post to slack that you are DONE!

