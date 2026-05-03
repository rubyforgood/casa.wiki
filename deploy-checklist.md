<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> _Last reviewed: 2026-01-20_

Note: if you click the deploy button, you have responsibility for making sure that any problems that arise are fixed!!

1. If possible, work with a pair!
1. Reply to the "deploy now" slack reminder to record deploy details
1. **DATABASE BACKUP:** Take a [prod](https://dashboard.heroku.com/apps/casa-production/datastores/ac706322-f54a-49f4-a077-ac528cd504b0/durability) heroku database backup  (Durability Tab)
    - [If you ever need to restore from backup, click here](https://devcenter.heroku.com/articles/heroku-postgres-backups#restoring-backups)
1. ~~Look at heroku and make sure the latest qa is in staging https://dashboard.heroku.com/pipelines/ba68b367-e58a-400a-af77-5d993367c2b9~~
1. Create a new release [here](https://github.com/rubyforgood/casa/releases)
    - click choose a tag, create a new tag by entering the current date as the tag name
    - set the target as main and the most recent tag as the previous tag 
    - Generate release notes
    - Sort the release notes into logical categories similar to previous releases
    - Publish the release
1. Check [qa](https://casa-qa.herokuapp.com/) 
    - check each new feature and make sure they work and don't cause errors
    - find possible new features [here](https://github.com/rubyforgood/casa/pulse)
1. Check [bugsnag directly](https://app.bugsnag.com/ruby-for-good/casa/errors) if you have access, or [#bot-bugsnag](https://discord.com/channels/1145803216638984284/1145803694835773501) in the discord for uncaught errors! Even if there is no error on the UI. Wait 30 min after QA. It long polls every half hour.
1. Check in on [metrics](https://github.com/rubyforgood/casa/wiki/Metrics-%5Bprod%5D), [email metrics](https://app-smtp.sendinblue.com/statistics) and [bugsnag](https://app.bugsnag.com/ruby-for-good/casa/errors), [scout metrics](https://scoutapm.com/apps/347782?time=d:7-day) [feature flags](https://casavolunteertracking.org/flipper/features)
1. Log into [prod](https://casavolunteertracking.org/all_casa_admins/sign_in) as an all casa admin and update the patch notes  
1. Log out  
1. Click [the "promote" button](https://dashboard.heroku.com/pipelines/ba68b367-e58a-400a-af77-5d993367c2b9)
1. Log into [prod](https://casavolunteertracking.org/) as a casa admin and double check the patch notes in the inbox  
1. ~~Manually verify in prod - see the logs at [papertrail](https://my.papertrailapp.com/systems/casa-production/events) (login to heroku to auto-login)~~
1. Email the stakeholders from the **casa@rubyforgood** email saying the deploy is done + a list of stuff that changed + screenshots
