Flask is a web framework, it’s a Python module that lets you develop web applications easily. It’s has a small and easy-to-extend core: it’s a microframework that doesn’t include an ORM (Object Relational Manager) or such features.

It does have many cool features like URL routing, a template engine. It is a WSGI web app framework.

# Terminal commands

| mac          | windows   | description|
|--------------|-----------|------------|
| ls           |   dir     | Command to list files |
| pwd          | echo %cd% | path of current dir|
|export FLASK_APP=hello| set FLASK_APP=hello| setting envirinment variable|

# PipEnv
Pipenv automatically creates and manages a virtualenv for your projects, as well as adds/removes packages from your Pipfile as you install/uninstall packages. It also generates a project Pipfile.lock, which is used to produce deterministic builds.

### To install
``` cmd
pip3 install pipenv
```
### create directory and run,
``` cmd
pipenv install
```
this will create two files
#### 1. Pipfile
The Pipfile file is intended to specify packages requirements for your Python application or library, both to development and execution. You can install a package by simply using.
```cmd
 pipenv install flask
```
and it will be added as a dependency for deployment and execution or by using ...
```cmd
 pipenv install --dev pytest
```
and to uninstall package
```cmd
 pipenv uninstall <package>
```
#### 2. Pipfile.lock
The Pipfile.lock is intended to specify, based on the packages present in Pipfile, which specific version of those should be used, avoiding the risks of automatically upgrading packages that depend upon each other and breaking your project dependency tree.
* You can lock your currently installed packages using.
```cmd
pipenv lock
```

### To launch virtual Env
```cmd
pipenv shell
```
* to exit
```cmd
exit
```
### Setting Env Variable
* by default FLASK_APP =app
```cmd
set FLASK_APP=urlshort
set FLASK_DEBUG=1
```
* FLASK_DEBUG: runs the server in debug mode. live changes reflect on the site.
* FLASK_APP : setting app name to urlshort(python file)
### Run app
```cmd
flask run
```
# .env : For Env variable
This file will be loaded automatically with **pipenv shell** or **pipenv run** your_command and the environment variables will be available.
```txt
FLASK_APP=urlshort
FLASK_DEBUG=1
```
* no need to set env every time, it gets automatically loaded on **pipenv shell**


