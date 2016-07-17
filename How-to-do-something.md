- Redirect flask log to stream?
- Set time out for heroku worker?

For gunicron, append --timeout 300 to the Procfile definition, an example:

```
web: gunicorn wsgi:application --log-file=- --timeout 300
```