# Welcome to the Quito project

This project is a Flutter application for the 2019 Calico Challenge Quito project. Even though this mobile application was built using the Flutter framework from the Dart programming language, which is a cross-platform framework, which means it supports both android and iOS, the app is yet to be tested on an iOS device. 

### Releases

This application is still in development and one should expect to see daily updates and releases.

## Setup 

In order to setup this application for use, you can navigate to the releases section of the repository and download the latest apk release for android devices. Once downloaded, transfer the apk file to the android device then open and install it as with any other android application.

## Source Code Layout

The direct source code for the screen of the application can found in the repository in the lib folder. The main entry point of the application can be found in lib/main.dart. Each file in the lib folder defines a custom flutter widget.
These files contain inline comments to help guide through the code. This will also require some basic level of knowledge and familiarity with the Dart language


## Application layout

One first installing and opening the app, the user will be confronted with a Login screen where, the user will be required to enter respective credentials provided by an administrator to gain access to the app.  On signing in the user will be taken to a splash screen then shortly to the app's home page. On this page, the users will be able to see all the projects to which they are assigned and on clicking on any of these project tiles, the user will be shown all the tasks associated with that project. Along with this list of projects, the administrative users will be presented with a button with a plus icon on it which can be used to create new projects for the entire organization. Furthermore, on the home screen at the top left hand corner, the user will see an icon with three horizontal bars and when clicked on, it will display a side drawer with a list of possible options. One of these options is to go to the chat window which will display the associated chat avenue for each of the project, the user is assigned to with all the other persons who are attached to the project.