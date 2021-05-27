Heroku gets mad if we have too much in our database. You will get an email (if you have heroku access)

The most likely cuplprit is the `versions` table, which isn't (yet) wiped when we re-seed (but it should be, whups)

`heroku run rails c --app casa-qa`

`PaperTrail::Version.delete_all`

`heroku run rails c --app casa-r4g-staging`

Do NOT do this in prod. 

If we need to upgrade the database to allow more rows, do something like this: 

https://rubyforgood.slack.com/archives/CVB0QJGVD/p1621475752008000?thread_ts=1621472441.007000&cid=CVB0QJGVD
```
heroku addons:create heroku-postgresql:hobby-basic --app casa-production
heroku maintenance:on --app casa-production
heroku pg:copy DATABASE_URL HEROKU_POSTGRESQL_ROSE_URL --app casa-production
heroku pg:promote HEROKU_POSTGRESQL_ROSE --app casa-production
heroku maintenance:off --app casa-production
```