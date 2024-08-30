- goal: learn different languages, frameworks and libraries

- deliverables:
  - ?
    - switch organization -> switch organization done

  - public
    - create -> create done
    - sign in -> sign in done
    - sign out -> sign out done
    - start reset password
      - -> start reset password done
      - -> unverified email
    - reset password -> reset password done

  - user
    - read
    - update -> read
    - delete -> delete done
    - start verify email -> start verify email done
    - verify email
      - -> read
      - -> expired email verification
    - change password -> change password done

  - organization
    - read
    - update -> read

  - organization's activities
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
    - import -> list
  - organization's staff invitation activities
    - create -> list
    - list

  - organization's staff requests
    - list
    - accept -> list
    - deny -> list

  - organization's staff request activities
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