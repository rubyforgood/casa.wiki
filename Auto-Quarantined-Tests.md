<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [How it works](#how-it-works)
- [Settings](#settings)
- [Setup](#setup)
  - [Google Cloud](#google-cloud)
    - [Enable APIs for a New Project](#enable-apis-for-a-new-project)
    - [Add a Service Account](#add-a-service-account)
  - [Google Drive](#google-drive)
    - [Docker Workflow](#docker-workflow)
    - [RSpec Workflow](#rspec-workflow)
  - [Repository](#repository)
    - [Encrypt the Service Account File](#encrypt-the-service-account-file)
  - [Github](#github)
    - [Store the passphrase](#store-the-passphrase)
- [Test](#test)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> _Last reviewed: 2024-04-23_

Related: [Flaky tests](Flaky-tests) — running log of currently-quarantined tests.

# How it works

We're making use of the [Quarantine](https://github.com/flexport/quarantine) gem. When a test fails, Quarantine will initiate [Rspec::Retry](https://github.com/NoRedInk/rspec-retry) to give it another 3 chances to pass. 

Here are the possible outcomes of tests:
|Test Result|Outcome|Fails Suite?|
|:---:|:---:|:---:|
|passes the first time|consecutive passes count is increased; if it is quarantined and the consecutive passes number reaches the specified limit (see **Settings** below), then it is removed from the quarantine|NO|
|fails the first time but passes in one of the retries|quarantined as a flaky test|NO|
|fails the first time and all retries|considered a failing test and not quarantined|**YES**|

An example:
![Screenshot 2024-04-20 at 9 55 41 AM](https://github.com/rubyforgood/casa/assets/50247514/56088691-f731-46a8-b6ae-9021da482e23)

# Settings
_All settings are changed in `rails_helper.rb`._

To set the number of retries, replace the value of **X** below:
```
config.around(:each) do |example|
  example.run_with_retry(retry: X)
end
```

To set the number of consecutive passes to remove a test from quarantine, replace the value of **X** below:
```
config.quarantine_release_at_consecutive_passes = X
```

To change when to record tests, change the logic here:
```
config.quarantine_record_tests = ENV["CI"]
```

# Setup

## Google Cloud

In the Google Cloud Project console, do the following.

### Enable APIs for a New Project
Create a new project. For that project, enable the following APIs:
1. Google Drive API
1. Google Sheets API

![Screenshot 2024-04-20 at 8 09 59 AM](https://github.com/rubyforgood/casa/assets/50247514/2ab36729-c5ce-49d6-a3a8-23cbb66e754f)

### Add a Service Account
Go to **APIs & Services --> Credentials**, and click **+Create Credentials**. Choose **Service Account**. Add an appropriate name and skip the optional settings.

![Screenshot 2024-04-20 at 7 44 20 AM](https://github.com/rubyforgood/casa/assets/50247514/c40592b2-77c2-4b0c-9baa-96df940c6ebc)

Once created, click the new account's **Keys** tab. Click **Add Key --> Create new key** and choose the **JSON** key type. The key will automatically be downloaded to your computer with the name **service-account.json**. 

## Google Drive

### Docker Workflow

Create a new Google sheet that will serve as the "database" for quarantined tests. Give the sheet an appropriate name (ie. **CASA Docker Quarantine**). 

Share edit permissions on the spreadsheet with the service account by pasting the email address into the share modal.
![Screenshot 2024-04-20 at 8 08 20 AM](https://github.com/rubyforgood/casa/assets/50247514/f4c89ec0-a709-4f8d-a741-7e265d968325)

Set the name of the worksheet (tab) to **test_statuses**.

![Screenshot 2024-04-20 at 9 55 48 AM](https://github.com/rubyforgood/casa/assets/50247514/c440a3bb-95fa-46e2-a1ce-0e6f7a01c358)

Copy the following titles into the first row of the worksheet (see above).

|A|B|C|D|E|F|G|
|---|---|---|---|---|---|---|
|id|full_description|updated_at|last_status|location|extra_attributes|consecutive_passes|

Copy the id of the Google sheet (the id of a Google sheet is the alpha-numeric hash between `spreadsheets/d/` and `/edit` in the url). 

Paste this in the repo's file `.github/workflows/docker.yml` as the id on the line containing: `QUARANTINE_SHEET_ID`. Set the `CI` line to true.

### RSpec Workflow

Do the steps above.
* Set the name of the spreadsheet to something like **CASA RSpec Quarantine**. 
* Paste the sheet ID in the file `.github/workflows/rspec.yml` as the id on the line containing: `QUARANTINE_SHEET_ID`.
* Set the `CI` line to true.

## Repository

### Encrypt the Service Account File

Encrypt the service-account.json file with a passphrase. Save the passphrase. You'll need to input it in Github later.
```
gpg --symmetric --cipher-algo AES256 service-account.json
```

Move the encrypted file into the `spec/quarantine/` directory.

## Github

### Store the passphrase

Click the **Settings** tab for the project. In the sidebar, click **Security --> Secrets and variables --> Actions**. Click the **Secrets** tab. Click the **New repository secret** button. Set the **Name** as _QUARANTINE_SERVICE_ACCOUNT_PASSPHRASE_ and paste the passphrase you used to encrypt the `service-account.json` file. Click **Add secret**.

# Test

You can test this locally. First put the unencrypted `service-account.json` into the `spec/quarantine` directory (it's ignored by git). Then run the following from the root of the repository.
```
CI=true bundle exec rspec spec/quarantine/quarantine_spec.rb
```

After the test is done, you should see a record for the quarantined spec in the spreadsheet.