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