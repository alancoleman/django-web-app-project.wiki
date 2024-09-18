## Hackershack
* How to make a website with Python and Django - BASICS (E01)
* https://www.youtube.com/watch?v=rA4X73E_HV0&t=18s

## pyenv tags in the terminal
If zsh ("zeesh") is being used in the terminal there is a scrip that needs to be added to the  ~/.zshrc file: \

https://github.com/alancoleman/django-web-app-project/blob/main/scripts/show_virtualenv_tag.sh

## Create a directories

`Documents mkdir python` \
`Documents cd python` \
`mkdir django-website` \
`cd django-website`

## Install pyenv
Pyenv is an outstanding tool for managing multiple Python installations. 
Pyenv-virtualenv is a pyenv plugin that facilitates the creation and management of Python virtual environments with pyenv. This is a compelling proposition, making it possible to manage multiple Python versions with pyenv and provide the means to control the Python environment in a more granular manner.
* https://realpython.com/intro-to-pyenv/
* https://medium.com/@derejehinsermu2/install-pyenv-and-pyenv-virtualenv-linux-debian-7568751e2f6e
* Note the change to the following line from the above tutorial - python3-openssl
`sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git`

## Install the pyenv virtualenv plugin (Is this necessary?)
* https://github.com/pyenv/pyenv-virtualenv/blob/master/README.md
* https://stackoverflow.com/questions/73566474/unable-to-locate-package-python-openssl

## Install required python version with using pyenv
`pyenv install -l # List available versions of Python to install` \
`pyenv install 3.12.2 # Install Python` \
`pyenv versions # Show versions `

pyenv local 3.12.2 # To use locally

## Create a virtual environment
https://docs.python.org/3/library/venv.html

`python -m venv nameOfEnvironment # Create virtual environment` \
`source nameOfEnvironment/bin/activate # Activate virtual environment` \
`deactivate # Deactivate virtual environment` \

Listing virtual environments isn't that easy although there is a workaround:

https://stackoverflow.com/questions/60973987/is-there-a-way-to-list-all-python-virtual-environments-created-using-the-venv-mo \

`whereis python`

## Create requirements files
Open and IDE and create a requirements directory in the django-website directory
Create prod.txt and dev.txt
Add the following to dev.txt to include everything that is going to be used in prod.txt \
`-r prod.txt` \
At his stage the two environment requirement files will look like this:
* https://github.com/alancoleman/django-web-app-project/commit/9d32aec68f8ab962a7ed4a08c662f56dc0ca93cf#diff-2676271ded3ba0170b6048b4fda0af7d5fcad17157ea8a1f217dfb505d8120a9
* https://github.com/alancoleman/django-web-app-project/commit/9d32aec68f8ab962a7ed4a08c662f56dc0ca93cf#diff-1c90f40415dbd6c8803bc1d2558cb1ce28a4c46ce19832decc7af3550ec0a080

## Use Pip to install dependencies
* pip is a python package manager and is included in with Python versions 3.4 and later
* The following command will install requirements for the project
* To start with, nothing will be installed as there are no requirements \
`pip install -r requirements/dev.txt`


## Install Django
https://www.djangoproject.com/ \
`django-website pip install Django ` \
Add the version name to prod.txt (Django==5.0.3)
### Check that Django is installed
Open a python shell \
`python` \
`>>> import django` \
`>>> # working` \
`>>> print(django.get_version())` \
`5.0.3`

ctrl + c to exit the python shell

## Start project and observer new directory and files in your IDE
`django-admin startproject hackershack_website`

## Start the server
manage.py is an entry point for running commands that will help us run and start the server. \
`python manage.py runserver # start server` \
Once the server has started the http traffic will appear in the server shell. \ 
Quit the server with CONTROL + C.

## Stopping the server in case of hanging
If something goes wrong the server may hang, in which case CONTROL + C will not work.

Show current services by running `ps` in the terminal. Which may output something like the following:

* (DjangoWebsite@3.12.2) ➜  django-website git:(main) ✗ ps                        
*     PID TTY          TIME CMD
* 3872078 pts/5    00:00:00 bash
* 3872956 pts/5    00:00:01 zsh
* 4075605 pts/5    00:00:00 python
* 4083104 pts/5    00:00:01 python
* 4097738 pts/5    00:00:00 ps

Identify the process to kill and do so using the following command:

`kill -9 4075605`

Notice the PID in the command above.

## view the boilerplate site locally
http://localhost:8000/

## Commit the project to Git
At this stage the project should look somthing like this:
https://github.com/alancoleman/django-web-app-project/commit/9d32aec68f8ab962a7ed4a08c662f56dc0ca93cf