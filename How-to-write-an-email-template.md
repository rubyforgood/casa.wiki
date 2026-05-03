<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> _Last reviewed: 2023-06-20_

https://www.campaignmonitor.com/css/ keeps track of CSS feature support for email. You can see on the site basic features such as `<style>` tags don't have the same cross platform support as regular CSS.  
  
So, for the best cross platform CSS support, email templates use [inline css](https://www.w3schools.com/css/css_howto.asp) and tables to control position. It is difficult to do this by hand. So the best way to make an email template is to use a user friendly email maker like mailchimp's or gMail's.

Mailchimp's email creator:
![image](https://github.com/rubyforgood/casa/assets/8918762/39dc1091-beb6-483e-b355-e583f8f0e15c)

Then email the result to yourself and inspect element on the email. Copy the HTML from the element inspector and paste it into a layout file.

An inspected email:  
![image](https://github.com/rubyforgood/casa/assets/8918762/51db2aa5-82db-4cd2-a383-159efcb1c946)
