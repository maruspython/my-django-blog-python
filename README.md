## Getting started

install the requirements:

```sh
$ python -m venv venv
$ source venv/bin/activate
$ python -m pip install -r requirements.txt
```
Then you can navigate into a step folder, run the database migrations, and create a superuser:

```sh
$ python manage.py migrate
$ python manage.py createsuperuser
```

Finally, run the local Django development server:

```sh
$ python manage.py runserver
```

