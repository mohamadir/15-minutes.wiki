#Iteration 1 - MVP

##iteration goals
In this iteration we hope to give the client the first touch of the plugin,  by enabling it on WordPress platform through the admin panel. The client should be able to see the most basic aspects of the plugin, like a basic form for adding a new basic room to the basic database. 


##Main issues 
* Setting up the development environment.
* Add a settings page for this plugin to the settings menu.
* Deploy initial admin's setting page with basic working functionalities. 
* Creating basic database tables.

##Mvp Issues
* [Issues](https://github.com/flashxyz/BookMe/milestones/Iteration%201%20-%20MVP)

##Iteration Roles
* Product Owner: Yair Naveh - JCE
* The whole team

##Points Summary

* Setting up the development environment - e.i wordpress plugin -  10 points 
* Add a settings page for this plugin to the settings menu - 10 points
* Deploy initial admin's setting page with basic working functionalities- 20 points 
* Creating basic database tables - 20 points <br> 
Total : **60 points**

<br> 
##Code review
Code review will be done according to the team separation, e.g client side and server side developers.
The client side developers e.i Adam, Lior or Nir will review the server side developers (Rotem, Elya) and conversely.

From the point of view of client side developers, the server side developers working well.
And from the point of view of server side developers, the client side developers also working well.

##Testing
* Plugin installation and removal. as well plugin enabling and disabling .
* Tables creation validation check.
* End-to-end testing between database to interface.


##Distribution
* [bookme.myweb.jce.ac.il](http://bookme.myweb.jce.ac.il/)

#plugin initialization demos

###before activating 
<img src="https://github.com/flashxyz/BookMe/raw/master/img/before_activating.gif"/> <br> 

###after activation
<img src="https://github.com/flashxyz/BookMe/raw/master/img/after_activating.gif"/> <br>

###another access option 
<img src="https://github.com/flashxyz/BookMe/raw/master/img/another_menu.gif"/> <br>

###DB tables creation
<img src="https://github.com/flashxyz/BookMe/blob/master/img/phpMyAdmin.gif"/> <br>
 
###DB tables
|      | **Table names**  | **Fields** |        
| ----- | ------------ | ------------------------------ |
|1| bookme_group_options | id, groupName, numOfRooms, activeDays, fromTime, toTime, description, viewMode, calendarColor, windowTimeLength |
|2| bookme_rooms_options | roomId, groupId, roomName, capacity, services, isActive, description |
|3| bookme_room_reservation | groupId, reservationId, roomId, userId, startTime, endTime |
|4| bookme_general_options | isRTL, firstDayOfWeek, dateFormat |



###Admin page Design
<img src="https://github.com/flashxyz/BookMe/blob/master/img/adminPage.gif"/> <br>


##Iteration Conclusion
* Finished all iteration 1 goals, on our way with catching up with the class.
* Got basic product to work with. Teams with designated goals and distributed assignments. 
* No extreme testing was performed yet, waiting for next iteration to check field's validation. 
* Daily interaction between team members is done via WhatsApp and gitter. We meet at least twice a week to work on our product.
* We evaluated all our main issues pointwise.  
* Our client, Yair Naveh was satisfied  with the initial design ( and really liked the new logo :+1: ) 

##Next Iteration
* [Iteration 2](https://github.com/flashxyz/BookMe/wiki/Iteration-2)