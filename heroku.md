# Preview
https://raccoon-app-ui-kit.herokuapp.com/

# How to deploy 

- Install https://devcenter.heroku.com/articles/heroku-cli
- Login with your credentials (Create account if you do not have one and ask for access rights):
`heroku login`
- Add heroku repository to remotes :
`heroku git:remote -a raccoon-app-ui-kit`
- Push to heroku master branch
`git push heroku yourLocalBranch:master --force`

# Environment variables can be changed in settings
https://dashboard.heroku.com/apps/raccoon-app-ui-kit/settings

# How to see logs
`heroku logs`