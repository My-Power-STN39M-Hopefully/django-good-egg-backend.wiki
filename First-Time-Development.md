# How to setup your Django Application & Virtual Environment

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

Activate our virtual environment to ensure every subsequent command will use the virtual environment we created. Run the following command from the project root:

  ```
   pipenv shell
  ```

## Create Local PostgreSQL DB

Next, create your local database using PostgreSql 

- To ensure Postgres is running on your computer, **on macOS** type:

   ```bash
   brew services list
   ```

- To ensure Postgres is running on your computer, **on Linux** type:

   ```bash
   service postgresql status
   ```

(_macOS_) Postgres will only work if you see a service with a `Name` of postgresql and `Status` say `started` in green. If it is yellow, try running `brew services restart postgresql`. 


  Once Postgres is running, then run the following command from the root directory:

  ```
  $ psql -U postgres -f settings.sql
  ```

## Create local .env file

Create you .env file
   In your **good_egg_django** folder add a file called: `.env`, inside add this:

```
SUPER_USER_PASSWORD=password
DATABASE_LOCATION=localhost
```
### NOT IN YOUR PROJECT ROOT! It will not work! 
```
/your_good_egg_project_root/good_egg_django/.env
```

## Ensure Database is Up to Date

Run database migrations
Make sure your database is connected and updated run this:

   ```
   python3 manage.py migrate
   ```
## Start localhost

Now, in the terminal start the Django server by running:

  ```
  python3 manage.py runserver
  ```
## Use Good Egg Backend

Finally, navigate to http://localhost:8000. You should see Good Egg landing page 