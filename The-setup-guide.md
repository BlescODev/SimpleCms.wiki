# The setup guide
Blesc SimpleSoftware is a series of project which aim at developing software which is not only open source but, as the name suggests, is also as simple to use as possible. We tried to minimize the effort needed and managed to simplify the whole setup to a absolute minimum.

Essentially all you need to do is to download and start it. 

## Requirements
You need to have **[python](https://simple.wikipedia.org/wiki/Python_%28programming_language%29)** and **pip** installed on your system for the project to work. If you haven't installed these dependencies, we recommend our [python and pip installation guide](https://github.com/BlescODev/SimpleCms/wiki/The-python-and-pip-installation-guide).

If you're working with a Linux machine you need **root privileges** to execute the setup successfully. 

## Linux
After you have successfully downloaded and unzipped the project from github or via

`git clone https://github.com/BlescODev/SimpleCms.git`

open a new [console](https://en.wikipedia.org/wiki/Linux_console) window, **navigate to the SimpleCms** folder and execute

`sudo -H python3 setup.py`

If your password is required type it in and hit enter.

The last thing you need to do and from now on the only thing to needed to start the server is execute the Main in the server folder. Navigate to the folder named server  and start the main program like so:
`python3 Main.py`

Done. You successfully installed and setup SimpleCms. The server should be up and running at

`https://localhost:8080`

### Troubleshooting
If you get the Permission denied error check your command and ensure you didn't forget the 'sudo' at the beginning. 'sudo' elevates the following command to be executed with root privileges. 
If you didn't forget it your user is not allowed to take this action. You need to change to a user with the required rights. Use this command to __switch to this user__:

'su \<username\>'

Enter the password the account and retry the command which failed.
If it still doesn't work contact your system administrator or if its your personal laptop reach out for support from the manufacturer.

## Windows
After you have successfully downloaded and unzipped the project from github or via (if installed) 

`git clone https://github.com/BlescODev/SimpleCms.git`

Open a new cmd window, **navigate to the SimpleCms** folder and execute

`python setup.py`

The last thing you need to do and from now on the only thing to needed to start the server is execute the Main in the server folder. Navigate to the folder named server  and start the main program like so:
`python3 Main.py`

Done. You successfully installed and setup SimpleCms. The server should be up and running at

`https://localhost:8080`

### Troubleshooting
Coming soon

## OSX
Coming soon