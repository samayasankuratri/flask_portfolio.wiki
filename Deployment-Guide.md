Deployment process
* Deployment is going to be run by Canakit's raspberry pi 4.
* VNC will need to be downloaded to be able to access the raspberry pi.
* First, in terminal, set up the requirements and packages needed to run the raspberry pi.
* Next, add git to the terminal (git clone) and make sure the clone and cd name match the repository name. (Found on Nighthawk Coders github)
* Then, activate the environment by installing Gunicorn and requirements.txt
* Test Gunicorn and python in the browser.
* Build and Validate Gunicorn and Nginx configuration files.
* Register the public IP address to a Domain.

Frequency
* Scrum Master or TO will take over if Deployment manager is absent.
* All git commits will need to be added to the deployed website through terminal (git pull).
* Commits should be pushed 2 days before the deadline to ensure that there are no problems.
* Website should be updated twice a week.

How to Update Deployed Website
* Log into VNC viewer and open terminal on the raspberry pi
* check the present working directory (pwd)
* If already in flask_portfolio do not do the next step
* If it says pi/home type "cd flask_portfolio" to change the directory
* Then type git stash to stash any local changed
* Now type git pull
* Once all the code is pulled restart the service file with these commands
* sudo systemctl start studyowl.service
* sudo systemctl enable studyowl.service
* sudo systemctl status studyowl.service
* Next type source studyowl/bin/activate to activate the virtual environment
* Then type python main.py to start the website again with updated code

About branches
* Use a branch to isolate development work without affecting other branches in the repository. Each repository has one default branch, and can have multiple other branches. You can merge a branch into another branch using a pull request.
* You always create a branch from an existing branch. Typically, you might create a new branch from the default branch of your repository. You can then work on this new branch in isolation from changes that other people are making to the repository. A branch you create to build a feature is commonly referred to as a feature branch or topic branch.
* [Creating a branch:](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository )
1. On GitHub.com, navigate to the main page of the repository.
2. Optionally, if you want to create your new branch from a branch other than the default branch for the repository, click  NUMBER branches then choose another branch:
3. Click the branch selector menu.
4. Type a unique name for your new branch, then select Create branch. 
![](https://docs.google.com/document/d/1Nj5nFR9Kkz0DKwxg86z-zsEpi03D3u_hY9ONejJgk5s/edit#)
* Once you're satisfied with your work, you can open a pull request to merge the changes in the current branch (the head branch) into another branch (the base branch). For more information, [creating/merging pull requests](https://docs.google.com/document/d/1CdJLA25hYVPAbpzplLJPiQwwRcB6fx_Z1bTE1DYjWaU/edit).
