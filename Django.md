Django is a web application framework for Python.

### Keypoints
* Endpoints in the application are managed in _urls.py_ files.
* We can define our views in _views.py_ files.
* General settings for the whole application (including database connection) are in _settings.py_ file. **TIME_ZONE** setting seems to be critical for a fairly amount of places in Django including view testing, so don't forget to set that correctly.
* PostgreSQL connection from Python apps require a driver named _psycopg2, which can be installed like this: 
`python3 -m pip install psycopg2-binary`
* PostgreSQL connection properties should be set according to this: [Django PostgreSQL Notes](https://docs.djangoproject.com/en/4.0/ref/databases/#postgresql-notes)
    * Create _.pg_service.conf_ file in _~_ directory.
    * Create _.pgpass_ file in project root directory. **Caveat:** Add lines also for postgres and test_{applicationDbName} for automated testing to work.
    * Migrate database with this command: `python3 manage.py migrate`
* A Django project consists of applications, and we can create a new application by: `python manage.py startapp {applicationName}`
* DB models are defined in _models.py_ file.
* We need to add applications inside the _settings.py_ file by its AppConfig namespace and name.
* After creating some models, migration file can be created by `python3 manage.py makemigrations polls` command.
* Migration script can be seen with this: `python3 manage.py sqlmigrate polls 0001`
* It may be useful sometime to check for issues with `python3 manage.py check`.

### DB Model Development Flow
1. Modify _models.py_ file.
2. Create migrations: `python3 manage.py makemigrations {applicationName} -n {migrationName}`
3. Run migrations: `python3 manage.py migrate`

### Admin Site
Django provides an admin site application to modify database entities. It requires a super user. It can be created with the command below.

```bash
python3 manage.py createsuperuser
```

Afterwards, it can be accessed by `/admin/` path while the server is running.

Models desired to be edited in admin site must be registered in the _admin.py_ file in the corresponding application like this:

```python
admin.site.register(Type)
```

### Views
* Using templates for views is a much better idea. Templates reside in _templates_ folder.

* It is a nice idea to use `url` template helper to generate hyperlinks. Don't forget to add an `app_name` to _urls.py_ file and use it in templates. This is called "Namespacing URL Names".

* It is a good idea to use class-based generic views from the beginning of a project. Generic views allows us to remove redundant code in views especially for list and detail views.

### Testing
* Tests for an application can be run by: `python3 manage.py test {applicationName}`

* _tests.py_ file can be huge even for a medium-sized project. Hence, it is a good idea to split tests into multiple files by creating a _tests_ directory and put tests into files such as _test_models.py_ and _test_views.py_. After that, tests can be run by: `python3 manage.py test {applicationName}/tests` (the last part is practically the relative path to the current working directory.)

### Static Files
* Static files goes into _static_ directory.

* Namespacing static files would be a good idea (to avoid name collisions when referencing).

