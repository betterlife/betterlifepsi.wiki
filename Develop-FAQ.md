* How to format date in jinja2 template?

```
# Format to string like 2014-03-14
{{ user.birthday.strftime('%Y-%m-%d')
```

* How to avoid output None for None object in jinja2 template?

```
{{ user.mobile_phone or ''}}
```