#Survival App

##Updated Feature List

####Key Features
* Crime Map
* Routing Services
* Voice Navigation
* Premature Route Termination
* Fuzzy user input and app provide candidate locations
* Safest vs. Quickest Route

####Extended Features
* Map Adjusts to Time of Navigation
* Notifications When Entering High Crime Zone
* Drop pin to select location.

##GUI Sketches

####Crime Map
Home page with bird's eye map view of color-coded streets based on crime rates at current time of day.

Clicking the text fields leads to Enter Location screen.

![](https://github.com/jhu-oose/2016-group-4/blob/jeanaUISketches/oose_it1Crime%20Map.jpg) 

####Enter Location
Pedestrian inputs their current address or destination.

![](https://github.com/jhu-oose/2016-group-4/blob/jeanaUISketches/oose_it1Choose%20Location.jpg)

####Routing Services - Safe Option
Pedestrian has the option to choose the safest route using the Safe-Quick slider. 
The blue navigation button starts navigation in the Navigation View screen.

![](https://github.com/jhu-oose/2016-group-4/blob/jeanaUISketches/oose_it1Safe%20Route.jpg)

####Routing Services - Quickest Option
Pedestrian has the option to generate the quickest route. (Middle selection in the slider weighs both options evenly)
The blue navigation button starts navigation in the Navigation View screen.

![](https://github.com/jhu-oose/2016-group-4/blob/jeanaUISketches/oose_it1Quick%20Route.jpg)

####Navigation View
Map view zooms into current street during navigation. 
Pedestrian has the option to turn the voice navigation on or off by pressing the 'mute' button in the bottom right. 
Pedestrian has the option to terminate navigation prematurely by pressing the X button on the bottom left and return to the Crime Map screen.

![](https://github.com/jhu-oose/2016-group-4/blob/jeanaUISketches/oose_it1Navigation.jpg)

####Push Notifications
Pedestrian will get a push notification when entering a high crime zone.

![](https://github.com/jhu-oose/2016-group-4/blob/jeanaUISketches/oose_it1Push%20Notification%20Navigation.jpg)

####Background Push Notifications
Pedestrian will receive push notifications when entering a high crime zone while the app is running in the background.

![](https://github.com/jhu-oose/2016-group-4/blob/jeanaUISketches/oose_it1Push%20Notification%20Lock%20Screen.jpg)

##Architecture
Added specification of implementation:
* Spark of Java and MySQL on the server side.
* Swift on the client side.

No changes to the diagrams.

##Use-cases

##Updated Domain Model

##Class Diagram

##Code documentation
Generated from [jazzy](https://github.com/realm/jazzy) and JavaDoc from the source code into the `documentation` branch.


##Resources

##Updated Activity Diagram

##Updated Actors