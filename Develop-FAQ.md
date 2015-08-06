* How to format date in jinja2 template?

```
# Format to string like 2014-03-14
{{ user.birthday.strftime('%Y-%m-%d')
```

* How to avoid output None for None object in jinja2 template?

```
{{ user.mobile_phone or ''}}
```

* How to switch heroku app locally?
Just change the .git/config file and the follow URL parts:

```
[remote "heroku"]
    url = https://git.heroku.com/betterlife-flask-dev.git
    fetch = +refs/heads/*:refs/remotes/heroku/*
```