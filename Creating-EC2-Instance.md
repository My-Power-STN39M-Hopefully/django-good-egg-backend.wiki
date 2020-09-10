## Good-Egg-Backend was created with AWS EC2 (Free tier) using Ubuntu 18.04 LTS AMI Machine Image and t2.micro instance type.  

* After Creating key pair for instance you ssh into the .pem file (Amazon Server)
* Once inside the linux instance update and upgrade the instance to make sure everything is up to date:

`sudo apt-get update && sudo apt-get upgrade -y` 

* Clone the backend repo into the linux instance

* Install python3 virtual environment to run a Django server:

`sudo apt-get install python3-venv` or `pip3 install pipenv`

* Once server is installed run the virtual enviroment:

`source <django_project>/bin/activate` or `pipenv shell`

### Now you are running a virtual environment of your backend

* Using Pip3 install the requirements (django, gunicorn, psycopg2-binary, django-environ, djangorestframework, djangorestframework-simplejwt, django-phonenumber-field[phonenumbers]) using:

`pip3 install <module>`

* Install the other requirement using apt (nginx, supervisor):

`sudo apt-get install <module>`

### Change environmental varivables!

### Add database to settings.py

### Once all requirements are met restart Nginx:

`sudo service nginx restart`

Making the small changes to conf files is detailed in [this walkthrough](https://dev.to/statst/how-i-deployed-django-backend-on-aws-5fng)

### Migrate before restarting NGINX!