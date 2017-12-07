First off: [read the documentation](https://docs.djangoproject.com/en/stable). The django documentation is amazing, and this is only a very brief overview on the basics of basics. We currently support Django 1.8-1.11 on Python 2.7/3.4+.

## Loading a page
1. When started, django reads the urlpatterns in `lnldb/urls.py`.
2. This references the 'urls.py' files in each directory (for more concise lists of urls), and builds one massive list from it.
3. This list maps regular expressions to a *view function*, which is just a function in 'views.py' which takes a request and returns a response (there are class-based views too).
4. These urls can later be used to generate links using the 'reverse' function or 'url' template function. These are of the form 'appname:viewname'.

## Models and migrations
 - SQL data in django is stored in models and accessed without actually writing any SQL. These live in the models.py in each folder.
 - Do queries via the objects member (eg. ModelName.objects.filter(some_field="bar")). You can also traverse across foreign keys (some_fk__remote_field) or apply some criteria (eg. iequals) with a double underscore (dunderscore). 
 - Models need to be created in the database and updated after you change the layout of its fields using migrations*. These are powerful enough allow you to convert data in any schema over the history of the project to any other schema (usually the most recent one). Generate them with `python manage.py makemigrations` and run with `python manage.py migrate`.
 - Django crosses foreign key boundaries lazily, so to reduce the total number of SQL queries, use the .select_related and .prefetch_related methods to eager-load foreign-key and many-to-many relations. Django-debug-toolbar is supremely useful here. 
 