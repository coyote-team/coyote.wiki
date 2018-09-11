## Process: 
A contributor creates a PR and a preview app is generated. Squashing and merging that PR successfully merges the new code with staging branch, deploys to staging environment (staging.coyote.pics) and copies the production environment database to the staging environment. 

***

## Deploying to [Production](https://live.coyote.pics/):
* Ensure all the desired code is pushed to the `master` branch. 
* Then, push the `master` branch to the `production` branch. 


***

## Deploy to [Staging](https://staging.coyote.pics/):
* Ensure all the desired code is pushed to the `master` branch. Pushes to `master` result in an auto-deploy to the staging environment. 

***

