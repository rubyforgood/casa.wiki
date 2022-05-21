## Terminal Commands  
##### Open the Rails Console
&ensp;&ensp;`rails c`  
##### Start the App Locally  
&ensp;&ensp;`rails s`  
##### List All Website Routes
&ensp;&ensp;`rails routes`  
##### Run [Afterparty](https://github.com/theSteveMitchell/after_party) Tasks
&ensp;&ensp;`rake after_party:run`
##### Reset Your Test Database  
&ensp;&ensp;`rake db:reset`  
##### Open the Rails Console in the Production Environment(requires heroku access)  
&ensp;&ensp;`heroku run rails c --app casa-production`  
##### Truncate database and reseed(requires heroku access)
&ensp;&ensp;`heroku run "DISABLE_DATABASE_ENVIRONMENT_CHECK=1 rails db:seed:replant --trace" --app casa-qa` in QA  
&ensp;&ensp;`heroku run "DISABLE_DATABASE_ENVIRONMENT_CHECK=1 rails db:seed:replant --trace" --app casa-r4g-staging` in Staging  
##### Run All Tests in a File or All Tests in a Directory  
&ensp;&ensp;`bundle exec rpsec <PATH>`  
##### run cypress tests
    bundle exec rails server -b 0.0.0.0 -p 4040
    npm run test:cypress --exit-code 0
### Javascript  
##### Run [jest](https://jestjs.io/) tests  
&ensp;&ensp;`yarn test`  
##### Lint  
&ensp;&ensp;`yarn lint` show linting errors  
&ensp;&ensp;`yarn lint:fix` try to automatically fix as many linting errors as possible  
## Rails Console Commands
##### Send a supervisor weekly digest email(opens in new tab)  
&ensp;&ensp;`SupervisorMailer.weekly_digest(Supervisor.first).deliver_now`  
##### Delete all active storage attachments  
&ensp;&ensp;`ActiveStorage::Attachment.all.each { |attachment| attachment.purge }`  
##### Set the court report template for a `casa_org`
&ensp;&ensp;`casa_org.court_report_template.attach(io: File.new(PATH TO DOCUMENT), filename: "document.docx")`  
  
#### Features
##### Additional Expenses
&ensp;&ensp;`FeatureFlagService.enable!("show_additional_expenses")` enable  
&ensp;&ensp;`FeatureFlagService.disable!("show_additional_expenses")` disable  

## URLs
http://localhost:3000/rails/mailers An index of examples of every type of email