There are three ways to create a development environment:

1. [Clone GitHub repo and set up the database server & connection manually](#manual-setup)
2. [Clone GitHub repo and build Docker container from source code](#docker-from-source-code)
3. [Copy docker-compose file and pull project image from DockerHub](#docker-from-dockerhub-image)

Here are detailed instructions for each method:

## Manual Setup

### Clone the repository
 1. Create and navigate to a project folder on your local machine (e.g., `pcb_project`) and clone the repository:
```bash
git clone https://github.com/JokusPokus/pcb_shop.git
cd pcb_shop
```

### Create virtual environment
 1. In the terminal, run:
```bash
virtualenv venv
```

 2. Activate the virtual environment like this:

(Linux / iOS)
```bash
source venv/bin/activate
```

(Windows)
```bash
venv/Scripts/activate
```

### Install required dependencies
 1. In the terminal, run:
```bash
pip install -r requirements.txt
```

### Create postgres13 DEV Database:
 1. Install [postgres13](https://www.postgresql.org/download/).
 2. Open psql (the terminal-based postgres frontend), and run:
```sql
CREATE USER web_app WITH PASSWORD 'your_password';
CREATE DATABASE pcb_shop_dev;
GRANT CONNECT ON DATABASE pcb_shop_dev TO web_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO web_app;

/* If you'd like to run tests, give the user the permission to create a test database */
ALTER USER web_app CREATEDB;
```

### Setup DEV Environment
 1. Go to `src/pcb_shop/settings/dev.py` and change the DATABASES variable to:
```yaml
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'pcb_shop_dev',
        'USER': 'web_app',
        'PASSWORD': 'your_password',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```
 2. point Django to the correct settings file by running the following command in the terminal:

(Linux / iOS)
```bash
export DJANGO_SETTINGS_MODULE=pcb_shop.settings.dev
```

(Windows)
```bash
set DJANGO_SETTINGS_MODULE=pcb_shop.settings.dev
```

 3. Migrate the database with: 
```bash 
python src/manage.py migrate 
```

 4. Populate database with dummy data:
```bash
python src/manage.py populate_db
```

 5. Run Server:
```bash 
python src/manage.py runserver 
```

## Docker from source code

### Clone the repository
 1. Create and navigate to a project folder on your local machine (e.g., `pcb_project`) and clone the repository:
```bash
git clone https://github.com/JokusPokus/pcb_shop.git
cd pcb_shop
```

### Set up Docker containers
1. Download and install [Docker](https://www.docker.com/get-started).
2. In the terminal, make sure the pcb_shop project folder is your current directory and run:
```bash
docker-compose up
```
This might take several minutes. In the end, the webserver should be running on http://127.0.0.1:8000/ - but the database is not migrated yet.

### Migrate and populate the database
 1. In an independent process, migrate the database with: 
```bash 
docker-compose run web python src/manage.py migrate 
```

2. Populate database with dummy data:
```bash
docker-compose run web python src/manage.py populate_db
```

## Docker from DockerHub image

### Create docker-compose file
 1. Download and install [Docker](https://www.docker.com/get-started).
 2. Create and navigate to a project folder on your local machine (e.g., `pcb_project`) and create the file `docker-compose.yml` with the following content:

```yml
version: "3.9"

services:
  db:
    image: postgres
    volumes:
      - ./data/db:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
  web:
    environment:
      - DJANGO_SETTINGS_MODULE=pcb_shop.settings.dev
    image: jokuspokus/pcb_shop
    command: python src/manage.py runserver 0.0.0.0:8000
    ports:
      - "8000:8000"
    depends_on:
      - db
```
3. Create the Docker containers on your machine:
```bash
docker-compose up
``` 

This might take several minutes. In the end, the webserver should be running on http://127.0.0.1:8000/ - but the database is not migrated yet.

### Migrate and populate the database
 1. In an independent process, migrate the database with: 
```bash 
docker-compose run web python src/manage.py migrate 
```

2. Populate database with dummy data:
```bash
docker-compose run web python src/manage.py populate_db
```
