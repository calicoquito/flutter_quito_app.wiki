# Source Code Documentation

## Sign In Screen

All though currently hard-coded, this widget would handle taking the users credentials and sending them to the server via a HTTP POST request for authorization. If valid credentials are provided then the app will log the user in to server. This is done when the Login button is pressed, which fires it onPressed callback where the requests are made. This method also saves crucial information, using Shared Preferences, such as the user's authorization tokens so they can be used even after the app has been closed and reopened

## Splash Screen

## Home Screen

## Side Drawer

## Chats Screen

## Messaging Screen

This widget listens to a websocket connection exposed by the mattermost server and updates the screen according to the event that is happening.