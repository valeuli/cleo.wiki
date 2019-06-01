In order to configure this project for development, you should follow the next steps:

1. Install the basic requirements:
```bash
sudo apt-get install python-pip python3-pip virtualenv python3-virtualenv postgresql libpq-dev
```

2. Create an empty database in your PostgreSQL.

3. Clone the source code and go into it:
```bash
git clone https://github.com/valeuli/cleo.git
cd cleo
```

4. Create and activate a virtual environment:
```bash
virtualenv --python=python3 .venv
source .venv/bin/activate
```

5. Install the project requirements:
```bash
pip install -r requirements.txt
```

6. Export the environment variables:
```bash
export CLEO_DB_NAME="the_name_that_you_assigned_to_your_database"
export CLEO_DB_USERNAME="your PostgreSQL username"
export CLEO_DB_PASSWORD="your PostgreSQL password"
export CLEO_DB_HOST="localhost"
export CLEO_DB_PORT="5432"
```

7. Migrate the database:
```bash
python manage.py migrate
```

8. Create a superuser:
```bash
python manage.py createsuperuser
```

9. Run the project
```bash
python manage.py runserver
```