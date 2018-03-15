In this tutorial we explain how to modify the existing [GWAP-enabler](https://github.com/STARS4ALL/gwap-enabler) to build a new GWAP that aims to classify OpenStreetMap restaurants on the basis of their type of cuisine. 
The 

# Download and settings
* Download the App code from the [GWAP-enabler GitHub page](https://github.com/STARS4ALL/gwap-enabler)
* Copy the `"gwap-enabler/App"` folder under the root of a web server to reach it in a browser from `http:/localhost/gwap-enabler/app`
*  Modify the connection params in the file `gwap-enabler/App/secret/globals.php` with your DB settings and credentials.

# Adding the name of the restaurant
## Modify the DB
Modify the table "resource" by adding the column "label" (varchar(45)). Modify the "1_Create_db.sql" that you find in the GWAP-enabler page with the following:

`DROP TABLE IF EXISTS `resource`;`
`/*!40101 SET @saved_cs_client     = @@character_set_client */;`
`/*!40101 SET character_set_client = utf8 */;`
`CREATE TABLE `resource` (`
  ``idResource` int(16) NOT NULL AUTO_INCREMENT,`
  ``refId` varchar(45) DEFAULT NULL,`
  ``lat` double DEFAULT NULL,`
  ``lng` double DEFAULT NULL,`
  ``url` varchar(256) DEFAULT NULL,`
  ``refUrl` varchar(246) DEFAULT NULL,`
  ``orderBy` double DEFAULT NULL,`
  **``label` varchar(45) DEFAULT NULL,`**
  `PRIMARY KEY (`idResource`),`
  `KEY `idx_resource_refId` (`refId`)`
`) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;`
`/*!40101 SET character_set_client = @saved_cs_client */;`

## Modify the code of the app

# Adding the map with the coordinates