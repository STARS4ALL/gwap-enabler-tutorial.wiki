In this tutorial we explain how to modify the existing [GWAP-enabler](https://github.com/STARS4ALL/gwap-enabler) to build a new GWAP that aims to classify OpenStreetMap restaurants on the basis of their type of cuisine. 

After having explained how to set up the new game and how to generate the required datasets, we detailed the changes we want to apply to the GWAP-enabler in order to implement the modifications required for this use case. Since in the GWAP-enabler when we ask a user to classify a resource we show him/her only the image of the given item (cf. the implementation of the [Night Knights game](https://www.nightknights.eu/#/home)), in this tutorial we want to explain how to show further information, such as the **name of the restaurant** and an **interactive [Leaflet](http://leafletjs.com/) map** with the position of the restaurant marked on it. 

<!-- aggiungere come altra modifica il tempo di gioco di ogni round?? -->

<!-- The output of this game is JSON-LD file in which are all the classification completed in the game are listed.  -->


***

# Download and settings
* Download the App code from the [GWAP-enabler GitHub page](https://github.com/STARS4ALL/gwap-enabler)
* Copy the `"gwap-enabler/App"` folder under the root of a web server to reach it in a browser from `http:/localhost/gwap-enabler/app`
* Create a MySQL database to store the data
* Modify the connection params in the file `gwap-enabler/App/secret/globals.php` with your DB settings and credentials.


***

# Dataset
The dataset used is extracted from OpenStreetMap and contains all the POIs with a key-value tag `amenity:restaurat` in the Milano area (Italy). The required DB tables can be generated as follows: 

1. Tables `resource`, `topic` and `resource_has_topic`: execute the R script to generate the INSERT queries, adopting one of the following solutions:
* _If you have R running on your machine_: download and run [this R script](https://github.com/STARS4ALL/gwap-enabler-tutorial/blob/master/dataset-creation/script-query-generation.R)
* _If you don't have R installed on your machine_:  
    * create your dataset by downloading [the Jupiter guide](https://github.com/STARS4ALL/gwap-enabler-tutorial/blob/master/dataset-creation/OSM-restaurant-dataset-creation.ipynb) and by running it on a cloud Jupiter server with an R execution environment installed (an example is [Microsoft Azure Notebook](https://notebooks.azure.com/).
    * download directly the .sql file containing the dataset explained in this example and execute them on your DB (files `"resource-insert.sql"`, `"topic-insert.sql"`, `"resource_has_topic_gt-insert.sql"`, `"resource_has_topic-2-insert.sql"`).

The script can be easily customized to generate new datasets for your specific needs. Starting from this script you can download different POIs or you can focus your attention on different geographical areas by setting different bounding boxes. Read the jupiter guide to get insights about how to tune this parameters. 
 
2. Table `configuration`: run the following query after having modified the values accordingly to your specific use case: 
> INSERT INTO 'configuration' ('upperThreshold','positiveK','nOfLevels','maxScore') VALUES (0.875, 0.25, 20, 3250);

Here is a brief explanation of the meaning of the parameters:
* _upperThreshold_: when the classification score of a resource overcomes this threshold, the resource is considered classified. The higher the threshold, the higher is the number of contributions and the time required to classify the resource. 
* _positiveK_: how much the classification score of a resource should be incremented after each "correct" answer. The lower the increment, the higher is number of contributions required to reach the threshold. Higher numbers of contributions can guarantee more reliable classifications.  
* _nOfLevels_: maximum number of resources that can be classified in a round
* _maxScore_: maximum score that can be gained in a single round


3. Table `badges`: you can either execute the basic SQL script you find on the GWAP-enabler page or customize them modifying the name, thumbnail or .... [COME TRATTIAMO LA LOGICA DEI BADGES CHE STA NEL CODICE?]


***

# Adding the name of the restaurant
## Changes to the DB
The items to be classified (in this case _the restaurants_) are mapped in the DB in the table `resource`. In order to store the name of the restaurants you need to update this table by adding the column "label". You need to modify the "1_Create_db.sql" (found in the 'Db' folder of the GWAP-enabler page) by adding the following bold row to the `CREATE TABLE resource` statement:

> CREATE TABLE resource ( <br />
> ... <br />
> 'orderBy' double DEFAULT NULL, <br />
> **'label' varchar(45) DEFAULT NULL,** <br />
> ...

## Changes to the code of the app
1. Open the file `\gwap-enabler\App\api\functions.php`, which contains the main logic of the application, with the queries to access the database. In the `function levels($mysqli, $idUser, $idRound)`, modify the query that collects the restaurants to be play in each game, by adding the field `label` in the SELECT clause: 

> $query = "(SELECT idResource, url, 0 as gt, **label** <br />
>  	     FROM resource <br /> 
>            ... ) <br />
>            UNION <br />
>   	    (SELECT idResource, url, 1 as gt, **label** <br />
>  	     FROM resource <br /> 
>  	     ...  ) <br />					`
>      	     ORDER BY rand()";   

Just below this query, you can find the code that assigns the data fetched from the database to the PHP variables. You need to add the assignment of the "label" information to the corresponding PHP variable, by adding the text highlighted in bold.

> `while($row = $result->fetch_assoc())` { <br /> 
> 	`...` <br /> 
> 	`$level["url"] = $row['url'];`	 <br /> 		
> 	**`$level["label"] = $row['label'];`** <br /> 
> 	`$level["games"] = games($mysqli, $row['idResource'], $idUser, $upperThreshold, $idRound, $level["level"], $row['gt']);` <br /> 
>         `array_push($levels, $level);`  

2. Once the information has been retrieved from the DB, you need to visualize it in the web page. To do so open the  `\gwap-enabler\App\views\game.html` and add a `<div> tag` containing the parametric name of the restaurant:

> `<div>Restaurant name: {{ currentPage.label }}</div>`

You are free to put the `<div>` in the position of the page you like most. In this example we decided to put the restaurant's name just above its image. 

> **`<div>Restaurant name: {{ currentPage.label }}</div>`** <br />
> `<div id="game-picture">` <br />
>      `<div class="thumbnail">` <br />
>       `...` <br />
>      `</div>`	<br />
> `</div>`	<br />

# Adding the map with the coordinates