# Source Code Documentation

***

## Sign In Screen
### File: [lib/signinscreen.dart](https://github.com/calicoquito/flutter_quito_app/blob/master/lib/signinscreen.dart) 

### Current Implementation
* Hard-coded server location
* accepts username and password and sends them via HTTP POST request to the server
* If login is successful, the user's server authorization tokens will be saved for future use and move to the splash screen
* If login failed, because of lack of internet access or invalid credentials then a snackbar will appear with an appropriate error message 

### TODO/Future Implementation
* User should provide credentials then the app should locate the correct server

***

## Splash Screen
### File: [lib/splashscreen.dart](https://github.com/calicoquito/flutter_quito_app/blob/master/lib/splashscreen.dart)

### Current Implementation
* displays the app logo
* fetches all the Mattermost teams that the user belongs to in the background 
* assign the device a device Id
* get the server Id that the user belongs to

### TODO/Future Implementation
* the Mattermost server shoud assign the deviceId to each device on log in

***

## Home Screen
### File: [lib/openscreen.dart](https://github.com/calicoquito/flutter_quito_app/blob/master/lib/openscreen.dart)

***

## Side Drawer
### File: [lib/sidedrawer.dart](https://github.com/calicoquito/flutter_quito_app/blob/master/lib/sidedrawer.dart)

This drawer can be accessed from the home screen and it contains route to go to the chats screen, the settings screen, which is yet to be implemented and the option to log the user of the app.

***

## Chats Screen
### File: [lib/chatscreen.dart](https://github.com/calicoquito/flutter_quito_app/blob/master/lib/chatscreen.dart)


***

## Messaging Screen
### File: [lib/openchatscreen.dart](https://github.com/calicoquito/flutter_quito_app/blob/master/lib/openchatscreen.dart)

This widget listens to a websocket connection exposed by the mattermost server and updates the screen according to the event that is happening.This socket, however, is not channel specific and therefore, the app has to filter the messages itself and display them accordingly.