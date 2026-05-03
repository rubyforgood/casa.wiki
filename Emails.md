> _Last reviewed: 2023-10-27_

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

  - [HOW we send emails](#how-we-send-emails)
  - [Emails we send:](#emails-we-send)
- [How to send impromptu emails](#how-to-send-impromptu-emails)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## HOW we send emails

https://app-smtp.brevo.com/log

## Emails we send: 

https://casa-qa.herokuapp.com/rails/mailers


# How to send impromptu emails

just in case we have to do this again

```ruby
ActiveSupport::Notifications.unsubscribe "process.action_mailer"

user = User.find_by(email: "emailllll")

mailer = ActionMailer::Base.new
mailer.attachments["case-contacts-report-#{Time.zone.now.to_i}.csv"] = {mime_type: 'text/csv', content: case_contact_report.to_csv }
mailer.mail(
  from: "no-reply@#{ENV["DOMAIN"]}",
  to: user.email,
  subject: "Custom report for ",
  body: "Custom report for ",
  ).deliver
``` 