```bash
$ celery -A [project-name] worker --loglevel=info
```

```bash
$ celery -A [project-name] beat -l info --scheduler django_celery_beat.schedulers:DatabaseScheduler
```