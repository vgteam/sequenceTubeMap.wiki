By @tanessav

## Frontend
If you want to deploy changes you've made to the frontend, you need to update the "gh-pages" branch of the repository. The frontend is hosted via Github pages and the changes are live. 

This is accomplished by following the procedure in [the deploy.md file in the repository](https://github.com/vgteam/sequenceTubeMap/blob/master/deploy.md).

## Backend
To deploy changes on the backend, you'll need an account on the AWS server where the backend is hosted on. Any changes must be updated and copied on to the server. The folder group owner must also add your account to the group so that you can run pm2 commands. 
* Login to the server with your ssh key
* Run `git fetch` from the sequence tube map origin/master repo to update the server with your changes
* Run `git checkout origin/master`
* In order to run pm2 commands to restart the server, change $HOME to /home/wolfgang like this: `env HOME=/home/wolfgang pm2 list`
* Restart the backend server with the command: `pm2 restart all`