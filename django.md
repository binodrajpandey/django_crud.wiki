### Install django
```console
pip install django
python -m django --version
```
### Create a django project
```
django-admin startproject django_project
```
### Run project
```console
python manage.py runserver
```
Now go to `http://127.0.0.1:8000/admin`

If you want to run on different port:
```
python manage.py runserver 8080
```

#### Create app inside project
You can have many app in the project. Lets create `blog` app. Go to the directory where manage.py present.
```console
python manage.py startapp blog
```
See the result
```
$ tree
.
├── blog
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   │   └── __init__.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
├── db.sqlite3
├── django_project
│   ├── __init__.py
│   ├── __pycache__
│   │   ├── __init__.cpython-36.pyc
│   │   ├── settings.cpython-36.pyc
│   │   ├── urls.cpython-36.pyc
│   │   └── wsgi.cpython-36.pyc
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
└── ~
```
Link: https://docs.djangoproject.com/en/3.0/intro/tutorial01/

### Additional commands
```
pip install djangorestframework
python manage.py makemigration
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```
