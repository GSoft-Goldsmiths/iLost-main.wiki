# Index

## Use Case Actors

Name | Description
|---|---|
User | The user who uses our service.
App | The iLost mobile application that User interacts with.
Server | Hologram Cloud APIs, which provides the geolocation of the Tracker.
Tracker | Physical tracker attaching to the user's item(s), a raspberry pi and a GPS module are built-in.
Item | User's personal belonging which is desired to be tracked.

## Use Case Index

Use Case ID| Use Case Name | Primary Actor | Description
|---|---|---|---|
1 |Log Tracker | User | User logs the Tracker into App.
2 |Monitor Tracker | App | App listens to the signal of Tracker.
3 |Track Item | User | User uses App to track their item.
4 |Send position data | Tracker | Tracker sends position data.
5 |Register account | User | User register a new account in App.
6 | Login account | User | User login to account in App

# Use cases

## Use case 1: Log trackers

### Basic Flow

  1. User attachs Tracker to a personal item.
  1. App links to Tracker with bluetooth.
  1. App activates Tracker.
  1. User logs details of the item and Tracker in App.
  1. App validates and saves the inputs.

### Alternative Flows

[Multiple Trackers]
After Step 4, repeat step 1 to 4 for additional Trackers and items.

## Use case 2: Monitor Tracker

### Basic Flow

1. App listens for signal at regular intervals.
1. App saves the history of the position of Tracker at regular intervals.

### Alternative Flows

[Tracker is with user]
Tracker is within certain distance from User:

1. App listens for bluetooth singal.

[Tracker is lost]
Tracker is not within certain distance from User:

1. App activates Tracker's cellular mode via bluetooth.
2. App sends a notification to mobile OS to nofity User.
3. App listens for the geolocation data of Tracker sent from Server.

[Tracker is nearby but not with User after being lost]
Tracker is within bluetooth dectable distance after being far away from User :

1. App activates Tracker's bluetooth mode via Server.
1. App listens for the geolocation data of Tracker sent from Server and bluetooth singal at the same time.

[Tracker is with User after being lost]
1. App deactivates Tracker's cullular mode via bluetooth.

Resume at Base Flow step 1.

## Use case 3: Track Item

### Basic Flow

1. User selects desired tracking item in App.
1. App displays the position data of Tracker.

## Use case 4: Send position data

### Basic Flow

1. Tracker sends position data to App.

### Alternative Flows

[Activates Cellular mode]
Tracker's bluetooth signal is not reaching App after a period of time: 
1. Tracker activates cellular mode.

[Bluetooth mode is activated]
Tracker sends position data via bluetooth to App.

[Cellular mode is activated]
1. Tracker sends position data via cellular to Server.
1. Server transfer the position data to App.

## Use case 6: Register account

### Basic Flow

1. User input account details. (password/fingerprint)
1. App validates the inputs.
1. App creates a new account.

### Alternative Flows

[Inputs are validated failed]
After step 2, resume at step 1 if the inputs are not validated.

## Use case 7: Login account

### Basic Flow

1. User input account details. (password/fingerprint)
1. App validates the inputs.
1. App allows User to login.

### Alternative Flows

[Inputs are validated failed]
After step 2, resume at step 1 if the inputs are not validated.

---

# Normal Use Case Scenario

## Short Range Tracking Use Case Scenario 

1.	The user logs in to the account (if not already logged in)
2.	User logs what item is attached to the tracker (select a picture, take a picture of the item or choose from common items or choose from previous history)
3.	The tracking app regularly or when needed (depending on what user is tracking) request the trackers location and the smartphone location (smartphone location is native and already built in)
4.	By default, the Bluetooth module in the tracker is on and cellular modem is Off (because the user is near the tracker).
5.	App on smartphone is now currently “listening” for Bluetooth signal from the tracker.
6.	The user left the item, which is attached to the tracker. They have forgotten that they left it behind.
7.	The tracking app can’t detect the Bluetooth signal of the tracker (out of range), after a short period of time, it sends a notification to the smartphone OS and warn the user that the item is not near him.
8.	The user goes back and retrieves the item.
9.	The tracking app and tracker are now within Bluetooth range, so notifications stop. Incident is stored on smartphone database as lost history with the location.

## Long Range Tracking Use Case Scenario 

1.	The user logs in to the account (if not already logged in)
2.	User logs what item is attached to the tracker (select a picture, take a picture of the item, choose from common items or choose from previous history)
3.	The tracking app regularly or when needed (depending on what user is tracking) request the trackers location and the smartphone location (smartphone location is native and already built in)
4.	By default, the Bluetooth module in the tracker is on and cellular modem is Off (because the user is near the tracker).
5.	User states that item will be intentionally left in a location and does not require the location now (example the user wants to know where they have parked their car in a big car park before shopping). 
6.	Tracker app sends request via Bluetooth to Tracker to switch on its cellular modem because its Bluetooth signal is not required now.
7.	Tracker uses cellar modem to locate itself (via cell tower triangulation) sends location data to the Hologram Cloud servers using 2G/3G.
8.	Hologram Cloud server then contacts tracker app displaying location of item.
9.	This location is not accurate (could be off target by 40 meters).
10.	As user approaches at least 40 meters near the item, the tracker app notifies the Hologram Cloud servers to send a request to the tracker to turn on its Bluetooth module.
11.	Tracker app now tries to listen to the Bluetooth signal coming out from the tracker, when signal found the tracker app directs user to the item (in this case, car) when the user gets closer the Bluetooth signal strength increases.
12.	User finds item, (within 3 meters) tracker app directly communicates via Bluetooth to the Tracker to switch off its cellular modem, thus saving battery. 
13.	Tracker app “knows” that user has found item, no notifications are sent.


## Item Stolen Use Case Scenario

1.	The user logs in to the account (if not already logged in)
2.	User logs what item is attached to the tracker (select a picture, take a picture of the item or choose from common items)
3.	The Hologram Cloud servers receives the location data of the tracker and stores this data on the user’s smartphone and links this location data to item the user is tracking. 
4.	The tracking app regularly or when needed (depending on what user is tracking) request the trackers location and the smartphone location (smartphone location is native and already built in)
5.	By default, the Bluetooth module in the tracker is on and cellular modem is Off (because the user is near the tracker).
6.	App on smartphone is now currently “listening” for Bluetooth signal from the tracker.
7.	The user item is stolen. 
8.	The tracking app can’t detect the Bluetooth signal of the item (out of range), so it sends a notification to the smartphone OS and warns the user that the item is not near him.
9.	The user goes back and determines item is stolen.
10.	User reports item is stolen to the tracker app. 
11.	Tracker switches on its cellular modem because its Bluetooth signal is not reaching users smartphone after a period of time.
12.	Tracker uses cellar modem to locate itself (via cell tower triangulation) sends location data to the Hologram Cloud servers using 2G/3G.
13.	Hologram Cloud server then contacts tracker app displaying location of stolen item.
14.	User can report its location to police and provide location history of the item.  
