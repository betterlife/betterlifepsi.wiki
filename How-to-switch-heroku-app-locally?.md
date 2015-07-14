How to switch heroku app locally?

Just change the .git/config file and the follow *URL* parts:

```
[remote "heroku"]
	url = https://git.heroku.com/betterlife-flask-dev.git
	fetch = +refs/heads/*:refs/remotes/heroku/*
```