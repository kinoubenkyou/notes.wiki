- goal: learn different languages, frameworks and libraries

- deliverables:

  - homepage

  - user
    - create -> create done
    - read
    - update -> read
    - delete -> delete done
    - sign in -> homepage
    - sign out -> sign out done
    - switch organization -> homepage
    - verify email
      - -> read
      - -> expired_email_verification
      - start verify email -> start verify email done
    - reset password -> reset password done
      - start reset password -> start reset password done
    - change password -> change password done

  - organization
    - read
    - update -> read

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

  - user's notifications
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