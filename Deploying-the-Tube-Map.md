By @tanessav

## Frontend
If you want to deploy changes you've made to the frontend, you need to update the "gh-pages" branch of the repository. The frontend is hosted via Github pages and the changes are live. 

* Switch to the `sequenceTubeMap/frontend/` folder
* Create a local configuration setting BACKEND_URL to the Azure server:
`echo '{"BACKEND_URL": "https://api.tubemap.graphs.vg"}' > config.json`
* Run `node_modules/gulp/bin/gulp.js` to build the frontend into the `sequenceTubeMap/frontend/dist` directory
* Create a new directory outside of the `sequenceTubeMap` directory. For example, you can name the directory `newfrontend`
* Switch to the `sequenceTubeMap/frontend/dist` folder
* Copy all the new frontend files from there into the `newfrontend` directory: `cp -r * ../../../newfrontend` so that you don't lose all your new files when checking out the gh-pages branch
* Checkout the gh-pages branch of the previous frontend files: `git checkout origin/gh-pages`
* Create a new gh-pages branch for the new frontend files: `git checkout -b gh-pages`
* Switch to the sequenceTubeMap directory from the current directory you're in: `cd ../..`
* Copy the new frontend files back into current directory: `cp -r ../newfrontend/* .`
* Add and commit the new frontend files using `git commit -a`
* Push the changes to your gh-pages branch


## Backend
To deploy changes on the backend, you'll need an account on the Azure server where the backend is hosted on. Any changes must be updated and copied on to the Azure server. The folder group owner must also add your account to the group so that you can run pm2 commands. 
* Login to the Azure server with your ssh key
* Run `git fetch` from the sequence tube map origin/master repo to update the server with your changes
* Run `git checkout origin/master`
* In order to run pm2 commands to restart the server, change $HOME to /home/wolfgang like this: `env HOME=/home/wolfgang pm2 list`
* Restart the backend server with the command: `pm2 restart all`