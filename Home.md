Welcome to the casa wiki!

### Planned database structure (as of 18 March 2020)

All database tables will have id, created_at, updated_at, and a change tracking table (papertrail gem)
1. casa: name
1. all_casa_admin: email, name, hashed_password(devise)
1. user: email, name, casa_id, hashed_password(devise), role(enum: inactive, volunteer, supervisor, casa-admin)
1. supervisor_volunteer: volunteer_user_id, supervisor_user_id (whatever case a volunteer is on, their supervisor can see it)
zoe - CASA  3 hours ago
the latter.
1. case_assignment: volunteer_user_id, case_id, is_active -  since multiple volunteers can be assigned to the same case in different quarters
1. case: case#, teen_program_eligible
1. case_update: user_id, case_id, (since a volunteer can switch cases or have multiple), update_type. (youth, school, social worker, therapeutic agency worker contact, therapist, attorney, bio-parent, foster parent, other family contact, supervisor, court, other), other_type_text
1. uploaded_import: import_json (only saved fields?) maybe don't do this at all, in-memory only

### Planned primary dependencies (as of 28 March 2020)

1. Rails
1. Devise - auth https://github.com/heartcombo/devise
1. Pundit - authorization management (goes w devise) https://github.com/varvet/pundit
1. Paper_trail gem (change tracking) https://github.com/paper-trail-gem/paper_trail
1. Gem role-ify DON’T USE - Betsy github/RolifyCommunity/rolify
1. For rails enum columns like case_update_type: WATCH OUT for rails enum handling - integers and ordering issues


Some UI mockups based on what we know now (28 March 2020)
![overview](https://user-images.githubusercontent.com/578159/77836179-2fe2d900-7111-11ea-9a2b-e261d67b3963.jpg)
![IMG_20200328_152222](https://user-images.githubusercontent.com/578159/77836178-2f4a4280-7111-11ea-94b0-fd9b531afa47.jpg)
![IMG_20200328_152243](https://user-images.githubusercontent.com/578159/77836169-26f20780-7111-11ea-91d9-f479e09f3496.jpg)
![IMG_20200328_152241](https://user-images.githubusercontent.com/578159/77836172-2c4f5200-7111-11ea-8905-9af66b4f3054.jpg)
![IMG_20200328_152239](https://user-images.githubusercontent.com/578159/77836173-2d807f00-7111-11ea-9fce-32fab607eb11.jpg)
![IMG_20200328_152230](https://user-images.githubusercontent.com/578159/77836175-2e191580-7111-11ea-86ac-cf0ca8c809d2.jpg)

