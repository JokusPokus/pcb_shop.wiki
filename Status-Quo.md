This project is not ready to go live yet. I managed to implement much of the functionality needed for the backend and REST API, but there is still a lot to do. Here, I would like to list some of the things that need more work.

* I implemented a basic scraper (in the `scraper` app), but it is not fully functional yet, and - most importantly - it is not hooked to the database for continuous upgrades of the `ExternalBoardOptions` relation. This will require much more work.
* I designed the database to be flexible for adaptations. Namely, I implemented boards not as a stand-alone model, but in a multi-table inheritance relation with the `Article` model. This allows me to expand the shop by non-board articles in the future. However, this flexibility is not entirely reflected in the API and business logic yet.
* The price calculator in the `price` app is a dummy class for now. I provided an interface for the API views to work with, but the actual calculation will involve an external validation mechanism w.r.t. to our partner shops. 
* Security has not been my main concern so far. This will be another exciting topic for next semester :-)
* Token-based third-party authentication is not implemented yet.
* The `payment` app contains some models but no API integration yet. I haven't implemented a payment process, which is yet another topic of its own. 
* The gerber viewer and processor aren't implemented yet.  
* I simply didn't have time to test the app well. I assume that there will be some minor problems and inconsistencies which I will resolve soon. 