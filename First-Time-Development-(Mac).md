# Install Needed Dev Tools

## Python 3 Installation

In your terminal, check the version of Python running on your machine:

```
python3 -V
```

If you are **_not_** on a version of Python that is 3 or greater, then you'd have to install Python3 on your machine. Run the following command from terminal:
  
```
brew install python3
```

## pipenv Installation

To manage our dependencies and virtual environments, we use [pipenv](https://pipenv.readthedocs.io/) so make sure you have it installed with:
```
pipenv --version
```

If not:

```
brew install pipenv
```

## Make Sure PostgreSQL is Running

If postgresql is not installed run:

```
brew install postgres
```

Ensure Postgres is running on your computer type:

```
brew services list
```

Postgres will only work if you see a service with a `Name` of postgresql and `Status` say `started` in green. If it is yellow, try running `brew services restart postgresql`.

# First Time Install

## Clone Repo
First things first, clone down the repo:
```
git clone git@github.com:My-Power-STN39M-Hopefully/django-good-egg-backend.git
```
Then `cd` into the newly created repo:
```
cd django-good-egg-backend
```

## Create Local PostgreSQL DB 

Assuming Postgres is running [see here if not](https://github.com/My-Power-STN39M-Hopefully/django-good-egg-backend/wiki/First-Time-Development-(Mac)#make-sure-postgresql-is-running), run the following command:

```
psql -U postgres -f settings.sql
```

This will create a good_egg database and superuser with a password of 'password'. This script should **only** be ran locally. 

## Create local .env file

In your **good_egg_django** folder add a file called: `.env`, first run this in your project root:

```
touch ./good_egg_django/.env
```

## Add `.env` Params

Add this to the new file you just created, this data will not be saved to GitHub:

```
DEBUG=True
SUPER_USER_PASSWORD=password
DATABASE_LOCATION=localhost
IS_PRODUCTION=False
LOCALHOST_URL=http://localhost:3000
PRODUCTION_URL=http://good-egg-reports.com
DEVELOPMENT_URL=http://dev.good-egg-reports.com
LOCALHOST_URL_HTTPS=https://localhost:3000
PRODUCTION_URL_HTTPS=https://good-egg-reports.com
DEVELOPMENT_URL_HTTPS=https://dev.good-egg-reports.com
DATABASE_NAME=good_egg
SUPER_USER_NAME=good_egg_super_user
DATABASE_PORT=5432
```
## Add your SECRET_KEY

Get a Django SECRET_KEY by going to: https://djecrety.ir/

Add it to your `.env` file:

```
SECRET_KEY=[your_generated_key]
```
## Add Super User

In order to access your database you will need a root superuser run, first run any database migrations:
```
python3 manage.py migrate

python3 manage.py createsuperuser
```
Enter prompts for username, email and password, then you will be able to go to [local api login](http://localhost:8000/api-authlogin/) and you will be able to add models to your database for testing.

# Running Good Egg Backend

## Start Virtual Environment

Activate our virtual environment to ensure every subsequent command will use the good egg virtual environment using [pipenv](https://github.com/My-Power-STN39M-Hopefully/django-good-egg-backend/wiki/First-Time-Development-(Mac)#pipenv-installation):

```
pipenv shell
```

## Ensure Database is Up to Date

Use [Python3](https://github.com/My-Power-STN39M-Hopefully/django-good-egg-backend/wiki/First-Time-Development-(Mac)#python-3-installation) to make sure your database is connected and updated run this:

```
python3 manage.py migrate
```

This will update your local database with the current db models.

## Start localhost

Now, in the terminal start the Django server by running:

```
python3 manage.py runserver
```

## Use Good Egg Backend :)

Finally, navigate to http://localhost:8000. You should see Good Egg landing page. 