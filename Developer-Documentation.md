# Source Code Documentation

***

## Sign In Screen
### File: lib/signinscreen.dart 

All though currently hard-coded, this widget would handle taking the users credentials and sending them to the server via a HTTP POST request for authorization. If valid credentials are provided then the app will log the user in to server. This is done when the Login button is pressed, which fires its onPressed callback where the requests are made. This method also saves crucial information, using Shared Preferences, such as the user's authorization tokens so they can be used even after the app has been closed and reopened

## Splash Screen

This screen  displays the app logo, while it runs some processes in the background such as fetching all the Mattermost teams that the user belongs to, as well as assigning the device a device Id and getting the server Id that the user belongs to.

## Home Screen



## Side Drawer

This drawer can be accessed from the home screen and it contains route to go to the chats screen, the settings screen, which is yet to be implemented and the option to log the user of the app.

## Chats Screen

## Messaging Screen

This widget listens to a websocket connection exposed by the mattermost server and updates the screen according to the event that is happening.This socket, however, is not channel specific and therefore, the app has to filter the messages itself and display them accordingly.