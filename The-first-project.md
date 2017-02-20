### Start project
In the virtualenv, enters
```
django-admin startproject mysite .
```
Note the period as the end need to be included. 
### settings.py
* change timezone
* `STATIC_ROOT`added to the bottom
* ALLOWED_HOSTS filled
### Set up a database
Database setting is already included in settings.py. Type the code in directory to create
```
python manage.py migrate
```
### Starting the web server
```
python manage.py runserver
```
To stop, press CTRL+C





