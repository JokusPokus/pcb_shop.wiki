
## Create postgres13 DEV Database:
 1. install postgres13.
 2. open postgres in terminal and run
```sql
CREATE USER web_app WITH PASSWORD '123456';
CREATE DATABASE pcb_shop_dev;
GRANT CONNECT ON DATABASE pcb_shop_dev TO web_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO web_app;
```


## Setup DEV Environment:
 1. create `pcb_shop/pcb_shop/settings/dev.py` and add:
```yaml
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'pcb_shop_dev',
        'USER': 'web_app',
        'PASSWORD': '123456',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```
 2. point Django to the correct settings file with:

(Linux / iOS)
```bash
export DJANGO_SETTINGS_MODULE=pcb_shop.settings.dev
```

(Windows)
```bash
set DJANGO_SETTINGS_MODULE=pcb_shop.settings.dev
```

 3. make migrations with 
```bash 
python manage.py makemigrations 
```

 4. migrate with 
```bash 
python manage.py migrate 
```

5. (Optional:) Populate database with dummy data
```bash
python manage.py populate_db
```

## Run Server:
```bash 
python manage.py runserver 
```

## Allow Django to create Test Database:
1. Open postgres in terminal and run:
```bash 
ALTER USER web_app CREATEDB;
```
