# The installation guide
Blesc SimpleSoftware is a series of project which aim at developing software which is not only open source but, as the name suggests, is also as simple to use as possible. We tried to minimize the effort and managed to simplify the hole set up to a absolute minimum.

Essentially all you need to do is to download and start it. 

## Requirements
You need to have **python** and **pip** installed on your system for the project to work.
Also you need **administrator or root privileges** to execute the set up. 

## Linux
After downloading and unzipped the project from github or via

`git clone https://github.com/BlescODev/SimpleCms.git`

open a new console window, **navigate to the SimpleCms** folder and execute

`sudo -H python3 setup.py`

type your password and hit enter.

Done. You successfully installed and set up SimpleCms. The server should be up and running at

`https://localhost:8080`

### Troubleshooting
If you get an error like `Permission denied` check the command and ensure you didn't forget the `sudo`.
If you did so your user does not have enough permission for this action. You could try to use the root account. Switch to the root account by using this command:

`su root`

and then enter the password for the root account and retry the command which failed.
If it still doesn't work contact your system administrator or if its your personal laptop reach out for support by the instance who sold it to you.

## Windows
After downloading and unzipped the project from github or via git (if installed) 

`git clone https://github.com/BlescODev/SimpleCms.git`

open a new cmd window, **navigate to the SimpleCms** folder and execute

`python setup.py`

Done. You successfully installed and set up SimpleCms. The server should be up and running at

`https://localhost:8080`

### Troubleshooting
Coming soon

## OSX
Coming soon