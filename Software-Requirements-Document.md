# Sale Stalker Software Requirements Specification

#1.1 Introduction

This Software Requirements Specification (SRS) describes the functional and performance requirements for a price monitoring mobile application that will known as Sale Stalker. Sale Stalker is an iOS mobile application whose objective is to help avid shoppers save money and still buy the items they are coveting. Users will open the application on their phones, create a user profile, and login. Once logged in, the user can browse various online retailers and mark items of interest to them. The items will be added to the user’s “wish list”. The user will be able to view the wish list containing all the items marked as well as the item’s current price and sale price if applicable. When an item goes on sale, the user will be alerted via a phone notification. The application’s purpose is to alert the user when an item goes on sale. Actual purchases are to be made outside the application by the user.

The functional, performance and environment requirements pertaining to Sale Stalker will be outlined in this document. 

#1.2 Functional Requirements
The completed system allows users to browse the website of an online retailer and mark any items that they may be interested in buying at a later date when the price is reduced. The completed system has a menu that allows the user to navigate between browsing for items, their list of marked items, and their profile information. The completed system allows the user to view their marked items as well as edit the list to remove items. It also alerts the user via a notification when an item that was marked goes on sale. The completed system responds to the user’s decision to ignore or acknowledge the notification by either closing the notification or opening the application.

##1.2.1 Graphical User Interface

###1.2.1.1 The Graphical User Interface (GUI) shall provide a menu to access all the functions of the application.
Functions will include, but are not limited to, the following:
*  View and edit the items list
*  Browse retailers’ web sites
*  Mark items to add to the list
*  Edit account information

###1.2.1.2 The GUI shall allow the user to edit their items.
###1.2.1.3 The GUI shall allow the user to browse online retailers from within the application.
###1.2.1.4 The GUI shall provide a button to save the item to be watched in the database. 
###1.2.1.5 The GUI shall display a list of the items of the items being monitored.

##1.2.2 User Profile

##1.2.2.1 The user shall be able to create a profile within the application.
*  The username will be the user's email address
*  User authentication will be performed using the user's password along with their email

##1.2.2.2 The user shall be able to login from the profile.
##1.2.2.3 The user shall be able to logout from the profile.
##1.2.2.4 The user profile shall contain all items specific to that user.
These items will include, but are not limited to, the following:
*  User information like name and email
*  The name of the retail item saved by the user
*  Regular price of the saved item
*  Sale price of the saved item
*  Photo of the saved item
*  Retail site the item is listed on

##1.2.3 Notifications

##1.2.3.1 Phone alerts shall notify the user when an item goes on sale.
##1.2.3.2 Alerts shall provide an option for the user to ignore it. 
##1.2.3.3 Alerts shall provide an option for the user to acknowledge it.
##1.2.3.4 Alerts shall provide an option for the user to snooze it. 
##1.2.3.3 Alerts shall conform to the user’s notification settings on their phone.
These settings will include the following:
*  Notification format (i.e. badges, banner, sound, etc.)
*  Disabling the notifications
*  Enabling the notifications

#1.3. Performance Requirements

##1.3.1 User Profile
###1.3.1.1 The application shall record and store the user’s name.
###1.3.1.2 The application shall record and store the user's email.
###1.3.1.3 The application shall record and store the user's encrypted password.
###1.3.1.4 The application shall update the database when the user’s name, email, or password is changed and record the new changes.
###1.3.1.5 The application shall update the database in less than 10 seconds.
###1.3.1.4 The application shall return a list of items marked by the user.
*  The user will submit the request 

###1.3.1.5 The application shall update the database when the user’s list is edited.
The actions that may be performed by the user will include:
*  Adding an item
*  Removing an item

##1.3.2 Selecting Items
###1.3.2.1 The application shall add the selected item to the user’s wish list.
###1.3.2.2 The application shall reference the item using a unique ID in the database.
###1.3.2.3 The item shall be added to the wish list in less than 10 seconds.

##1.3.3 Notifications
###1.3.3.1 Price alerts shall occur once a day.
*  Price alerts will occur only if an item has decreased in price.

###1.3.3.2 The notification shall open up the application when requested by the user.
The notification will open up the application in the following ways:
*  The notification banner is pressed
*  The "Ok" option is pressed on a notification badge

###1.3.3.3 The notification shall not open up the application when requested by the user.
The notification will be ignored in the following way:
*  The notification banner is swiped up and hidden
*  The "Cancel" option is pressed on a notification badge

###1.3.3.4 Ignored notifications shall be displayed in the notifications bar of the mobile device unless cleared by the user.
The notifications will be cleared by the user in the following ways:
*  Clicking on the notification to open the app
*  Clicking on the "X" in the upper right corner of the notifications bar

#1.4. Environment Requirements

##1.4.1 Development Environment Requirements
###1.4.1.1 Development shall be done in Xcode Version 7.3 Developer running on a MacBook.
###1.4.1.2 Testing and running the application shall be done using Simulator Version 9.3.

##1.4.2 Mobile Environment
###1.4.2.1 The application shall require an iOS device running iOS 9.3.
###1.4.2.2 The application shall run on an iPhone 4s, iPhone 5, iPhone 6, iPhone 6 Plus, iPhone 6s, iPhone 6s Plus, iPad 2, iPad Pro, iPad Air, iPad Air 2, and iPad Retina