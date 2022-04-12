## Terminal Commands
`rails c` open the rails console  
`rails s` start the app locally  
`rails routes`  list all website routes  
`rake after_party:run` run [afterparty](https://github.com/theSteveMitchell/after_party) tasks  
`rake db:reset` reset your test data  
`yarn test`  lint javascript and run [jest](https://jestjs.io/)  
`heroku run rails c --app casa-production` Open the rails console in the production environment(requires heroku access)  
`heroku run "DISABLE_DATABASE_ENVIRONMENT_CHECK=1 rails db:seed:replant --trace" --app casa-qa` Truncate the QA database and reseed(requires heroku access)  
`heroku run "DISABLE_DATABASE_ENVIRONMENT_CHECK=1 rails db:seed:replant --trace" --app casa-r4g-staging` Truncate the Staging database and reseed(requires heroku access)  
`bundle exec rpsec <PATH>` run all tests in a file or all tests in a directory
##### run cypress tests
    bundle exec rails server -b 0.0.0.0 -p 4040
    npm run test:cypress --exit-code 0

## Rails Console Commands
#### send a supervisor weekly digest email(opens in new tab)  
  `SupervisorMailer.weekly_digest(Supervisor.first).deliver_now`   
`ActiveStorage::Attachment.all.each { |attachment| attachment.purge }` delete all active storage attachments  
`casa_org.court_report_template.attach(io: File.new(PATH TO DOCUMENT), filename: "document.docx")` set the court report template for `casa_org`  

`FeatureFlag.upsert({name: "show_additional_expenses", enabled: "true"}, unique_by: :name)` enable additional expenses  
`FeatureFlag.upsert({name: "show_additional_expenses", enabled: "false"}, unique_by: :name)` disable additional expenses  

## URLs
http://localhost:3000/rails/mailers An index of examples of every type of email