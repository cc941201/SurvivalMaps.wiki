#Survival Maps App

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


**Pedestrian Downloads App**

1. Pedestrian visits iOS App Store to download app

1. Pedestrian searches 'Survival Maps' in the iOS App Store and locates our app

1. Pedestrian hits 'install button

1. App installs on phone


**Pedestrian Views Map of Current Location **

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.


**Pedestrian Views Map Near Current Location **

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.

1. Pedestrian moves screen around with fingers to view crime map of different areas as (s)he navigates with fingers

1. App processes retrieved crime data records to generate street danger colors (red, yellow, or green)


**Pedestrian Views Map Near Given Address or Location **

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.

1. Pedestrian types desired address or location into the origination field

1. App displays map near that address and processes retrieved crime data records to generate street danger colors (red, yellow, or green) nearby


**Pedestrian Views Map Near Unrecognizable Address **

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.

1. Pedestrian types desired address or location into the origination field

1. If address is unrecognizable, app does not move and remains at current location, signaling unrecognized location


**Pedestrian Zooms In/Out While Viewing Map**

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. Pedestrian zooms in and out of screen with pinching motion with fingers to view more or less of the crime map on the screen

1. As pedestrian navigates, app processes retrieved crime data records to generate street danger colors (red, yellow, or green)


**Pedestrian Turns On Notifications on First Usage**

1. Pedestrian opens newly downloaded app

1. App displays a pop-up which asks the pedestrian to give it push notification access

1. Pedestrian grants app push notification access 


**Pedestrian Turns On Notifications After First Usage**

1. Pedestrian navigates to 'Settings', then to 'Survival Maps' app

1. Under 'Allow Survival Maps to Access' heading, pedestrian taps 'Notification' 

1. Pedestrian turns on notification by clicking 'Allow Notifications' so that slider is green


**Pedestrian Turns Off Notifications on First Usage**

1. Pedestrian opens newly downloaded app

1. App displays a pop-up which asks the pedestrian to give it push notification access

1. Pedestrian selects "Cancel" on the pop-up to prevent push notifications 


**Pedestrian Turns Off Notifications After First Usage**

1. Pedestrian navigates to 'Settings', then to 'Survival Maps' app

1. Under 'Allow Survival Maps to Access' heading, pedestrian taps 'Notification' 

1. Pedestrian turns off notifications by clicking 'Allow Notifications', so that slider is greyed out


**Pedestrian Adjusts Notification Settings**

1. Pedestrian navigates to 'Settings', then to 'Survival Maps' app

1. Under 'Allow Survival Maps to Access' heading, pedestrian taps 'Notification' 

1. Pedestrian selects whether the notifications should appear as banners or alerts, as well as whether they should appear in the notification center and/or lock screen, and with or without sounds


**Pedestrian Heads Into a High-Crime Area With App Running in Background**

1. Pedestrian walks into a high-crime area, defined as a street that is yellow or red

1. If pedestrian has push notifications enabled, pedestrian receives notification stating, "Warning: Entering a high crime zone area". If pedestrian does not have push notifications enabled, pedestrian will receive no notifications about the area, but can view its safety color on the map itself.

1. Notifications will show while the app is running in the background.


**Pedestrian Heads Into a High-Crime Area Without App Running in Background**

1. Pedestrian walks into a high-crime area, defined as a street that is yellow or red

1. Since app is not running in background, no notification will be pushed to the pedestrian, regardless of whether push notifications for the app are enabled or not. 




##Updated Domain Model

##Class Diagram

##Code documentation
Generated from [jazzy](https://github.com/realm/jazzy) and JavaDoc from the source code into the `documentation` branch.


##Resources

##Updated Activity Diagram

##Updated Actors

##Iteration 1 Improvements

How does the map get updated?

One major point you seemed to have left out is how your maps are being updated with crime data. Are you going to give police access to your app to post data? (In which case, they're another actor) Are the administrators supposed to manage this? Is this crowdsourced? Are you scraping data? You should specify this up front, since the first three need use cases and UI for, while the last one you're going to need to describe how that process is going to work.

(-2 points)

Use cases should be broken up

Your use cases are a little bulky, and they can be broken up more. They should be much more granular with some high-level behind-the-scenes technical details that need to happen, e.g. login process, user turns off push notifications, etc. You can definitely break up your main navigation use case into different cases for different situations, like "User launches navigation", "User goes off of path", "User heads into a high-crime area", etc. You might want to specify alternate paths for these as well.

(-8 points)

No technology in your architecture

You need to specify what frontend/backend/database/APIs/tools you're using in your architecture section! I wouldn't know it was iOS if you didn't mention it elsewhere or if your UIs weren't iOS. What map API are you using? Do you know that it can do everything that you want it to, including voice and being able to create custom routes? (I guess you're using MapQuest, since it's in your diagrams) This is very important.

(-6 points)
