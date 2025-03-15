# AWS ECS - django logging flow:

1. `django.server` python logger
2. `logging.StreamHandler` python handler
3. `sys.stderr`
4. `awslogs` driver
5. Amazon CloudWatch

Django uses two loggers: `django` and `django.server`.

By default[[ref]](https://docs.djangoproject.com/en/5.1/ref/logging/#default-logging-definition), `django.server` doesn't propagate to `django`.

`django` logger is handled by `logging.StreamHandler` with `True` `setting.DEBUG` and `django.utils.log.AdminEmailHandler` with `False` `setting.DEBUG`.

`django.server` is handled by `logging.StreamHandler`.

`django.utils.log.AdminEmailHandler`[[ref]](https://docs.djangoproject.com/en/5.1/ref/logging/#django.utils.log.AdminEmailHandler) sends logs to `settings.ADMINS`[[ref]](https://docs.djangoproject.com/en/5.1/ref/settings/#admins), which is empty.

`logging.StreamHandler`[[ref]](https://docs.python.org/3/library/logging.handlers.html#logging.StreamHandler) sends logs to `sys.stderr`.

If enabled, `awslogs` driver passes[[ref]](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) logs from AWS ECS containers's `STDOUT` and `STDERR` to AWS CloudWatch.