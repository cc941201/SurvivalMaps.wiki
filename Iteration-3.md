###Summary of Progress 

In this iteration, on the backend side, the backend sets up server, creates database, pulls linkIDs from the database, and sets up an endpoint that allows the front end to get the linkIDs we want to avoid (crime spots). For these elements, we have corresponding tests. Additionally, we have built the routing services portion, allowing a user to enter 2 locations and determine the default route. On the front end side, we have allowed the user to view the map and route after inputting data in. Lastly, we've added full build automation. 

###Iteration Plan 

We hope to accomplish the following portions for iterations 4-6 respectively
####For iteration 4
* Ensure full test coverage, including compatibility for phone and server
* Set up fully functional Travis test harness
* Decide building process and deploying method, setup clean build method
* Hash out details of algorithm and pull in data into algorithm
* Setup consensus Github workflow practices 
* Render crime map based on algorithm
* Generate routes based on safest, middle, and quickest route
* Finish setting up endpoints

####Iteration 5
* Setup and allow use of navigation frontend and backend
* Setup and allow use of premature Route Termination
* Allow for fuzzy user input, where app determines location/address from a generic name "E.g. Baltimore Airport"
* Map adjusts to time of navigation, altering algorithm accordingly 
* Notifications when entering high crime zone based on current location services 
* Drop pin to select location 

####Iteration 6
* Fix and finalize any remaining bugs 
* Finalize code documentation
