#Survival
A Navigation App

##Vision Statement
 
####The Problem

Common navigation apps entirely disregard safety when generating routes. For example, a mainstream navigation app like Google Maps might provide the fastest route, albeit through an incredibly dangerous neighborhood. Common navigation apps also don't take into consideration the time of day at which a pedestrian is traveling at, as locations change in safety at different times of day; for example, a location that is perfectly safe at 2 pm may be quite dangerous at 2 am.  

####Our Solution 

Our app aims to keep pedestrians safe while traveling between locations. 

In areas where crime remains a prominent issue, this app will be essential. Specifically, our mission is threefold:

1. Provide the user with a crime density heat map which allows them to visually see safe and unsafe areas.
2. Provide routing services via voice navigation and visual display which take into account past crime data, time of travel and preference of safer vs. quicker route.
3. Alert the user when (s)he is in a high crime area. 

##Feature List

####Overview of Features

1. Crime Density Heat Map
1. Routing Services
1. Voice navigation
1. (E) Safest vs. Quickest Route
1. (E) Map Adjusts to Time of Navigation
1. (E) Notifications When Entering High Crime Zone

(E) denotes extended feature

####Crime Density Heat Map

* The pedestrian shall have a map view and be able to view a given area with an overlay of crime density in each area. 
* Pedestrian map view will depict crime events depicted by dots.
* Pedestrian map view will color-code map in shades of red and green for high crime density area.
* The shades of green and red on the pedestrian map view will represent the density of crime: darker shades of red signify presence of crime in high density, lighter shades of red signify  presence of crime in low density. Lighter shades of green signify low crime density while darker shades of green signify very safe - low or non-existent crime areas. 
* The map will adjust the crime density heat map to the time the user is using the application. As such, using the app at 2 pm would generate a different crime heat map than using the app at 2 am. 

####Routing Services

* The pedestrian can input their current address or use the iOS ‘Current Location’ feature to find their current location.
* The pedestrian can move the map to view crime heat map of neighboring areas.
* The pedestrian can type a destination and view the route to the destination on a bird's eye map view.
* The pedestrian can select an option to navigate the map, which zooms into the current street and updates as they advance and turn.
* The map will adjust the routing services to the time the user is using the application. As such, using the app at 2 pm would generate a different route than that of a 2 am search.  

####Voice Navigation

* The pedestrian will have voice prompts and voice navigation which will guide the pedestrian via turn-by-turn navigation. As (s)he follows the map's route, it will narrate the path that needs to be taken. For example, "turn right on North Charles Street in 500 meters"
* The user will have the option to turn on or off the voice navigation as (s)he prefers, accessible in the settings view. 

####Safest vs. Quickest Route

* The user will have a settings option to determine a safe vs. quick route. This will be done via a slider the user can use (see below). The quickest route will weigh safety to a lesser degree, providing the fastest route to the user, disregarding safety. The safest route will weigh the crime dots far more heavily, with a larger disregard for total time needed to get to a location. Options in the middle will adjust the algorithm to provide the experience requested; for example, a user who selects an option that is 3/4 on the right side of the bar will generate a route that is weighted 75% for the quickest route with 25% weight for safety.  

       Safest ___________[]___________ Quickest

####Notifications When Entering High Crime Zone 

* The pedestrian will get a notification when (s)he enters a high crime zone. This notification will state, "Warning: entering a high crime zone area".

##Actors

Pedestrian - the consumer using the app's features

Administrator - the developer's account to maintain app's functionality 

##UI Sketches

##Domain Model

##Use Cases
###User Uses Navigation
0. User launches app and switch to Safe Navigation tab.
0. App gets user's current orientation via GPS data, and project it into the FROM blank as the user's default choice of orientation.
0. User's either confirm's the app's automatic choice of orientation or re-enter choice.
0. User confirms choice of Navigation.
0. User selects destination in the TO blank and confirms choice.
0. User selects scheduled time period or time point for the navigation.
0. App generates pop-up asking whether user would like to configure advanced settings. Advanced settings include Via location, which the user can choose to stop by before reaching the final destination. Advanced settings also include Exception location, which user can specify by on-map plot and radius so that the app does not rule out all desired routes due to algorithm's concern for safety.
0. App generates suggested routes, under categories including Safest Route and Quickes Route based on user's inputs of orientation, destination and scheduled time.
0. User selects one preferred route amongst the suggested routes.
0. App confirms user's settings and choice of the current navigation and starts carry out the navigation. 
0. App generates live voice instructions and estimated arriving time.
0. If user choose to end navigation before destination, app ends navigation and concurrent feed. App stores data about this navigation into database.
0. If user deviates from the selected route, app generates voice notification and starts immediately recalculating new route from current location, with all other user's preferences unchanged.
0. When close enough to the selected destination, app generates voice and visual notification on screen to inform the user and meanwhile generates a pop-up awaiting the user's feedback of the navigation process.
0. Upon arrival of the destination, app ends navigation and generates voice notification. App stores data into database.

###User Views Crime Heat Map
0. User launches app and select Crime Heat Map tab.
0. App gets user's current location via GPS and project it into the LOCATION blank of the Crime Map screen as user's default choice of location.
0. User either confirms the app's default choice of current location or choose to view the crime map at another location.
0. User choose preference for crime data to view. Such preference options include radius of view, type of crime, and time of occurrence, supporting accuracy ranging from hour to year.
0. App receives user's inputs about location, time and distance, and retrieves data with such input from the database.
0. App processes retrieved crime data records and convert them into on-screen graphical representation.
0. User can further choose to display statistical graphs based on selected preference of display. When viewing such graphs, user can choose to change the parameters set before, including type, radius and time of crime.

###User Views Crime List
0. User launches app and Crime List tab.
0. App gets user's current location via GPS and project it into the LOCATION blank of the Crime Map screen as user's default choice of location.
0. User either confirms the app's default choice of current location or choose to view the crime map at another location.
0. User choose preference for crime data to view. Such preference options include radius of view, type of crime, and time of occurrence, supporting accuracy ranging from hour to year.
0. App receives user's inputs about location, time and distance, and retrieves data with such input from the database.
0. App processes retrieved crime data records and arranges them into a listed form before displaying them on screen.
0. User can further choose to display statistical graphs based on selected preference of display. When viewing such graphs, user can choose to change parameters that was set before, including type, radius and time of crime.

###User Sets Survival Pal
0. User launches app and open General Settings.
0. User go to setting item Survival Pal.
0. User input information of emergency contact person and save the information. App generates pop-up awaiting user's choice regarding whether to inform by text the added contact person of the newly-established fellowship.
0. User can change settings to allow app send automatic text notifications to Survival Pal under given circumstances, which includes user getting high urgency Survival Alert notifications.
0. User can input more than one Survival Pal, and configure user's priority of contact among all the individuals.
0. App saves contact information into database.

###User Uses Survival Alert
0. User launches app and switch to Survival Alert tab.
0. App get user's current location via GPS as the default value for the LOCATION blank of the SurvivalAlert Map UI.
0. User either confirms default location so that the app applies to monitor crime alerts nearby or enters another location to monitor.
0. User configures settings, which all have preset values. Setting options about crimes to alert include types of crime, radius of alert, recentness of crime record. Aside from these general display settings, user can also change Alert settings.  
0. App processes user's input and configurations, and generates display of Crime Heat Map.
0. App starts to trace user's movement and retrieves refreshed crime data records based on use's changing realtime location.
0. User can choose to turn on/off background Survival Alert notifications, change Alert ringtones etc. 
0. User can use app's default settings regarding the rules of notification generation.
0. For advanced users, they can also configure Alert notification rules so that the app only generates background notification when the records that matches user's radius, recentness and type settings exceeds a certain amount. User can further set different values for different alert urgencies. For example, when count of crime records retrieved exceeds a lower value, the app only generates on-screen background notifications. But when count of crime records found exceeds a higher and thus more urgent value, the app generates background notification with alarm ringtone. While doing so, the app also generates a red button on-screen which can issue a phone call with one click to the top priority Survival Pal, who might meanwhile be getting a text notification depending on the app user's Survival Pal settings.
0. When the count of alerts is between the lower urgency value and higher urgency value, User can also choose to change the Survival Alert notification rules so that the app generates Alerts based on frequency or time periods. User gets periodical on-screen notifications based on user's preference when the app is running at background.

###User Evaluate Crime Data
0. 

###User Shares Navigation Route
0. User launches app or goes to website.
0. User inputs origination and destination.
0. User chooses route and selects share.
0. App or website generates QR code or web link.
0. User scans the QR code or sends the link through messaging.

##Architecture

##Miscellaneous Notes
Our prototype app name is 'Survival'. We give credit to Scott Smith for the idea.