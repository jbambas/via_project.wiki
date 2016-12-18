# VIA Semester project assignment - Lunch menu viewer
This web application was created in order to get the credit for subject Web application development (VIA) at FEE CTU. This is the mashup application that receives restaurant's lunch menus via API of portal Zomato and location informations from Google maps API. The application also displays the restaurant location on map using Google Maps JavaScript API. The application also allows insert your current location (address) and using Google Maps Geocoding API to get GPS coordinates and calculate the distance to the restaurant. List of restaurants from which it is possible to get lunch menu is stored in a local database.

## Used API's
* Google maps - https://developers.google.com/maps/documentation/javascript/adding-a-google-map
* Google geocoding API - https://developers.google.com/maps/documentation/geocoding/start
* Zomato API - https://developers.zomato.com/api

## Main page
![alt tag](https://raw.githubusercontent.com/jbambas/via_project/master/doc/1.JPG)
## Restaurant search
![alt tag](https://raw.githubusercontent.com/jbambas/via_project/master/doc/2.JPG)
## Daily restaurant menu
![alt tag](https://raw.githubusercontent.com/jbambas/via_project/master/doc/3.JPG)

## Designed API
This application exposes APIs (REST, JSON) allowing CRUD operations on the database containing the stored restaurants.
API exposes endpoints to search restaurants on Zomato server by name, next get detailed information about restaurant with calculated distance from inserted location (inserted street and number) and get information about daily lunch menu for today.

API documentation (Swagger) - http://semester-project.cftest.homeatcloud.cz/static/index.html

## Technology
This web application is based on web framework Grails for programming language Groovy. To frontend is used jquery library and Bootstrap. The application is deployed in cloud service Cloud Foundry - link on the bottom. Builded application is distributed in form *.war file and this file can be deployed on JSP application server (like Tomcat, Glassfish, etc.). Persistent layer is composed of MySQL database.

Aplication hosting - http://semester-project.cftest.homeatcloud.cz/