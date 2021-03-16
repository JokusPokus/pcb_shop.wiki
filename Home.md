Welcome to the pcb_shop wiki!

## API 
[URI naming guidelines](https://restfulapi.net/resource-naming/)

[Django-REST-Framework](https://www.django-rest-framework.org/)

## External ressources:
[Miro API Overview](https://miro.com/app/board/o9J_lUdzNGQ=/)
  
[Database ERD](https://lucid.app/lucidchart/8340e0d9-b1b2-4f0b-b199-d67a6ab45cf0/edit?shared=true&page=0_0#)



## Create postgres13 DEV Database:
 1. install postgres13.
 2. open postgres in terminal and run
```sql
CREATE USER web_app WITH PASSWORD '123456';
CREATE DATABASE pcb_shop_dev;
```
 3. done

## Setup DEV Environment:
 1. add dev settings in `pcb_shop/pcb_shop/settings/dev.py`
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
 2. export settings with 
```bash
export DJANGO_SETTINGS_MODULE=pcb_shop.settings.dev
```
 3. make migrations with 
```bash 
python manage.py makemigrations 
```
 4. migrate with 
```bash 
python manage.py migrate 
```
