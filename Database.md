I used the PostgreSQL relational database management system because it is one of the most popular and powerful open-source tools and because it is highly compatible with Django.

Please find an Entity-Relationship Diagram below (or by following [this link](https://lucid.app/lucidchart/8340e0d9-b1b2-4f0b-b199-d67a6ab45cf0/edit?shared=true&page=0_0#)): 

![ERD](https://user-images.githubusercontent.com/55152414/116894436-54718480-ac32-11eb-825f-b096241c2f50.png) 

Moreover, I collected some remarks on my work around the SE_05 Relational Databases module:

## What I did

* I used the Django ORM all throughout the project because it provides a superb interface between in-memory objects and the database layer.
* I normalized the database to 3rd normal form to remove redundancies, prevent anomalies, and maximize data integrity. On some relations, I would have created composite keys, but Django enforces one-column primary keys. However, this is a technicality, because I was able to impose combined uniqueness constraints (e.g., in the Article2Order relation). Note that my ERD ignores this technicality for the sake of readability.
* Column data types are carefully chosen and constraints are placed where appropriate. For example, I favored CharFields over TextFields and used DecimalFields for representing monetary amounts. One important decision was to use JSONFields for PCB configurations. While this possibly sacrifices a certain degree of data integrity on the database level, it buys a lot of flexibility and practicality. 
* I analyzed database performance with the PostgreSQL `explain` operation (via the Django explain interface), the very useful [django-debug-toolbar](https://django-debug-toolbar.readthedocs.io/en/latest/installation.html) and a library called [django-postgres-metrics](https://github.com/django-postgres-metrics/django-postgres-metrics). The latter adds a Django Admin view exposing various database metrics based on a [talk by Craig Kerstiens](https://www.youtube.com/watch?v=0cLIhoXjgDE) at PyCon Canada 2017. These metrics include cache hits and index usage.
* Based on the analysis, I added indexes on some relations. However, it should be noted that PostgreSQL automatically creates indexes quite generously, such that not much further work was needed. Please find an overview of indexes in the Entity-Relationship Diagram above (all indexed columns are marked with an asterisk).
* Using the library [django-auditlog](https://github.com/jazzband/django-auditlog), I implemented an audit table that automatically logs any creation, deletion, or modification of database objects. The library works with Django signals (a concept related to database triggers).
* For testing purposes, I created a script to populate the development database with dummy data. I used a Faker wrapper for Django, [Factory Boy](https://factoryboy.readthedocs.io/en/stable/reference.html).

## What I did not have time for yet

* I thought about a database backup strategy based on PostgreSQL functionality. I added the third-party library [django-dbbackup](https://github.com/django-dbbackup/django-dbbackup), which allows for a neat Django integration. However, since this is not a priority at the current state of the project, I have not implemented a periodic background task for database backups yet. I plan to do this with a cron job.
* While stress tests are important, I did not prioritize them at this point. Since PCBs in the hobby domain are more of a niche product, I don't expect loads of traffic.  
* Through my query analysis, I found out that it can be quite costly to create an order with lots of basket items. While I don't think this would be a likely case in reality (I would even like to restrict the number of items per order), I considered an optimization of the database schema. Right now, in the event of a new order, each basket item is deleted and the very same item (with the additional price information) is inserted into the Article2Order relation. It might be more efficient to work with a flag and keep the items in the same relation, but I don't like the conceptual messiness of this. Allowing NULL values for the price might lead to loss of data integrity. I will keep this issue in mind and maybe wait for real user data. 
* For users with a long history of created boards or orders, I will add pagination to prevent costly database queries.