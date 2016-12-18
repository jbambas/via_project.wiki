# VIA Semester project assignment - Lunch menu viewer
This web application was created in order to get the credit for subject Web application development (VIA) at FEE CTU. This is the application that receives restaurant's lunch menus via API of portal Zomato.

## Využívané API
* Google maps - https://developers.google.com/maps/documentation/javascript/adding-a-google-map
* Google geocoding API - https://developers.google.com/maps/documentation/geocoding/start
* Zomato API - https://developers.zomato.com/api

## Úvodní obrazovka
![alt tag](https://raw.githubusercontent.com/jbambas/via_project/master/doc/1.JPG)
## Vyhledávání restaurací
![alt tag](https://raw.githubusercontent.com/jbambas/via_project/master/doc/2.JPG)
## Denní menu restaurace
![alt tag](https://raw.githubusercontent.com/jbambas/via_project/master/doc/3.JPG)

## Vystavované API
Tato aplikace vystavuje API (REST, JSON) umožňující CRUD operace nad databází, obsahující uložené restaurace. Dále API poskytuje endpointy umožňující vyhledávání restaurací na Zomato API podle jména restaurace, zobrazení detailu restaurace s vypočtenou vzdáleností od zvolené adresy a získání údajů o denním menu restaurace pro dnešní den. 

Dokumentace API (Swagger) - http://semester-project.cftest.homeatcloud.cz/static/index.html

## Technologie
K implementaci aplikace byl použit webový framework Grails pro jazyk Groovy. Aplikace je nasazaná ve službě Cloud Foundry, viz. odkaz na umístění aplikace. Aplikace je distribuována ve formě souboru \*.war, který je možné nasadit na JSP aplikační server (Tomcat, Glassfish apod.). Persistentní vrstva je tvořena MySQL databází.

Aplikace - http://semester-project.cftest.homeatcloud.cz/

Tento popis je také dostupný v anglickém jazyce na Wiki projektu.