## Django Backend

The backend is built with the Python framework Django (version 3.1.6). The Django project (to be found in the `src` directory) contains a project folder (`pcb_shop`) with general settings and URL management files, as well as several Django applications:

* `user`

The user app handles the user management - including account information and addresses - through models and API views.

* `article`

This app contains all models related to PCB boards and (potentially in the future) other articles. It defines API views for creating and listing boards, as well as requesting the currently offered board options (e.g., dimensions, number of designs, quantity,...). The validators module contains functionality to validate that offered board options are in sync with external shops (like jlcpcb.com) and that new boards adhere to the currently offered board options.

* `price`

Contains a calculate_board_price module to get the current price of a given board configuration. This is important due to potentially very dynamic prices offered by the external shops.

* `order`

Contains models for orders and the related resources (like shipping provider, shipping method, order state,...), as well as API views to list and create orders.

* `payment`

Takes care of payment processes associated with a certain order.

* `scraper`

Contains functionality to scrape currently offered board options from an external shop (like jlcpcb.com).

* `core`

Contains custom management commands, such as a command to populate the database with fake data.

## RESTful API

The RESTful API is implemented with [Django REST Framework](https://www.django-rest-framework.org/), a popular library to reduce boilerplate. An API documentation based on SwaggerUI and the OpenAPI 2.0 specification can be obtained by setting up a dev environment (--> Create Dev Environment) and going to `http://127.0.0.1:8000/swagger/`.

The API views are defined in the Django app responsible for the respective concern. Each app's views can be found in its `view.py` module. All serializers are stored in the respective app's `serializers.py` module.

(As a "historical" side-note, [this Miro board](https://miro.com/app/board/o9J_lUdzNGQ=/) shows how we originally conceptualized the API.)

## React.JS Frontend

The frontend is not yet implemented. For now, Django REST Framework provides a minimalistic UI for the different API routes.