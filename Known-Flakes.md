```
   1) CasaOrg generate_contact_types_and_hearing_types generates default contact type groups matches default contact type groups
     Failure/Error: expect(groups_hash).to match_array(ContactTypeGroup::DEFAULT_CONTACT_TYPE_GROUPS.stringify_keys)

       expected collection contained:  [["CASA", ["Youth", "Supervisor"]], ["Education", ["School", "Guidance Counselor", "Teacher", "IEP Te... Parent", "Caregiver Family", "Therapeutic Agency Worker"]], ["Social Services", ["Social Worker"]]]
       actual collection contained:    [["CASA", ["Youth", "Supervisor"]], ["Education", ["School", "Guidance Counselor", "Teacher", "IEP Te...ver Family", "Foster Parent", "Therapeutic Agency Worker"]], ["Social Services", ["Social Worker"]]]
       the missing elements were:      [["Placement", ["Foster Parent", "Caregiver Family", "Therapeutic Agency Worker"]]]
       the extra elements were:        [["Placement", ["Caregiver Family", "Foster Parent", "Therapeutic Agency Worker"]]]
     # ./spec/models/casa_org_spec.rb:72:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```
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
### CSV Quotes Flake  
Issue: https://github.com/rubyforgood/casa/issues/3877  
```

  1) LearningHoursExportCsvService#perform returns a csv as string with larning hours
     Failure/Error:
       expect(result).to eq("Volunteer Name,Learning Hours Title,Learning Hours Type,Duration,Date Of Learning\n" \
         "#{user.display_name},#{learning_hour.name},#{learning_hour.learning_type},2:30,2022-06-20\n")

       expected: "Volunteer Name,Learning Hours Title,Learning Hours Type,Duration,Date Of Learning\nUser 846,Those Barren Leaves, Thrones, Dominations,other,2:30,2022-06-20\n"
            got: "Volunteer Name,Learning Hours Title,Learning Hours Type,Duration,Date Of Learning\nUser 846,\"Those Barren Leaves, Thrones, Dominations\",other,2:30,2022-06-20\n"

       (compared using ==)

       Diff:
       @@ -1,3 +1,3 @@
        Volunteer Name,Learning Hours Title,Learning Hours Type,Duration,Date Of Learning
       -User 846,Those Barren Leaves, Thrones, Dominations,other,2:30,2022-06-20
       +User 846,"Those Barren Leaves, Thrones, Dominations",other,2:30,2022-06-20
     # ./spec/services/learning_hours_export_csv_service_spec.rb:17:in `block (3 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'
```
### LearningHours Timeout Docker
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
### RSpec Failure
```
   1) /casa_cases as a volunteer GET /index shows only duties from the user
     Failure/Error: expect(response.body).not_to include(other.decorate.truncate_notes)
       expected "<!DOCTYPE html>\n<html>\n<head>\n  <title>CASA Volunteer Tracking</title>\n\n  \n  \n\n  <meta name=...block (4 levels) in <top (required)>'\\n\\n\");\n  }\n}\n\n/*]]>*/</script>\n\n\n</body>\n</html>\n" not to include "<p>Bring in that floating fat man, the Baron!</p>"
     # ./spec/requests/casa_cases_spec.rb:555:in `block (4 levels) in <top (required)>'
```
### Reimbursement Datatable Sorted Order Flake
```
   1) ReimbursementDatatable multiple record handling order by miles driven behaves like a sorted results set explicit ascending order should order correctly
     Failure/Error: expect(first_result[:id]).to eq(sorted_case_contacts.first.id.to_s)

       expected: "80"
            got: "86"

       (compared using ==)
     Shared Example Group: "a sorted results set" called from ./spec/datatables/reimbursement_datatable_spec.rb:158
     # ./spec/datatables/reimbursement_datatable_spec.rb:33:in `block (4 levels) in <top (required)>'
```