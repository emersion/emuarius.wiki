Prerequisites:
- [docker](https://docs.docker.com/install/)
- a [heroku](https://heroku.com/) account
- the heroku [cli tool](https://devcenter.heroku.com/articles/heroku-cli)


```shell
git clone https://github.com/emersion/emuarius
cd emuarius
heroku container:login
heroku create
heroku container:push web
heroku container:release web
heroku ps:scale web=1
heroku open # The opened url is the EMUARIUS_ROOT_URL
```

Configure EMUARIUS_ROOT_URL and all EMUARIUS_TWITTER_* environment variables inside the [dashboard](https://dashboard.heroku.com/).