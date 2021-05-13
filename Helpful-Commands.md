## Terminal Commands
`rails c` open the rails console  
`rails s` start the app locally  
`rake db:reset` reset the local test database  

## Console Commands
`SupervisorMailer.weekly_digest(Supervisor.first).deliver_now` send a supervisor weekly digest email(opens in new tab)  
`ActiveStorage::Attachment.all.each { |attachment| attachment.purge }` delete all active storage attachments