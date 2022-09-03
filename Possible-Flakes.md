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
### RSpec Reimbursement Datatable Sorted Order
```
   1) ReimbursementDatatable multiple record handling order by miles driven behaves like a sorted results set explicit ascending order should order correctly
     Failure/Error: expect(first_result[:id]).to eq(sorted_case_contacts.first.id.to_s)

       expected: "80"
            got: "86"

       (compared using ==)
     Shared Example Group: "a sorted results set" called from ./spec/datatables/reimbursement_datatable_spec.rb:158
     # ./spec/datatables/reimbursement_datatable_spec.rb:33:in `block (4 levels) in <top (required)>'
```

### Docker Volunteer View HTML Escape Apostrophe
```
 1) volunteers supervisor's dropdown when the supervisor is active shows up in the supervisor dropdown
     Failure/Error: expect(subject).to include(ERB::Util.url_encode(supervisor.display_name).gsub("%20", " ")) # don't flake on names with ' like O'Hara

       expected "<div class=\"row\">\n  <div class=\"col-sm-12 dashboard-table-header\">\n    <h1>Volunteers</h1>\n  ...      </thead>\n\n        <tbody>\n        </tbody>\n      </table>\n    </div>\n  </div>\n</div>\n" to include "Keith O%27Reilly"
       Diff:
       @@ -1,192 +1,383 @@
       -Keith O%27Reilly
       +<div class="row">
       +  <div class="col-sm-12 dashboard-table-header">
       +    <h1>Volunteers</h1>
       +    <button type="button" class="btn btn-primary mb-2 mb-md-0" data-toggle="modal" data-target="#visibleColumns">
       +      Pick displayed columns
       +    </button>
       +  </div>
       +</div>
       +<hr>
       +
       +<div class="row volunteer-filters">
       +  <div class="col-sm-12">
       +    <h4 class="pull-left mr-2">Filter by</h4>
       +    <div class="dropdown pull-left mr-2">
       +      <button class="btn btn-secondary dropdown-toggle show" type="button" id="dropdownMenuButton" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
       +        Supervisor
       +      </button>
       +      <div class="dropdown-menu supervisor-options">
       +        <div class="dropdown-item form-check">
       +          <input type="checkbox" name="supervisor-option-none" id="unassigned-vol-filter" value="" class="form-check-input" data-value="" />
       +          <label class="form-check-label" for="supervisor-option-none">No supervisor assignment</label>
       +        </div>
       +          <div class="dropdown-item form-check">
       +            <input type="checkbox" name="supervisor-option-keith_oreilly" id="supervisor-option-keith_oreilly" value="Keith O&#39;Reilly" class="form-check-input" data-value="Keith O&#39;Reilly" />
       +            <label class="form-check-label" for="supervisor-option-keith_oreilly">Keith O&#39;Reilly</label>
       +          </div>
       +      </div>
       +    </div>
       +    <div class="dropdown pull-left mr-2">
       +      <button class="btn btn-secondary dropdown-toggle show" type="button" id="dropdownMenuButton" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
       +        Status
       +      </button>
       +      <div class="dropdown-menu status-options" aria-labelledby="dropdownMenuButton">
       +        <div class="dropdown-item form-check">
       +          <input type="checkbox" name="status_option_active" id="status_option_active" value="true" class="form-check-input" data-value="true" checked="checked" />
       +          <label class="form-check-label" for="status_option_active">Active</label>
       +        </div>
       +        <div class="dropdown-item form-check">
       +          <input type="checkbox" name="status_option_inactive" id="status_option_inactive" value="false" class="form-check-input" data-value="false" />
       +          <label class="form-check-label" for="status_option_inactive">Inactive</label>
       +        </div>
       +      </div>
       +    </div>
       +    <div class="dropdown pull-left mr-2">
       +      <button class="btn btn-secondary dropdown-toggle show" type="button" id="dropdownMenuButton" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
       +      Assigned to Transition Aged Youth
       +      </button>
       +      <div class="dropdown-menu transition-youth-options" aria-labelledby="dropdownMenuButton">
       +        <div class="dropdown-item form-check">
       +          <input type="checkbox" name="transition_youth_option_yes" id="transition_youth_option_yes" value="true" class="form-check-input" data-value="true" checked="checked" />
       +          <label class="form-check-label" for="transition_youth_option_yes">Yes</label>
       +        </div>
       +        <div class="dropdown-item form-check">
       +          <input type="checkbox" name="transition_youth_option_no" id="transition_youth_option_no" value="false" class="form-check-input" data-value="false" checked="checked" />
       +          <label class="form-check-label" for="transition_youth_option_no">No</label>
       +        </div>
       +      </div>
       +    </div>
       +  </div>
       +</div>
       +<br>
       +
       +<div class="modal fade" id="visibleColumns" tabindex="-1" role="dialog" aria-labelledby="visibleColumnsLabel" aria-hidden="true">
       +  <div class="modal-dialog" role="document">
       +    <div class="modal-content">
       +      <div class="modal-header">
       +        <h5 class="modal-title" id="visibleColumnsLabel">Pick displayed columns</h5>
       +        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
       +          <span aria-hidden="true">&times;</span>
       +        </button>
       +      </div>
       +      <div class="modal-body">
       +        <div>
       +          Select columns:
       +
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-name" id="pick-name" value="1" class="form-check-input toggle-visibility" data-column="0" />
       +                  <label class="form-check-label" for="pick-name">Name</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-email" id="pick-email" value="1" class="form-check-input toggle-visibility" data-column="1" />
       +                  <label class="form-check-label" for="pick-email">Email</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-supervisor" id="pick-supervisor" value="1" class="form-check-input toggle-visibility" data-column="2" />
       +                  <label class="form-check-label" for="pick-supervisor">Supervisor</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-status" id="pick-status" value="1" class="form-check-input toggle-visibility" data-column="3" />
       +                  <label class="form-check-label" for="pick-status">Status</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-assigned_to_transition_aged_youth" id="pick-assigned_to_transition_aged_youth" value="1" class="form-check-input toggle-visibility" data-column="4" />
       +                  <label class="form-check-label" for="pick-assigned_to_transition_aged_youth">Assigned To Transition Aged Youth</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-case_number" id="pick-case_number" value="1" class="form-check-input toggle-visibility" data-column="5" />
       +                  <label class="form-check-label" for="pick-case_number">Case Number</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-last_attempted_contact" id="pick-last_attempted_contact" value="1" class="form-check-input toggle-visibility" data-column="6" />
       +                  <label class="form-check-label" for="pick-last_attempted_contact">Last Attempted Contact</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-contact_made_in_past_60_days" id="pick-contact_made_in_past_60_days" value="1" class="form-check-input toggle-visibility" data-column="7" />
       +                  <label class="form-check-label" for="pick-contact_made_in_past_60_days">Contact Made In Past 60 Days</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-hours_spent_in_days" id="pick-hours_spent_in_days" value="1" class="form-check-input toggle-visibility" data-column="8" />
       +                  <label class="form-check-label" for="pick-hours_spent_in_days">Hours Spent In Days</label>
       +                </div>
       +              </div>
       +            </div>
       +            <div class="row">
       +              <div class="col-sm-12">
       +                <div class="form-check">
       +                  <input type="checkbox" name="pick-actions" id="pick-actions" value="1" class="form-check-input toggle-visibility" data-column="9" />
       +                  <label class="form-check-label" for="pick-actions">Actions</label>
       +                </div>
       +              </div>
       +            </div>
       +        </div>
       +      </div>
       +      <div class="modal-footer">
       +        <button type="button" class="btn btn-primary" data-dismiss="modal">Close</button>
       +      </div>
       +    </div>
       +  </div>
       +</div>
       +
       +<div class="card card-container">
       +  <div class="card-body">
       +    <div class="table-responsive">
       +      <table
       +        class="table table-striped table-bordered"
       +        id="volunteers"
       +        data-source="/volunteers/datatable.json">
       +        <thead>
       +          <tr>
       +            <th>Name</th>
       +            <th>Email</th>
       +            <th>Supervisor</th>
       +            <th>Status</th>
       +            <th>Assigned To Transition Aged Youth</th>
       +            <th>Case Number(s)</th>
       +            <th>Last Attempted Contact</th>
       +            <th>Contacts Made in Past 60 Days</th>
       +            <th>Hours spent in last 30 days</th>
       +            <th>Actions</th>
       +          </tr>
       +        </thead>
       +
       +        <tbody>
       +        </tbody>
       +      </table>
       +    </div>
       +  </div>
       +</div>
     # ./spec/views/volunteers/index.html.erb_spec.rb:34:in `block (4 levels) in <top (required)>'
     # /usr/local/bundle/gems/webmock-3.18.1/lib/webmock/rspec.rb:37:in `block (2 levels) in <top (required)>'

Finished in 4 minutes 15.8 seconds (files took 9.27 seconds to load)
2174 examples, 1 failure, 12 pending
```