- goal: learn different languages, frameworks and libraries

- deliverables:

  - user
    - create
    - read
    - update
    - delete
    - sign in
    - sign out
    - switch organization
    - verify email
    - reset password
    - change password

  - organization
    - read
    - update

  - user's staffs
    - create
    - list
    - delete
    - accept
    - import

  - organization's staffs
    - create
    - list
    - delete
    - accept
    - import

  - notifications
    - create
    - read
    - delete
    - list
    - affect

  - user's setting
    - read
    - update
    - affect

  - organization's setting
    - read
    - update
    - affect

- each deliverable:
  - model
  - controller (with validation, authorization, cache)
  - view
  - functional test
  - unit test
  - api
  - api schema

- topic:
  - relational database (other models)
  - key-value database (sign in, sign out, switch organization)
  - message broker (verify email, import)
  - storage (import)
  - real-time data (notifications)
  - document database (setting)
  - search engine