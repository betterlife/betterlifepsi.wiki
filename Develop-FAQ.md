* How to get one object by primary key using flask-sqlalchemy?

Click here for [Official document](https://pythonhosted.org/Flask-SQLAlchemy/queries.html)
```
User.query.get(1)
```

* How to get count of list in jinja2 tempalte?
```
{% if alist |length ==0 %}  or  {% if alist |count ==0 %}
```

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

* How to resolve 400 bad request error caused by request parameter not exist in post form?

Use __request.form.get('gender')__ rather than __request.form['gender']__ to get value of the field on server side.

* How to test whether a variable is defined in jinja2 template?

```
{% if variable is defined %}
```