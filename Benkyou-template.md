- goal: learn different languages, frameworks and libraries

- deliverables:

  - user
    - create -> create done
    - read
    - update -> read
    - delete -> delete done
    - sign in -> sign in done
    - sign out -> sign out done
    - switch organization -> switch organization done
    - verify email
      - -> read
      - -> expired email verification
    - start verify email -> start verify email done
    - reset password -> reset password done
    - start reset password -> start reset password done
    - change password -> change password done

  - organization
    - read
    - update -> read
    - activity
      - create -> list
      - list

  - user's staff invitations
    - list
    - accept -> list
    - deny -> list

  - user's staff requests
    - create -> list
    - list
    - delete -> list
    - import -> list

  - organization's staff invitations
    - create -> list
    - list
    - delete -> list
    - activity
      - create -> list
      - list
    - import -> list

  - organization's staff requests
    - list
    - accept -> list
    - deny -> list
    - activity
      - create -> list
      - list

  - chat
    - ...

  - search
    - ...

- each deliverable:
  - model
  - controller (with authorization, cache)
    - list (with filter, sort, pagination)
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