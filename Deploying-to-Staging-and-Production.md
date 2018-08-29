## Deploying to [Production](https://live.coyote.pics/):
* Ensure all the desired code is pushed to the `master` branch. 
* Then, push the `master` branch to the `production` branch. 


***

## Deploy to [Staging](https://staging.coyote.pics/):
* Deploying to staging must be done manually: 
  * Add the staging Heroku app origin and push the master branch to it using the following commands: 
    * `git remote add staging https://git.heroku.com/stagingcoyote.git`
    * `git push staging master`
