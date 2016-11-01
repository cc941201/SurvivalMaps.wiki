##Summary of Progress

In this iteration, on the backend side, the backend sets up server, creates database, pulls linkIDs from the database, and sets up an endpoint that allows the front end to get the linkIDs we want to avoid (crime spots). For these elements, we have corresponding tests. Additionally, we have built the routing services portion, allowing a user to enter 2 locations and determine the default route. On the front end side, we have allowed the user to view the map and route after inputting data in, and we added preliminary integration test with our server. Lastly, we've added full build automation, and succeeded running it on Travis-CI.

##Changes to Iteration 2
###Interaction Description
####Retrive LinkIDs to Avoid
* GET: `/v1/avoidLinkIds`
* Parameter:
  * `fromLat: <Double>` latitude of origination
  * `toLat: <Double>` latitude of destination
  * `fromLng: <Double>` longitude of origination
  * `toLng: <Double>` longitude of destination
  * `timeOfDay: <Int>` accurate to the hour 0~23
* Success Response:
  * `red: <Array of Ints>` linkIds of the most dangerous roads
  * `yellow: <Array of Ints>` linkIds of less dangerous roads
* Failure:
  * `403` (Distance too long)
  * `404` (Unsupported location)

####Display Heat Map
* GET: `/v1/heatmap`
* Parameter:
  * `lat: <Double>` latitude
  * `lng: <Double>` longitude
  * `zoom: <Int>` zoom level
* Success Response:
  * transparent png overlay
* Failure:
  * `404` (Unsupported location)

####Get Crime List
* GET: `/v1/crimes`
* Parameter:
  * `fromLat: <Double>` latitude of origination
  * `toLat: <Double>` latitude of destination
  * `fromLng: <Double>` longitude of origination
  * `toLng: <Double>` longitude of destination
  * `(optional) timeOfDay: <Int>` accurate to the hour 0~23
  * `(optional) fromDate: <Int>` timestamp of range start
  * `(optional) toDate: <Int>` timestamp of range end
  * `(optional) types: <Comma separated Strings>` crime types
* Success Response:
  * `<Array of crimes>`
    * `date: <Int>` timestamp
    * `addr: <String>` address
    * `lat: <Double>` latitude
    * `lng: <Double>` longitude
    * `type: <String>` crime type
* Failure:
  * `404` (Unsupported location)

##Iteration Plan

We hope to accomplish the following portions for iterations 4-6 respectively
###For iteration 4
* Ensure full test coverage, including compatibility for phone and server
* Set up fully functional Travis test harness
* Decide building process and deploying method, setup clean build method
* Hash out details of algorithm and pull in data into algorithm
* Setup consensus Github workflow practices
* Render crime map based on algorithm
* Generate routes based on safest, middle, and quickest route
* Finish setting up endpoints

###Iteration 5
* Setup and allow use of navigation frontend and backend
* Setup and allow use of premature Route Termination
* Allow for fuzzy user input, where app determines location/address from a generic name "E.g. Baltimore Airport"
* Map adjusts to time of navigation, altering algorithm accordingly
* Notifications when entering high crime zone based on current location services
* Drop pin to select location

###Iteration 6
* Fix and finalize any remaining bugs
* Finalize code documentation
