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

# File Structure
```cmd

├───static            <--- for static data like css,js,files,icon,image
│   ├───bootstrap
│   │   ├───css
│   │   └───js
│   ├───css
│   ├───files
│   ├───icon
│   └───image
└───templates         <------ contains web pages HTML (default place for program)
|___urlshort.py      <------- app
```

# Route
**@app.route('/')** decorator binds a URL to the function beneath it. For example:
```python
@app.route('/')
def home():
    return 'Hello, Flask!'
```
# Render Template
```python
@app.route('/') #  home page
def home():
    return render_template("home.html",name="MOHIT) # return HTML page and name passed to HTML page for processing using jinja
```
# Jinja
Jinja is a fast, expressive, extensible templating engine. Special placeholders in the template allow writing code similar to Python syntax.
* home.html
```HTML
<h1> hello {{name}} !! </h1>
```
### flash
```python
from flask render_template,url_for
# send message to next page for printing Alters
flash(f'{request.form['code']} short name has already been taken, please select another name!!')
return redirect(url_for('home'))
```
```jinja
<!-- jinja to iterate through all messages -->
{% for message in get_flashed_messages() %}
<div class="alert message">
  {{ message }}
  <button type="button" class="close" data-dismiss="alert" aria-label="Close">
  <span style="margin-right:0px;" class="closebtn" aria-hidden="true" onclick="this.parentElement.parentElement.style.display='none';">&times;</span>
  </button>
</div>
{% endfor %}
```
# Adding requests to function

```python
from flask import render_template,redirect, url_for
@app.route('/your-url',methods=['POST','GET']) #  about page
def your_url():
    if request.method =='POST':
        #do something
    else:
        # blocking get access, redirected to home
        return redirect(url_for('home'))
```
* do something
```python
return render_template("your_url.html",code=request.form['code'],site_prefix=ip) # reteriving data from post request
return render_template("your_url.html",code=request.args['code']) # reteriving data from get request
```
# creating link for files from static
```python
# static : icon, css, logo, used to store userfiles
return redirect(url_for('static',filename='files/'+file_name.ext)) # return files
```
# Redirect to the link
```python
return redirect(url)
```
# getting data from link
```python
@app.route('/<string:code>') #  home page
def redirect_to_url(code):
    if cond:
        # do something
    return abort(404) # raise error
```
# handle error
```python
@app.errorhandler(404)
def page_not_found(error):
    return render_template('page_not_found.html'),404
```
# Session
```python
from flask import render_template, request, redirect, url_for,flash
```python
session[ip+request.form['code']] = True

@app.route('/') #  home page
def home():
    return render_template("home.html",codes=session.keys()) # sends list of keys
```

```jinja
  {% for code in codes %}
  <a href="{{ url_for('redirect_to_url',code=code) }}" style="color:white;">
  <li>{{code}}</li>
  </a>
  {% endfor %}
```

