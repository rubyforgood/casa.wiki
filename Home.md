Welcome to the casa wiki!

### Planned database structure (as of 18 March 2020)

All database tables will have id, created_at, updated_at, and a change tracking table (papertrail gem)
1. casa: name
1. all_casa_admin: email, name, hashed_password(devise)
1. user: email, name, casa_id, hashed_password(devise), role(enum: inactive, volunteer, supervisor, casa-admin)
1. supervisor_volunteer: volunteer_user_id, supervisor_user_id
1. case_assignment: volunteer_id, case_id, is_active -  since multiple volunteers can be assigned to the same case in different quarters
1. case: case#, teen_program_eligible
1. case_update: user_id, case_id, (since a volunteer can switch cases or have multiple), update_type. (youth, school, social worker, therapeutic agency worker contact, therapist, attorney, bio-parent, foster parent, other family contact, supervisor, court, other), other_type_text
1. uploaded_import: import_json

### Planned primary dependencies (as of 28 March 2020)

1. Rails
1. Devise - auth https://github.com/heartcombo/devise
1. Pundit - authorization management (goes w devise) https://github.com/varvet/pundit
1. Paper_trail gem (change tracking) https://github.com/paper-trail-gem/paper_trail
1. Gem role-ify DON’T USE - Betsy github/RolifyCommunity/rolify
1. For rails enum columns like case_update_type: WATCH OUT for rails enum handling - integers and ordering issues


Some UI mockups based on what we know now (28 March 2020)
![admin_home](https://user-images.githubusercontent.com/578159/77831426-5f331f00-70ec-11ea-99a0-3f329fa6d021.jpg)
![volunteer_home_and_new_note](https://user-images.githubusercontent.com/578159/77831433-62c6a600-70ec-11ea-9f5a-7ab91a155e9b.jpg)
![admin_new_or_edit_volunteer](https://user-images.githubusercontent.com/578159/77831437-635f3c80-70ec-11ea-8b5f-7739f5c94345.jpg)
![admin_new_edit_supervisor](https://user-images.githubusercontent.com/578159/77831439-63f7d300-70ec-11ea-995e-9320b79ecdb3.jpg)
