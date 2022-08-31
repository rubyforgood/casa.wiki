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