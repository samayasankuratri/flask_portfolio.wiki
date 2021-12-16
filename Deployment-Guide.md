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

