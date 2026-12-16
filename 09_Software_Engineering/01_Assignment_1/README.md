# Polls App

<p align="center">
  <img src="docs/img/cover.jpg" alt="Polls App cover" width="560">
</p>

A Django polls application (the Django tutorial project) deployed to AWS Elastic Beanstalk, with a homepage at `/` and the polls at `/polls/`.

## Live Application

- [Main app](http://djangotutorial-env.us-east-1.elasticbeanstalk.com)
- [Polls](http://djangotutorial-env.us-east-1.elasticbeanstalk.com/polls/)

## Layout

```
djangotutorial/
├── manage.py
├── mysite/            settings, urls, views (homepage), wsgi
├── polls/             Django app
├── .ebextensions/     Elastic Beanstalk config (WSGIPath: mysite.wsgi:application)
└── requirements.txt   runtime dependencies
```

## Deploy

Needs the AWS CLI and EB CLI.

```bash
cd djangotutorial
eb init            # region us-east-1, Python 3.13 platform
eb create your-env-name
eb setenv ALLOWED_HOSTS=your-env.us-east-1.elasticbeanstalk.com,.elasticbeanstalk.com DEBUG=False SECRET_KEY=your-secret-key
eb deploy
eb status
```

## CI

`.travis.yml` runs the tests with coverage on pushes to `main`.

## Notes

- SQLite is the database.
- Static files are collected via `STATIC_ROOT`.
- Health checks can take 2-3 minutes to update after a change.
