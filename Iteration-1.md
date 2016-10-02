#Survival
A Navigation App

##Vision Statement
 
####The Problem

Common navigation apps entirely disregard safety when generating routes. For example, a mainstream navigation app like Google Maps might provide the fastest route, albeit through an incredibly dangerous neighborhood. Common navigation apps also don't take into consideration the time of day at which a pedestrian is traveling at, as locations change in safety at different times of day; for example, a location that is perfectly safe at 2 pm may be quite dangerous at 2 am.  

####Our Solution 

Our app aims to keep pedestrians safe while traveling between locations. 

In areas where crime remains a prominent issue, this app will be essential. Specifically, our mission is threefold:

1. Provide the user with a crime density heat map which allows them to visually see safe and unsafe areas.
2. Provide routing services via voice navigation and visual display which take into account past crime data, time of day and preference of safer vs. quicker route.
3. Alert the user when (s)he is in a high crime area. 

##Feature List

####Overview of Features

1. Crime Map
1. Routing Services
1. Voice Navigation
1. Premature Route Termination
1. (E) Safest vs. Quickest Route
1. (E) Map Adjusts to Time of Navigation
1. (E) Notifications When Entering High Crime Zone

(E) denotes extended feature

####Crime Map

* Pedestrian map view will color-code streets in shades of red, yellow, and green to determine which streets are safe to travel on. A green street signifies a street that is safe to walk on, as determined by the application. A red-colored street signifies a street that is a high-crime street while a yellow-colored street signifies a street that is not particularly safe but not particularly dangerous.
* The map will adjust the street colors to the time the pedestrian is using the application. As such, using the app at 2 pm would generate a different crime heat map than using the app at 2 am. 

####Routing Services

* The pedestrian can input their current address or use the iOS ‘Current Location’ feature to find their current location.
* The pedestrian can move the map to view crime heat map of neighboring areas.
* The pedestrian can type a destination and view the route to the destination on a bird's eye map view.
* The pedestrian can select an option to navigate the map, which zooms into the current street and updates as they advance and turn.
* The map will adjust the routing services to the time the pedestrian is using the application. As such, using the app at 2 pm would generate a different route than that of a 2 am search.  

####Voice Navigation

* The pedestrian will have voice prompts and voice navigation which will guide the pedestrian via turn-by-turn navigation. As (s)he follows the map's route, it will narrate the path that needs to be taken. For example, "turn right on North Charles Street in 500 meters".
* The pedestrian will have the option to turn on or off the voice navigation as (s)he prefers, via the 'mute' button in the map view.

####Premature Route Termination
The user will have an X button available throughout Navigation  'Navigation View' that allows them to exit navigation mode (turning off voice & street navigation) 

####Safest vs. Quickest Route

* The user will have an option to determine a safe vs. quick route in the map view. This will be done via a slider the user can use (see below). The quickest route will weigh safety to a lesser degree, providing the fastest route to the user. The safest route will weigh the crime dots far more heavily, with a larger disregard for total time needed to get to a location. Options in the middle will adjust the algorithm accordingly; for example, a user who selects an option that is 3/4 on the right side of the bar will generate a route that is weighted 75% for the quickest route with 25% weight for safety.  

       Safest ___________Middle___________ Quickest

####Notifications When Entering High Crime Zone 

* The pedestrian will get a push notification when (s)he enters a high crime zone. This notification will state, "Warning: Entering a high crime zone area". These notifications will show while the app is running in the background. 

##Actors

Pedestrian - the consumer using the app's features

Administrator - the developer's account to maintain app's functionality 

##UI Sketches

##Domain Model

##Use Cases
###Pedestrian Uses Navigation
0. Pedestrian launches app and views map.
0. App gets pedestrian's current location via GPS data, and projects it into the FROM field as the pedestrian's default choice of origination.
0. Pedestrian can either use 'Current Location' option (described above) or enter in an address. 
0. Pedestrian enters destination address in the TO field.
0. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.
0. App generates suggested route based on pedestrian's input of preference of safety, origination, destination and current time.
0. App displays 'Navigation View' which displays route and starts live voice navigation.
0. App displays estimated arrival time in 'Navigation View'.
0.0. If pedestrian chooses to end navigation before destination, app ends navigation and concurrent feed. The app switches to the map view.
0.0. If pedestrian deviates from the selected route, app generates voice notification and starts immediately recalculating new route from current location, with all other pedestrian's preferences unchanged.
0. When close enough to the selected destination, app generates voice and visual notification on screen to inform the pedestrian and meanwhile generates a pop-up awaiting the pedestrian's feedback of the navigation process.
0. Upon arrival of the destination, app ends navigation and generates voice notification. App stores data into database.

###Pedestrian Views Crime Heat Map
0. Pedestrian launches app and select Crime Heat Map tab.
0. App gets pedestrian's current location via GPS and project it into the LOCATION blank of the Crime Map screen as pedestrian's default choice of location.
0. Pedestrian either confirms the app's default choice of current location or choose to view the crime map at another location.
0. Pedestrian choose preference for crime data to view. Such preference options include radius of view, type of crime, and time of occurrence, supporting accuracy ranging from hour to year.
0. App receives pedestrian's inputs about location, time and distance, and retrieves data with such input from the database.
0. App processes retrieved crime data records and convert them into on-screen graphical representation, comprising of routes and streets accordingly colored.
0. Pedestrian can further choose to display statistical graphs based on selected preference of display. When viewing such graphs, pedestrian can choose to change the parameters set before, including type, radius and time of crime.

###Pedestrian Views Crime List
0. Pedestrian launches app and Crime List tab.
0. App gets pedestrian's current location via GPS and project it into the LOCATION blank of the Crime Map screen as pedestrian's default choice of location.
0. Pedestrian either confirms the app's default choice of current location or choose to view the crime map at another location.
0. Pedestrian choose preference for crime data to view. Such preference options include radius of view, type of crime, and time of occurrence, supporting accuracy ranging from hour to year.
0. App receives pedestrian's inputs about location, time and distance, and retrieves data with such input from the database.
0. App processes retrieved crime data records and arranges them into a listed form before displaying them on screen.
0. Pedestrian can further choose to display statistical graphs based on selected preference of display. When viewing such graphs, pedestrian can choose to change parameters that was set before, including type, radius and time of crime.

###Pedestrian Sets Survival Pal | To be Editted
0. Pedestrian launches app and open General Settings.
0. Pedestrian go to setting item Survival Pal.
0. Pedestrian input information of emergency contact person and save the information. App generates pop-up awaiting pedestrian's choice regarding whether to inform by text the added contact person of the newly-established fellowship.
0. Pedestrian can change settings to allow app send automatic text notifications to Survival Pal under given circumstances, which includes pedestrian getting high urgency Survival Alert notifications.
0. Pedestrian can input more than one Survival Pal, and configure pedestrian's priority of contact among all the individuals.
0. App saves contact information into database.

###Pedestrian Uses Survival Alert
0. Pedestrian launches app and switch to General Settings tab. Pedestrian chooses to turn on the Survival Alert option.
0. App get pedestrian's current location via GPS as the default value for the LOCATION blank of the SurvivalAlert Map UI.
0. Pedestrian either confirms default location so that the app applies to monitor crime alerts nearby or enters another location to monitor.
0. Pedestrian configures settings, which all have preset values. Setting options about crimes to alert include types of crime, radius of alert, recentness of crime record. Aside from these general display settings, pedestrian can also change Alert settings.  
0. App processes pedestrian's input and configurations, and generates display of Crime Map.
0. App starts to trace pedestrian's movement and retrieves refreshed crime data records based on use's changing realtime location.
0. Pedestrian can choose to turn on/off background Survival Alert notifications, change Alert ringtones etc. 
0. Pedestrian can use app's default settings regarding the rules of notification generation.
0. For advanced pedestrians, they can also configure Alert notification rules so that the app only generates background notification when the records that matches pedestrian's radius, recentness and type settings exceeds a certain amount. Pedestrian can further set different values for different alert urgencies. For example, when count of crime records retrieved exceeds a lower value, the app only generates on-screen background notifications. But when count of crime records found exceeds a higher and thus more urgent value, the app generates background notification with alarm ringtone. While doing so, the app also generates a red button on-screen which can issue a phone call with one click to the top priority Survival Pal, who might meanwhile be getting a text notification depending on the app pedestrian's Survival Pal settings.
0. When the count of alerts is between the lower urgency value and higher urgency value, Pedestrian can also choose to change the Survival Alert notification rules so that the app generates Alerts based on frequency or time periods. Pedestrian gets periodical on-screen notifications based on pedestrian's preference when the app is running at background.

###Pedestrian Evaluate Crime Data
0. 

###Pedestrian Shares Navigation Route
0. Pedestrian launches app or goes to website.
0. Pedestrian inputs origination and destination.
0. Pedestrian chooses route and selects share.
0. App or website generates QR code or web link.
0. Pedestrian scans the QR code or sends the link through messaging.

##Architecture

##Miscellaneous Notes
Our prototype app name is 'Survival'. We give credit to Scott Smith for the idea.