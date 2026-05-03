> _Last reviewed: 2022-09-20_

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [table `users`](#table-users)
- [table `all_casa_admins`](#table-all_casa_admins)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

**We currently have two database tables and four user types:**

All of these are managed by Devise

### table `users`

column `users.role` can have values `Volunteer`, `Supervisor`, `Casa Admin`

### table `all_casa_admins`

column `all_casa_admins.role` can have value `All Casa Admin`
