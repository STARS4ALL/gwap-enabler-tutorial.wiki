In this tutorial we explain how to modify the existing [GWAP-enabler](https://github.com/STARS4ALL/gwap-enabler) to build a new GWAP that aims to classify OpenStreetMap restaurants on the basis of their type of cuisine. 

The changes we want to apply to this game tutorial are the following. In the GWAP-enalbler when we ask a user to classify a resource we show him only the image of this item (cf. the implementation of the [Night Knights game](https://www.nightknights.eu/#/home)). In this tutorial we want to explain how to show to the user further information, such as the name of the restaurant and an interactive leaflet map with the position of the restaurant marked on it.

# Download and settings
* Download the App code from the [GWAP-enabler GitHub page](https://github.com/STARS4ALL/gwap-enabler)
* Copy the `"gwap-enabler/App"` folder under the root of a web server to reach it in a browser from `http:/localhost/gwap-enabler/app`
*  Modify the connection params in the file `gwap-enabler/App/secret/globals.php` with your DB settings and credentials.

 
# Adding the name of the restaurant
## Modify the DB
1. Modify the table "resource" by adding the column "label" as a varchar(45). Modify the "1_Create_db.sql" that you find in the 'Db' folder of the GWAP-enabler page, by adding to the `CREATE TABLE resource` statement the row in bold below:

> CREATE TABLE resource ( <br />
> ... <br />
> 'orderBy' double DEFAULT NULL, <br />
> **'label' varchar(45) DEFAULT NULL,** <br />
> ...

## Modify the code of the app

 
# Adding the map with the coordinates