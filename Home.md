Main page

The most simple build pipeline ever...

1. Make a pull request
2. When your pull request is merged to master, update local master, then push it to the staging environment from your local machine:
 - git push remote_name_for_staging_env master
3. Make sure everything works, if not, create an issue to track it

Please use staging as the CI environment.

Staging
https://git.heroku.com/boiling-crag-6002.git

Production
https://git.heroku.com/gentle-garden-3796.git