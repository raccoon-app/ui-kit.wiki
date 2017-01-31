# Preview
https://raccoon-app-ui-kit.herokuapp.com/

# Environment variables can be changed in settings
https://dashboard.heroku.com/apps/raccoon-app-ui-kit/settings

# How to deploy 

- Install https://devcenter.heroku.com/articles/heroku-cli
- Login with your credentials:
`heroku login`
- Add heroku repository to remotes :
`heroku git:remote -a raccoon-app-ui-kit`
- Push your code to heroku repository master branch
`git push heroku yourLocalBranch:master --force`

# How to see logs
`heroku logs`