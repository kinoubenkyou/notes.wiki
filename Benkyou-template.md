- goal: learn different languages, frameworks and libraries

- deliverables:

  - user
    - create -> create done
    - read
    - update -> read
    - delete -> delete done
    - sign in -> read
    - sign out -> sign out done
    - switch organization -> read organization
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
    - activity
      - create -> read
      - read

  - user's staffs
    - create -> read
    - read
    - delete -> read
    - accept -> read
    - deny -> read
    - import -> read

  - organization's staffs
    - create -> read
    - read
    - delete -> read
    - accept -> read
    - deny -> read
    - import -> read

  - notifications

- each deliverable:
  - model
  - controller (with authorization, cache)
    - read (with filter, sort, pagination)
    - create/update (with validation)
  - view
  - functional test
  - unit test
  - api
  - api schema

- topic:
  - relational database (other models)
  - key-value database (session)
  - task queue (verify email, reset password, import)
  - document database (activity)
  - storage (import)
  - real-time data (notifications)
  - search engine
  - web server
  - message broker