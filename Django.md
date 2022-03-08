Django is a web application framework for Python.

### Keypoints
* Endpoints in the application are managed in _urls.py_ files.
* We can define our views in _views.py_ files.
* General settings for the whole application (including database connection) are in _settings.py_ file.
* PostgreSQL connection from Python apps require a driver named _psycopg2, which can be installed like this: 
`python3 -m pip install psycopg2-binary`
* PostgreSQL connection properties should be set according to this: [Django PostgreSQL Notes](https://docs.djangoproject.com/en/4.0/ref/databases/#postgresql-notes)
    * Create _.pg_service.conf_ file in _~_ directory.
    * Create _.pgpass_ file in project root directory.
    * Migrate database with this command: `python3 manage.py migrate`
* 