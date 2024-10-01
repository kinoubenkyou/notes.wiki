- goal: learn different languages, frameworks and libraries

- deliverables:
  - user
    - create
    - read
    - update
    - delete
    - sign in
    - sign out
    - change password
    - start verify email <- create
    - verify email
    - start reset password -> unverified email
    - reset password

  - organization
    - read
    - update
    - switch <- user sign in

  - organization's activities
    - create <- organization update
    - list

  - user's staff invitations
    - list
    - accept
    - deny

  - user's staff requests
    - create
    - list
    - delete
    - import

  - organization's staff invitations
    - create
    - list
    - delete
    - import
  - organization's staff invitation activities
    - create
      - <- organization's staff invitations create
      - <- organization's staff invitations delete
      - <- organization's staff invitations import
    - list

  - organization's staff requests
    - list
    - accept
    - deny

  - organization's staff request activities
    - create
      - <- organization's staff requests accept
      - <- organization's staff requests deny
    - list

  - chat
    - ...

  - search
    - ...

- each deliverable:
  - model
  - controller (with authorization, cache)
    - list
      - sort
      - pagination
      - filter
    - create/update (with validation)
  - view
  - functional test
  - unit test
  - api
  - api schema

- topics:
  - task queue (verify email, reset password, import)
  - storage (import)
  - real-time data (chat)

- tools:
  - relational database (other models)
  - key-value database (session)
  - document database (activity)
  - search engine (search)
  - web server
  - message broker