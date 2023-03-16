<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://tagithub.com/thlorenz/doctoc)*

- [Rspec org generation array mismatch x4](#rspec-org-generation-array-mismatch-x4)
- [Rspec Failure Outside of Tests x4](#rspec-failure-outside-of-tests-x4)
- [[Rspec] LearningHours Timeout x5](#rspec-learninghours-timeout-x5)
- [RSpec Failure x7](#rspec-failure-x7)
- [RSpec Reimbursement Datatable Sorted Order](#rspec-reimbursement-datatable-sorted-order)
- [Docker Case Contact Report too many records changed](#docker-case-contact-report-too-many-records-changed)
- [Rspec user.case_contacts_for does not raise an error x2](#rspec-usercase_contacts_for-does-not-raise-an-error-x2)
- [[Rspec] Expected to find text "X" in "Y" x2](#rspec-expected-to-find-text-x-in-y-x2)
- [[Rspec] New Case Contact changes too many records](#rspec-new-case-contact-changes-too-many-records)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Rspec org generation array mismatch x7

Possibly fixed by https://github.com/rubyforgood/casa/pull/4158

```
   1) CasaOrg generate_contact_types_and_hearing_types generates default contact type groups matches default contact type groups
     Failure/Error: expect(groups_hash).to match_array(ContactTypeGroup::DEFAULT_CONTACT_TYPE_GROUPS.stringify_keys)

       expected collection contained:  [["CASA", ["Youth", "Supervisor"]], ["Education", ["School", "Guidance Counselor", "Teacher", "IEP Te... Parent", "Caregiver Family", "Therapeutic Agency Worker"]], ["Social Services", ["Social Worker"]]]
       actual collection contained:    [["CASA", ["Youth", "Supervisor"]], ["Education", ["School", "Guidance Counselor", "Teacher", "IEP Te...ver Family", "Foster Parent", "Therapeutic Agency Worker"]], ["Social Services", ["Social Worker"]]]
       the missing elements were:      [["Placement", ["Foster Parent", "Caregiver Family", "Therapeutic Agency Worker"]]]
       the extra elements were:        [["Placement", ["Caregiver Family", "Foster Parent", "Therapeutic Agency Worker"]]]
     # ./spec/models/casa_org_spec.rb:72:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'

   1) CasaOrg generate_contact_types_and_hearing_types generates default contact type groups matches default contact type groups
     Failure/Error: expect(groups_hash).to match_array(ContactTypeGroup::DEFAULT_CONTACT_TYPE_GROUPS.stringify_keys)

       expected collection contained:  [["CASA", ["Youth", "Supervisor"]], ["Education", ["School", "Guidance Counselor", "Teacher", "IEP Te... Parent", "Caregiver Family", "Therapeutic Agency Worker"]], ["Social Services", ["Social Worker"]]]
       actual collection contained:    [["CASA", ["Youth", "Supervisor"]], ["Education", ["School", "Guidance Counselor", "Teacher", "IEP Te... Parent", "Caregiver Family", "Therapeutic Agency Worker"]], ["Social Services", ["Social Worker"]]]
       the missing elements were:      [["Health", ["Medical Professional", "Mental Health Therapist", "Other Therapist", "Psychiatric Practitioner"]]]
       the extra elements were:        [["Health", ["Other Therapist", "Medical Professional", "Mental Health Therapist", "Psychiatric Practitioner"]]]
     # ./spec/models/casa_org_spec.rb:72:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### Rspec Failure Outside of Tests x7
```
 /usr/local/bundle/gems/webmock-3.17.1/lib/webmock/http_lib_adapters/net_http.rb:109:in `request': Real HTTP connections are disabled. Unregistered request: DELETE http://selenium_chrome:4444/wd/hub/session/200170bed676d3963f7d3e122834a52c with headers {'Accept'=>'application/json', 'Accept-Encoding'=>'gzip;q=1.0,deflate;q=0.6,identity;q=0.3', 'Content-Type'=>'application/json; charset=UTF-8', 'User-Agent'=>'selenium/4.4.0 (ruby linux)'} (WebMock::NetConnectNotAllowedError)

You can stub this request with the following snippet:

stub_request(:delete, "http://selenium_chrome:4444/wd/hub/session/200170bed676d3963f7d3e122834a52c").
  with(
    headers: {
	  'Accept'=>'application/json',
	  'Accept-Encoding'=>'gzip;q=1.0,deflate;q=0.6,identity;q=0.3',
	  'Content-Type'=>'application/json; charset=UTF-8',
	  'User-Agent'=>'selenium/4.4.0 (ruby linux)'
    }).
  to_return(status: 200, body: "", headers: {})

============================================================
	from /usr/local/bundle/gems/selenium-webdriver-4.4.0/lib/selenium/webdriver/remote/http/default.rb:118:in `response_for'
	from /usr/local/bundle/gems/selenium-webdriver-4.4.0/lib/selenium/webdriver/remote/http/default.rb:77:in `request'
	from /usr/local/bundle/gems/selenium-webdriver-4.4.0/lib/selenium/webdriver/remote/http/common.rb:59:in `call'
	from /usr/local/bundle/gems/selenium-webdriver-4.4.0/lib/selenium/webdriver/remote/bridge.rb:625:in `execute'
	from /usr/local/bundle/gems/selenium-webdriver-4.4.0/lib/selenium/webdriver/remote/bridge.rb:186:in `quit'
	from /usr/local/bundle/gems/selenium-webdriver-4.4.0/lib/selenium/webdriver/common/driver.rb:181:in `quit'
	from /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/selenium/driver.rb:293:in `quit'
	from /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/selenium/driver.rb:516:in `block in setup_exit_handler'
```
### [Rspec] LearningHours Timeout x18  
Linked Issue: https://github.com/rubyforgood/casa/issues/4245
```
  1) LearningHoursReport#to_csv when there are learning hours includes all learning hours
     Failure/Error: sleep 0.025 while not_include_fields?(model, result, fields)

     Timeout::Error:
       execution expired
     # ./spec/support/csv_exporter_helper.rb:6:in `sleep'
     # ./spec/support/csv_exporter_helper.rb:6:in `block in wait_for_csv_parse'
     # /usr/local/bundle/gems/timeout-0.3.0/lib/timeout.rb:179:in `block in timeout'
     # /usr/local/bundle/gems/timeout-0.3.0/lib/timeout.rb:36:in `block in catch'
     # /usr/local/bundle/gems/timeout-0.3.0/lib/timeout.rb:36:in `catch'
     # /usr/local/bundle/gems/timeout-0.3.0/lib/timeout.rb:36:in `catch'
     # /usr/local/bundle/gems/timeout-0.3.0/lib/timeout.rb:188:in `timeout'
     # ./spec/support/csv_exporter_helper.rb:5:in `wait_for_csv_parse'
     # ./spec/models/learning_hours_report_spec.rb:23:in `block (5 levels) in <top (required)>'
     # ./spec/models/learning_hours_report_spec.rb:22:in `each'
     # ./spec/models/learning_hours_report_spec.rb:22:in `each_with_index'
     # ./spec/models/learning_hours_report_spec.rb:22:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```
### RSpec Failure x11
```
   1) /casa_cases as a volunteer GET /index shows only duties from the user
     Failure/Error: expect(response.body).not_to include(other.decorate.truncate_notes)
       expected "<!DOCTYPE html>\n<html>\n<head>\n  <title>CASA Volunteer Tracking</title>\n\n  \n  \n\n  <meta name=...block (4 levels) in <top (required)>'\\n\\n\");\n  }\n}\n\n/*]]>*/</script>\n\n\n</body>\n</html>\n" not to include "<p>Bring in that floating fat man, the Baron!</p>"
     # ./spec/requests/casa_cases_spec.rb:555:in `block (4 levels) in <top (required)>'

   2) /casa_cases as a volunteer GET /index shows only duties from the user
     Failure/Error: expect(response.body).not_to include(other.decorate.truncate_notes)
       expected "<!DOCTYPE html>\n<html>\n<head>\n  <title>CASA Volunteer Tracking</title>\n\n  \n  \n\n  <meta name=...block (4 levels) in <top (required)>'\\n\\n\");\n  }\n}\n\n/*]]>*/</script>\n\n\n</body>\n</html>\n" not to include "<p>The highest function of ecology is understanding consequences.</p>"
     # ./spec/requests/casa_cases_spec.rb:555:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### Docker Case Contact Report too many records changed
```
   1) CaseContactReport filter behavior contact type group filter functionality 3 contacts each with 1 contact type groups: Legal, Placement and 1 random when select 1 contact type group returns 1 case contact whose contact_types belong to that group
     Failure/Error: expect(report.case_contacts.length).to eq(1)

       expected: 1
            got: 2

       (compared using ==)
     # ./spec/models/case_contact_report_spec.rb:271:in `block (6 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'

  2) CaseContactReport filter behavior contact type group filter functionality 3 contacts each with 1 contact type groups: Legal, Placement and 1 random when select prompt option (value is empty) and 1 contact type group returns 1 case contact whose contact_types belong to that group
     Failure/Error: expect(report.case_contacts.length).to eq(1)

       expected: 1
            got: 2

       (compared using ==)
     # ./spec/models/case_contact_report_spec.rb:281:in `block (6 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### Rspec user.case_contacts_for does not raise an error x4

```
  1) User#case_contacts_for does not return case_contacts neither unassigned cases or inactive cases
     Failure/Error:
       expect {
         volunteer.case_contacts_for(inactive_case_assignment.casa_case.id)
       }.to raise_error(ActiveRecord::RecordNotFound)

       expected ActiveRecord::RecordNotFound but nothing was raised
     # ./spec/models/user_spec.rb:78:in `block (3 levels) in <top (required)>'
```

### [Rspec] Expected to find text "X" in "Y" x3
```
  1) all_casa_admin/dashboard/show when authenticated user organization table displays the correct number of users
     Failure/Error: expect(org2_row.find("td:nth(3)")).to have_content("2")
       expected to find text "2" in "6"
     # ./spec/system/all_casa_admins/dashboard/show_spec.rb:60:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'


  1) all_casa_admin/dashboard/show when authenticated user organization table displays the correct number of case contacts
     Failure/Error: expect(org2_row.find("td:nth(4)")).to have_content("6")
       expected to find text "6" in "0"
     # ./spec/system/all_casa_admins/dashboard/show_spec.rb:64:in `block (4 levels) in <top (required)>'

```
  
### [Rspec] New Case Contact changes too many records x2  
```
  1) case_contacts/new volunteer user is successful without a. Miles Driven or driving reimbursement
     Failure/Error:
       expect {
         click_on "Continue Submitting"
       }.to change(CaseContact, :count).by(1).and change(AdditionalExpense, :count).by(1)

          expected `CaseContact.count` to have changed by 1, but was changed by 2

       ...and:

          expected `AdditionalExpense.count` to have changed by 1, but was changed by 2
```

### [Rspec] Too Many Contact Type Groups x2
```
  1) CaseContactsController GET new when the case does not have specific contact types assigned assigns all the organizations contact type groups to @current_organization_groups
     Failure/Error: expect(assigns(:current_organization_groups)).to eq([contact_type_group_one, contact_type_group_two])

       expected: [#<ContactTypeGroup id: 9, casa_org_id: 2, name: "Group 9", created_at: "2022-10-27 19:55:40.24849200...2-10-27 19:55:40.255440000 +0000", updated_at: "2022-10-27 19:55:40.255440000 +0000", active: true>]
            got: [#<ContactTypeGroup id: 10, casa_org_id: 2, name: "Group 10", created_at: "2022-10-27 19:55:40.255440...2-10-27 19:55:40.248492000 +0000", updated_at: "2022-10-27 19:55:40.248492000 +0000", active: true>]

       (compared using ==)

       Diff:
       @@ -1,3 +1,3 @@
       -[#<ContactTypeGroup id: 9, casa_org_id: 2, name: "Group 9", created_at: "2022-10-27 19:55:40.248492000 +0000", updated_at: "2022-10-27 19:55:40.248492000 +0000", active: true>,
       - #<ContactTypeGroup id: 10, casa_org_id: 2, name: "Group 10", created_at: "2022-10-27 19:55:40.255440000 +0000", updated_at: "2022-10-27 19:55:40.255440000 +0000", active: true>]
       +[#<ContactTypeGroup id: 10, casa_org_id: 2, name: "Group 10", created_at: "2022-10-27 19:55:40.255440000 +0000", updated_at: "2022-10-27 19:55:40.255440000 +0000", active: true>,
       + #<ContactTypeGroup id: 9, casa_org_id: 2, name: "Group 9", created_at: "2022-10-27 19:55:40.248492000 +0000", updated_at: "2022-10-27 19:55:40.248492000 +0000", active: true>]
     # ./spec/controllers/case_contacts_controller_spec.rb:84:in `block (4 levels) in <top (required)>'
```

### [Docker] System Test Edit Casa Case as Supervisor Tall Error x43  
Issue: https://github.com/rubyforgood/casa/issues/4225
```

  1) Edit CASA Case logged in as supervisor edits case
     Failure/Error: click_on "Update CASA Case"

     Selenium::WebDriver::Error::ElementNotInteractableError:
       element not interactable: element has zero size
         (Session info: headless chrome=94.0.4606.61)

     [Screenshot Image]: /usr/src/app/tmp/capybara/failures_r_spec_example_groups_edit_casa_case_logged_in_as_supervisor_edits_case_372.png


     # #0 0x55e4660c48f3 <unknown>
     # #1 0x55e465ba9ba8 <unknown>
     # #2 0x55e465be0dce <unknown>
     # #3 0x55e465bd4818 <unknown>
     # #4 0x55e465bfce72 <unknown>
     # #5 0x55e465bd4593 <unknown>
     # #6 0x55e465bfcf7e <unknown>
     # #7 0x55e465c0fdac <unknown>
     # #8 0x55e465bfcd63 <unknown>
     # #9 0x55e465bd3144 <unknown>
     # #10 0x55e465bd4135 <unknown>
     # #11 0x55e4660f3c3e <unknown>
     # #12 0x55e4661096b7 <unknown>
     # #13 0x55e4660f4b95 <unknown>
     # #14 0x55e46610ab05 <unknown>
     # #15 0x55e4660e92ab <unknown>
     # #16 0x55e466125248 <unknown>
     # #17 0x55e4661253c8 <unknown>
     # #18 0x55e46614033d <unknown>
     # #19 0x7f16fb003609 start_thread
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/response.rb:56:in `assert_ok'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/response.rb:35:in `initialize'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/http/common.rb:83:in `new'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/http/common.rb:83:in `create_response'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/http/default.rb:103:in `request'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/http/common.rb:59:in `call'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/bridge.rb:625:in `execute'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/remote/bridge.rb:396:in `click_element'
     # /usr/local/bundle/gems/selenium-webdriver-4.5.0/lib/selenium/webdriver/common/element.rb:77:in `click'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/selenium/node.rb:110:in `click'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/selenium/extensions/file_input_click_emulation.rb:6:in `click'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/selenium/nodes/chrome_node.rb:40:in `click'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/node/element.rb:172:in `block in click'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/node/element.rb:608:in `block in perform_click_action'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/node/base.rb:83:in `synchronize'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/node/element.rb:608:in `perform_click_action'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/node/element.rb:171:in `click'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/node/actions.rb:26:in `click_link_or_button'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/session.rb:771:in `click_on'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/dsl.rb:52:in `call'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/dsl.rb:52:in `click_on'
     # ./spec/system/casa_cases/edit_spec.rb:196:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/session.rb:363:in `within'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/dsl.rb:52:in `call'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/dsl.rb:52:in `within_element'
     # /usr/local/bundle/gems/capybara-3.37.1/lib/capybara/rspec/matcher_proxies.rb:15:in `within'
     # ./spec/system/casa_cases/edit_spec.rb:195:in `block (3 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'

Finished in 4 minutes 11.2 seconds (files took 8.94 seconds to load)
2270 examples, 1 failure, 10 pending

Failed examples:

rspec ./spec/system/casa_cases/edit_spec.rb:179 # Edit CASA Case logged in as supervisor edits case
```

### [RSpec] Case Contact Casa Case Association Mismatch x4  
```
  1) CaseContactsController POST #create with valid params assigns @casa_cases
     Failure/Error: expect(assigns(:casa_cases)).to eq(volunteer.casa_cases)

       expected: #<ActiveRecord::Associations::CollectionProxy [#<CasaCase id: 293, case_number: "CINA-257", created_a...port_submitted_at: nil, court_report_status: "not_submitted", slug: "cina-256", date_in_care: nil>]>
            got: #<ActiveRecord::AssociationRelation [#<CasaCase id: 292, case_number: "CINA-256", created_at: "2021-0...port_submitted_at: nil, court_report_status: "not_submitted", slug: "cina-257", date_in_care: nil>]>

       (compared using ==)

       Diff:
       @@ -1,6 +1,6 @@
       -[#<CasaCase:0x00007fb19aef31b8
       -  id: 293,
       -  case_number: "CINA-257",
       +[#<CasaCase:0x00007fb19af18bc0
       +  id: 292,
       +  case_number: "CINA-256",
          created_at: Fri, 01 Jan 2021 00:00:00.000000000 UTC +00:00,
          updated_at: Fri, 01 Jan 2021 00:00:00.000000000 UTC +00:00,
          casa_org_id: 300,

       @@ -8,11 +8,11 @@
          active: true,
          court_report_submitted_at: nil,
          court_report_status: "not_submitted",
       -  slug: "cina-257",
       +  slug: "cina-256",
          date_in_care: nil>,
       - #<CasaCase:0x00007fb19aef30a0
       -  id: 292,
       -  case_number: "CINA-256",
       + #<CasaCase:0x00007fb19af18a30
       +  id: 293,
       +  case_number: "CINA-257",
          created_at: Fri, 01 Jan 2021 00:00:00.000000000 UTC +00:00,
          updated_at: Fri, 01 Jan 2021 00:00:00.000000000 UTC +00:00,
          casa_org_id: 300,
       @@ -20,6 +20,6 @@
          active: true,
          court_report_submitted_at: nil,
          court_report_status: "not_submitted",
       -  slug: "cina-256",
       +  slug: "cina-257",
          date_in_care: nil>]
     # ./spec/controllers/case_contacts_controller_spec.rb:139:in `block (4 levels) in <top (required)>'
```

### [Rspec] Add Language to User Cross Org Assignment
```
   1) UserPolicy add_language? when user is an admin does not allow an admin to add a language to a volunteer in a different organization
     Failure/Error: is_expected.not_to permit(casa_admin, volunteer_b)
       Expected UserPolicy not to grant add_language? on #<Volunteer:0x00007fb930f511a8> but add_language? was granted
     # ./spec/policies/user_policy_spec.rb:79:in `block (4 levels) in <top (required)>'
```

### [Docker] Edit CASA Case logged in as supervisor views deactivated case
```
  1) Edit CASA Case logged in as supervisor views deactivated case
     Failure/Error: expect(page).not_to have_text("Day")
       expected not to find text "Day" in "Please enable javascript\nThis app requires javascript to work\nMenu\nInbox Supervisors Volunteers Other Duties Cases\nLocation CASA Org 510 Role Supervisor\nEdit Profile Generate Court Reports Export Data Prof. Dayle McCullough email693@example.com Log out\nEditing CINA-395\nCase was deactivated on: 11-01-2022\n© CASA / Volunteer Tracking Built by Ruby For Good Report a site issue SMS Terms & Conditions"
     # ./spec/system/casa_cases/edit_spec.rb:224:in `block (3 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### [Rspec] Followup Exports Name Order
```

  1) FollowupExportCsvService#perform Exports case contact followup data
     Failure/Error: expect(results[1]).to eq %(#{case_contact.casa_case.case_number},Alice and Bob,Craig,"#{followup.note}")

       expected: "CINA-1491,Alice and Bob,Craig,\"hello, this is the thing, \""
            got: "CINA-1491,Bob and Alice,Craig,\"hello, this is the thing, \""

       (compared using ==)
     # ./spec/services/followup_export_csv_service_spec.rb:23:in `block (3 levels) in <top (required)>'
```

### [Docker] Judge Scope Order Mismatch x5
```
 1) Judge default scope orders alphabetically by name
     Failure/Error: expect(described_class.for_organization(casa_org)).to eq(judges.sort_by(&:name))

       expected: [#<Judge id: 28, casa_org_id: 919, created_at: "2022-12-03 19:44:44.173323000 +0000", updated_at: "20...50000 +0000", updated_at: "2022-12-03 19:44:44.177050000 +0000", active: true, name: "Son Flatley">]
            got: #<ActiveRecord::Relation [#<Judge id: 28, casa_org_id: 919, created_at: "2022-12-03 19:44:44.17332300...0000 +0000", updated_at: "2022-12-03 19:44:44.177050000 +0000", active: true, name: "Son Flatley">]>

       (compared using ==)

       Diff:
       @@ -1,6 +1,36 @@
       -[#<Judge id: 28, casa_org_id: 919, created_at: "2022-12-03 19:44:44.173323000 +0000", updated_at: "2022-12-03 19:44:44.173323000 +0000", active: true, name: "Jay Lockman">,
       - #<Judge id: 26, casa_org_id: 919, created_at: "2022-12-03 19:44:44.164927000 +0000", updated_at: "2022-12-03 19:44:44.164927000 +0000", active: true, name: "Lyle Pfeffer">,
       - #<Judge id: 30, casa_org_id: 919, created_at: "2022-12-03 19:44:44.181460000 +0000", updated_at: "2022-12-03 19:44:44.181460000 +0000", active: true, name: "Ms. Winifred Huel">,
       - #<Judge id: 27, casa_org_id: 919, created_at: "2022-12-03 19:44:44.169224000 +0000", updated_at: "2022-12-03 19:44:44.169224000 +0000", active: true, name: "Msgr. Lashell Dach">,
       - #<Judge id: 29, casa_org_id: 919, created_at: "2022-12-03 19:44:44.177050000 +0000", updated_at: "2022-12-03 19:44:44.177050000 +0000", active: true, name: "Son Flatley">]
       +[#<Judge:0x00007f0408859720
       +  id: 28,
       +  casa_org_id: 919,
       +  created_at: Sat, 03 Dec 2022 19:44:44.173323000 UTC +00:00,
       +  updated_at: Sat, 03 Dec 2022 19:44:44.173323000 UTC +00:00,
       +  active: true,
       +  name: "Jay Lockman">,
       + #<Judge:0x00007f0408859658
       +  id: 26,
       +  casa_org_id: 919,
       +  created_at: Sat, 03 Dec 2022 19:44:44.164927000 UTC +00:00,
       +  updated_at: Sat, 03 Dec 2022 19:44:44.164927000 UTC +00:00,
       +  active: true,
       +  name: "Lyle Pfeffer">,
       + #<Judge:0x00007f0408859590
       +  id: 27,
       +  casa_org_id: 919,
       +  created_at: Sat, 03 Dec 2022 19:44:44.169224000 UTC +00:00,
       +  updated_at: Sat, 03 Dec 2022 19:44:44.169224000 UTC +00:00,
       +  active: true,
       +  name: "Msgr. Lashell Dach">,
       + #<Judge:0x00007f04088594c8
       +  id: 30,
       +  casa_org_id: 919,
       +  created_at: Sat, 03 Dec 2022 19:44:44.181460000 UTC +00:00,
       +  updated_at: Sat, 03 Dec 2022 19:44:44.181460000 UTC +00:00,
       +  active: true,
       +  name: "Ms. Winifred Huel">,
       + #<Judge:0x00007f0408859400
       +  id: 29,
       +  casa_org_id: 919,
       +  created_at: Sat, 03 Dec 2022 19:44:44.177050000 UTC +00:00,
       +  updated_at: Sat, 03 Dec 2022 19:44:44.177050000 UTC +00:00,
       +  active: true,
       +  name: "Son Flatley">]
     # ./spec/models/judge_spec.rb:30:in `block (3 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### [Docker] Casa Cases Controller incorrect error status code
```
   1) CasaCasesController when logged in as an admin user #deactivate when request formate is json should return 404 error when provided invalid case_id
     Failure/Error: expect(response.status).to eq 404

       expected: 404
            got: 200

       (compared using ==)
     # ./spec/controllers/casa_cases_controller_spec.rb:28:in `block (5 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### [Rspec] Edit Volunteer Supervisor Name HTML Escape x12  
```
Failures:

  1) /volunteers GET /edit shows correct supervisor options
     Failure/Error: supervisors.each { |supervisor| expect(page).to include(supervisor.display_name) }

       expected "<!DOCTYPE html>\n<html>\n<head>\n  <title>CASA Volunteer Tracking</title>\n\n  \n  \n\n  <meta name=...l\">SMS Terms &amp; Conditions</a>\n    </span>\n  </span>\n</footer>\n\n</div>\n</body>\n</html>\n" to include "Nicolas O'Kon"
       Diff:
       @@ -1,293 +1,585 @@
       -Nicolas O'Kon
       +<!DOCTYPE html>
       +<html>
       +<head>
       +  <title>CASA Volunteer Tracking</title>
       +
       +  
       +  
       +
       +  <meta name="description" content="Volunteer activity tracking for CASA volunteers, supervisors, and administrators.">
       +  <meta name="viewport" content="width=device-width,initial-scale=1">
       +
       +  <meta property="og:title" content="CASA Volunteer Tracking">
       +  <meta property="og:description" content="Volunteer activity tracking for CASA volunteers, supervisors, and administrators.">
       +  <meta property="og:url" content="http://www.example.com/">
       +  <meta property="og:image" content="http://www.example.com/assets/login-fa5a101a63c8827f12a91ebbac10f6577d91b6d3dc84de579acf2eff477bfc7d.jpg">
       +
       +  <link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-57x57-99eab95725d4b5cb923317a8dc1f4e6bdc959cecdf3b5a5d25d2fd5fa7d7e264.png" sizes="57x57" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-60x60-837d7a074aec0c8bf24d67262494e17ea86911cbf1a94628ff42646c9da9d7d6.png" sizes="60x60" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-72x72-fb24a90476081de29a65aee438467b6e4385ec8e51ef1ce0ba053491981324ce.png" sizes="72x72" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-76x76-8cbc7596302ca9152ca84106577522ec114661ae82b88d04e9df534501726746.png" sizes="76x76" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-114x114-09b7deba68c41bfc4c45845da64817bd195f7949e53ee94c4e9c738f6d31a948.png" sizes="114x114" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-120x120-cf7b6593721f679b589e2c371160e56d445b9d52e012fa26fcba0b13611e8447.png" sizes="120x120" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-144x144-ba1cd68311398a1ca9edc47400b9beae97a50d7e3e00c12dc341a70ebfbb6923.png" sizes="144x144" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-152x152-b2cd52aa45ee76e428c87e27b7a1c5f00fcb657988ce2276f7da3c9fce21de87.png" sizes="152x152" />
       +<link rel="apple-touch-icon" type="image/x-icon" href="/assets/apple-icon-180x180-bd7c7b2b3cb9ee8330436768709c326a95170ef72be30b4b5ec4e025f07087a3.png" sizes="180x180" />
       +<link rel="icon" type="image/png" href="/assets/android-icon-192x192-e9f0a988ce4e63ec0a81034e884e711f8136b9a7d99225913a2f622a57d14bb7.png" sizes="192x192" />
       +<link rel="icon" type="image/png" href="/assets/favicon-32x32-9a91f30ee37faa81c9e092612a0f101dee43c56fe4cd7b3c8195c494ae307210.png" sizes="32x32" />
       +<link rel="icon" type="image/png" href="/assets/favicon-96x96-b34be23cf8ee8417b73f45ff161da2598a2446628fa76805e92937a18b9cd9c1.png" sizes="96x96" />
       +<link rel="icon" type="image/png" href="/assets/favicon-16x16-8520149c92cb0e0b0637e56c359201033e0717d9675c41c3d4c08a86fbcee6b7.png" sizes="16x16" />
       +<meta name="msapplication-TileColor" content="#ffffff">
       +<meta name="msapplication-TileImage" content="/assets/ms-icon-144x144-ba1cd68311398a1ca9edc47400b9beae97a50d7e3e00c12dc341a70ebfbb6923.png">
       +<meta name="theme-color" content="#ffffff">
       +
       +
       +  <script src="/assets/application-835a43a11d112910eb3a037f3df72155ba41953fec3562964490a6bb29c7db78.js" data-turbo-track="reload" defer="defer"></script>
       +  <link rel="stylesheet" href="/assets/application-3e0eee36f8626ef0b614447d861c2145df1d957fe7613fe29ae761ebbabcae6e.css" data-turbo-track="reload" />
       +
       +  <style>
       +    /* Override one of fontawesome's style rules to link fonts with fingerprinted file names */
       +    @font-face {
       +      font-family: 'Font Awesome 6 Free';
       +      font-style: normal;
       +      font-weight: 900;
       +      font-display: $fa-font-display;
       +      src: url('/assets/fa-solid-900-342a65c5fc675ba7ab8c0c6c7781e87b647b25eb7a7f126e8f3c8e5362327d03.woff2') format('woff2'),
       +        url('/assets/fa-solid-900-c5f0df81045a248b9ef094f1352137231cb441c51f5f88ecbed36a3fa130e18b.ttf') format('truetype');
       +    }
       +  </style>
       +</head>
       +<body class="volunteers volunteers-edit">
       +  <noscript>
       +    <div>
       +      <h2>
       +        Please enable javascript
       +      </h2>
       +      <p>
       +        This app requires javascript to work
       +      </p>
       +    </div>
       +  </noscript>
       +  <nav class="navbar mobile">
       +  <img sizes="72x72" rel="icon" type="image/png" class="mobile-icon" src="/assets/icon-logo-8bd5ebedc49ef88ae2c767f2b1b0fc80ac56f82715628f9a9d28b013719a7736.png" />
       +  <button id="toggle-sidebar-js" type="button" class="btn btn-outline-light">
       +    Menu
       +  </button>
       +</nav>
       +
       +  <div id="sidebar-js" class="sidebar-wrapper">
       +  <div class="sidebar-heading text-center">
       +      <a href="/"><img id="casa-logo" alt="CASA Logo" class="d-inline-block align-text-bottom" src="/assets/default-logo-ac9c000520f1459dfdb8c6f7e463cfa2c05236d955c3e1d0625c8c8fb9b6fdac.png" /></a>
       +  </div>
       +  <div class="sidebar-container">
       +    <div class="sidebar-menu">
       +      <div class="list-group list-group-flush">
       +          <a class="list-group-item " href="/notifications">Inbox</a>
       +          <a class="list-group-item " href="/supervisors">Supervisors</a>
       +          <a class="list-group-item active" href="/volunteers">Volunteers</a>
       +          <a class="list-group-item " href="/other_duties">Other Duties</a>
       +          <a class="list-group-item " href="/casa_cases">Cases</a>
       +          <a class="list-group-item " href="/casa_admins">Admins</a>
       +      </div>
       +    </div>
       +    <div class="sidebar-footer">
       +      <div class="list-group list-group-flush account-details">
       +        <li class="list-group-item">
       +          <span class="label">Location</span>
       +          <span class="value">CASA Org 911</span>
       +        </li>
       +        <li class="list-group-item">
       +          <span class="label">Role</span>
       +          <span class="value">Casa Admin</span>
       +        </li>
       +      </div>
       +      <div class="list-group list-group-flush footer-nav">
       +          <a class="list-group-item" href="/users/edit">Edit Profile</a>
       +            <a class="list-group-item" href="/case_court_reports">Generate Court Reports</a>
       +            <a class="list-group-item" href="/reimbursements">Reimbursement Queue</a>
       +            <a class="list-group-item" href="/reports">Export Data</a>
       +            <a class="list-group-item" href="/imports">System Imports</a>
       +            <a class="list-group-item" href="/mileage_rates">Mileage Rates</a>
       +            <a class="list-group-item" href="/casa_org/854/edit">Edit Organization</a>
       +          <li class="list-group-item">
       +            <strong>User 1091</strong>
       +            email1300@example.com
       +          </li>
       +        <a class="list-group-item" href="/users/sign_out">Log out</a>
       +        <div id="mobile-space"></div>
       +      </div>
       +    </div>
       +  </div>
       +</div>
       +
       +  <div class="footer container-fluid">
       +    <div class="content">
       +      <div class="header-flash">
       +</div>
       +
       +      <a href="/volunteers">Back</a>
       +
       +<div class="row">
       +  <div class="col-sm-12 form-header">
       +    <h1>Editing Volunteer</h1>
       +    <form id="cc-check" action="/volunteers/1056/reminder" accept-charset="UTF-8" method="post"><input type="hidden" name="_method" value="patch" autocomplete="off" />
       +  <input type="submit" name="commit" value="Send Reminder" class="btn btn-primary casa-case-button" id="reminder_button" data_toggle="tooltip" title="Remind volunteer to input case contacts" data-disable-with="Send Reminder" />
       +<label class="unbold" for="with_cc">
       +  <input type="checkbox" name="with_cc" id="with_cc" value="1" />
       +  Send CC to Supervisor and Admin
       +</label>
       +</form>
       +  </div>
       +  <div class="col-sm-12 form-header">
       +    <a class="btn btn-primary casa-case-button" href="/volunteers/1056/impersonate">Impersonate</a>
       +  </div>
       +</div>
       +<div class="card card-container">
       +  <div class="card-body">
       +    <form class="edit_volunteer" id="edit_volunteer_1056" action="/volunteers/1056" accept-charset="UTF-8" method="post"><input type="hidden" name="_method" value="patch" autocomplete="off" />
       +      
       +
       +      <div class="field form-group">
       +  <label for="volunteer_email">Email</label>
       +    <input class="form-control" type="text" value="email1304@example.com" name="volunteer[email]" id="volunteer_email" />
       +</div>
       +
       +<div class="field form-group">
       +  <label for="volunteer_display_name">Display name</label>
       +    <input class="form-control" type="text" value="User 1092" name="volunteer[display_name]" id="volunteer_display_name" />
       +</div>
       +
       +<div class="field form-group">
       +  <label for="volunteer_phone_number">Phone number</label>
       +    <input class="form-control" type="text" value="" name="volunteer[phone_number]" id="volunteer_phone_number" />
       +</div>
       +  <div class="field form-group">
       +    <label for="volunteer_address">Mailing address</label>
       +      
       +        <input class="form-control" type="text" name="volunteer[address_attributes][content]" id="volunteer_address_attributes_content" />
       +  </div>
       +
       +
       +      <div>
       +  <span class="font-weight-bold">CASA organization </span>
       +  CASA Org 908
       +</div>
       +<div>
       +  <span class="font-weight-bold">Added to system </span>
       +  January 30, 2023
       +</div>
       +<div>
       +  <span class="font-weight-bold">Invitation email sent </span>
       +  never
       +</div>
       +<div>
       +  <span class="font-weight-bold">Last logged in </span>
       +  never
       +</div>
       +<div>
       +  <span class="font-weight-bold">Invitation accepted </span>
       +  never
       +</div>
       +<div>
       +  <span class="font-weight-bold">Password reset last sent </span>
       +  never
       +</div>
       +
       +  <div>
       +    <span class="font-weight-bold">Learning Hours This Year</span>
       +    0h 0min
       +  </div>
       +
       +
       +      <p>
       +        <div class="field form-group">
       +    Volunteer is <span class="badge badge-success text-uppercase display-1">Active</span><br>
       +      <a class="btn btn-outline-danger" data-confirm="WARNING: Marking a volunteer inactive will make them unable to login. Are you sure you want to do this?" rel="nofollow" data-method="patch" href="/volunteers/1056/deactivate">Deactivate volunteer</a>
       +    <a class="btn btn-outline-danger" href="/volunteers/1056/resend_invitation">Resend Invitation (Email)</a>
       +    <a class="btn btn-outline-danger" href="/volunteers/1056/send_reactivation_alert">Send Reactivation Alert (SMS)</a>
       +</div>
       +
       +      </p>
       +
       +      <div class="actions">
       +        <input type="submit" name="commit" value="Submit" class="btn btn-primary" data-disable-with="Submit" />
       +      </div>
       +</form>  </div>
       +</div>
       +
       +<div class="notes">
       +  <h1 class="pt-5">Notes</h1>
       +
       +  <div class="card card-container">
       +    <div class="card-body">
       +      <br>
       +      <form id="volunteer-note-form" action="/volunteers/1056/notes" accept-charset="UTF-8" method="post">
       +        <h3>Create a New Note</h3>
       +        <div class="form-group">
       +          <textarea rows="5" placeholder="Enter a note regarding the volunteer. These notes are only visible to CASA administrators and supervisors." class="form-control" name="note[content]" id="note_content">
       +</textarea>
       +        </div>
       +
       +        <div class="actions">
       +          <input type="submit" name="commit" value="Save Note" class="btn btn-primary" id="note-submit" data-disable-with="Save Note" />
       +        </div>
       +</form>    </div>
       +  </div>
       +</div>
       +
       +
       +<div>
       +  <h1 class="pt-5">Manage Cases</h1>
       +
       +  <div class="card card-container">
       +    <div class="card-body">
       +
       +        <br>
       +
       +        <h3>Assign a New Case</h3>
       +
       +        <form class="new_case_assignment" id="new_case_assignment" action="/case_assignments?volunteer_id=1056" accept-charset="UTF-8" method="post">
       +
       +          <div class='form-group'>
       +            <label for='case_assignment_casa_case_id'>Select a Case</label>
       +            <select class="form-control select2" name="case_assignment[casa_case_id]" id="case_assignment_casa_case_id"><optgroup label="Not Assigned"></optgroup><optgroup label="Assigned"></optgroup></select>
       +          </div>
       +
       +          <input type="submit" name="commit" value="Assign Case" class="btn btn-primary" data-disable-with="Assign Case" />
       +</form>    </div>
       +  </div>
       +</div>
       +
       +<div>
       +  <h1 class="pt-5">Manage Supervisor</h1>
       +
       +  <div class="card card-container">
       +    <div class="card-body">
       +      <br>
       +        <h3>Assign a Supervisor</h3>
       +        <form class="new_supervisor_volunteer" id="new_supervisor_volunteer" action="/supervisor_volunteers?volunteer_id=1056" accept-charset="UTF-8" method="post">
       +
       +          <div class='form-group'>
       +            <label for='supervisor_volunteer_supervisor_id'>Select a Supervisor</label>
       +            <select name='supervisor_volunteer[supervisor_id]' class='form-control select2'>
       +                <option value="1053">Nicolas O&#39;Kon</option>
       +                <option value="1054">Mrs. Georgene Pagac</option>
       +                <option value="1055">Lonnie Kris</option>
       +            </select>
       +          </div>
       +          <input value="1056" autocomplete="off" type="hidden" name="supervisor_volunteer[volunteer_id]" id="supervisor_volunteer_volunteer_id" />
       +          <input type="submit" name="commit" value="Assign Supervisor" class="btn btn-primary" data-disable-with="Assign Supervisor" />
       +</form>    </div>
       +  </div>
       +</div>
       +
       +    </div>
       +  </div>
       +  <footer class="logged-in">
       +  <span class="copyright pull-left">© CASA / Volunteer Tracking</span>
       +  <span class="default-footer pull-right">
       +    <span class="col-12 col-sm-2">
       +      Built by <a href="https://rubyforgood.org/">Ruby For Good</a>
       +    </span>
       +    <span class="col-12 col-sm-2">
       +      <a href="https://form.typeform.com/to/iXY4BubB">Report a site issue</a>
       +    </span>
       +    <span class="col-12 col-sm-2">
       +      <a href="/sms-terms-conditions.html">SMS Terms &amp; Conditions</a>
       +    </span>
       +  </span>
       +</footer>
       +
       +</div>
       +</body>
       +</html>
     # ./spec/requests/volunteers_spec.rb:110:in `block (4 levels) in <top (required)>'
     # ./spec/requests/volunteers_spec.rb:110:in `each'
     # ./spec/requests/volunteers_spec.rb:110:in `block (3 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'

Finished in 4 minutes 36.6 seconds (files took 8.94 seconds to load)
2353 examples, 1 failure, 13 pending

Failed examples:

rspec ./spec/requests/volunteers_spec.rb:106 # /volunteers GET /edit shows correct supervisor options
```

### [Docker] Casa Admin Page Contains Volunteer Email x2  
```
   1) all_casa_admin/dashboard/show when authenticated user lets admin navigate to an organization and see casa_admins
     Failure/Error: expect(page).to_not have_text vol.email
       expected not to find text "email3@example.com" in "Please enable javascript\nThis app requires javascript to work\nMenu\nPatch Notes\nLocation CASA / Volunteer Tracking Role All Casa Admin\nemail3@example.com Edit Profile Log out\nCASA Org 3\nAdministrators\nNew CASA Admin Return to Organizations\nName Email Created At Actions User 1 email1@example.com February 15, 2023 Edit User 2 email2@example.com February 15, 2023 Edit\nDetails\nNumber of admins: 2 Number of supervisors: 0 Number of active volunteers: 0 Number of inactive volunteers: 0 Number of active cases: 0 Number of inactive cases: 0 Number of all case contacts including inactives: 0 Number of active supervisor to volunteer assignments: 0 Number of active case assignments: 0\n© CASA / Volunteer Tracking Built by Ruby For Good Report a site issue SMS Terms & Conditions"
     # ./spec/system/all_casa_admins/dashboard/show_spec.rb:32:in `block (3 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### [Rspec] Missing Resolve Reminder Button for Followups

```  1) followups/create Creating a followup when confirming the Swal alert creates a followup without a note when the note textarea is empty
     Failure/Error: expect(page).to have_button("Resolve Reminder")
       expected to find button "Resolve Reminder" that is not disabled but there were no matches

     [Screenshot Image]: /home/runner/work/casa/casa/tmp/capybara/failures_r_spec_example_groups_followups_create_creating_a_followup_when_confirming_the_swal_alert_creates_a_followup_without_a_note_when_the_note_textarea_is_empty_291.png


     # ./spec/system/case_contacts/followups/create_spec.rb:37:in `block (4 levels) in <top (required)>'
```

### Factory bot lint. Duplicate Language Name x2
```
FactoryBot::InvalidFactoryError: The following factories are invalid:

* user_language - Validation failed: Name has already been taken (ActiveRecord::RecordInvalid)
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/factory_bot-6.2.1/lib/factory_bot/linter.rb:13:in `lint!'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/factory_bot-6.2.1/lib/factory_bot.rb:70:in `lint'
/home/runner/work/casa/casa/lib/tasks/lint_factory_bot.rake:7:in `block (3 levels) in <top (required)>'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/activerecord-7.0.4.2/lib/active_record/connection_adapters/abstract/transaction.rb:319:in `block in within_new_transaction'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/activesupport-7.0.4.2/lib/active_support/concurrency/load_interlock_aware_monitor.rb:25:in `handle_interrupt'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/activesupport-7.0.4.2/lib/active_support/concurrency/load_interlock_aware_monitor.rb:25:in `block in synchronize'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/activesupport-7.0.4.2/lib/active_support/concurrency/load_interlock_aware_monitor.rb:21:in `handle_interrupt'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/activesupport-7.0.4.2/lib/active_support/concurrency/load_interlock_aware_monitor.rb:21:in `synchronize'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/activerecord-7.0.4.2/lib/active_record/connection_adapters/abstract/transaction.rb:317:in `within_new_transaction'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/activerecord-7.0.4.2/lib/active_record/connection_adapters/abstract/database_statements.rb:316:in `transaction'
/home/runner/work/casa/casa/lib/tasks/lint_factory_bot.rake:6:in `block (2 levels) in <top (required)>'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/bugsnag-6.25.2/lib/bugsnag/integrations/rake.rb:20:in `execute'
/home/runner/work/casa/casa/vendor/bundle/ruby/3.1.0/gems/rake-13.0.6/exe/rake:27:in `<top (required)>'
/opt/hostedtoolcache/Ruby/3.1.2/x64/bin/bundle:25:in `load'
/opt/hostedtoolcache/Ruby/3.1.2/x64/bin/bundle:25:in `<main>'
```

### [Docker] update supervisor email too permissive
```
  1) SupervisorPolicy update_supervisor_email? when user is not an admin or the record does not permit the other supervisor user to update volunteer email
     Failure/Error: is_expected.to_not permit(supervisor, second_supervisor)
       Expected SupervisorPolicy not to grant update_supervisor_email? on #<Supervisor:0x00007f4461f74700> but update_supervisor_email? was granted
     # ./spec/policies/supervisor_policy_spec.rb:28:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```

### [Docker] update supervisor too permissive
```
  1) SupervisorPolicy update? does not allow supervisors to update other supervisors
     Failure/Error: is_expected.not_to permit(supervisor, another_supervisor)
       Expected SupervisorPolicy not to grant update? on #<Supervisor:0x00007fd020836470> but update? was granted
     # ./spec/policies/supervisor_policy_spec.rb:58:in `block (3 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```


### [Docker] add_language allowed between organizations 
```
     1) UserPolicy add_language? when user is a supervisor does not allow a supervisor to add a language to a volunteer in a different organization
     Failure/Error: is_expected.not_to permit(supervisor, volunteer_b)
       Expected UserPolicy not to grant add_language? on #<Volunteer:0x00007f1499f9c630> but add_language? was granted
     # ./spec/policies/user_policy_spec.rb:71:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```