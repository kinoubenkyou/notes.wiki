- goal: learn different languages, frameworks and libraries

- deliverables:

  - users
    - create
    - reset password

  - session
    - create
    - delete
    - switch organization

  - user
    - read
    - update
    - delete
    - verify email
    - change password

  - organization
    - read
    - update

  - user/staffs
    - create
    - list
    - delete
    - accept
    - import

  - organization/staffs
    - create
    - list
    - delete
    - accept
    - import

  - user/setting
    - read
    - update
    - use

  - organization/setting
    - read
    - update
    - use

- each deliverable:
  - model
  - controller (with validation, authorization, cache)
  - view
  - functional test
  - unit test
  - api
  - api schema

- tool:
  - relational database (models)
  - key-value database (session)
  - message queue
  - document database (setting)
  - search engine