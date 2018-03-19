In this page we detailed the changes we want to apply to the GWAP-enabler in order to implement the modifications required for this use case. Since in the GWAP-enabler when we ask a user to classify a resource we show him/her only the image of the given item (cf. the implementation of the [Night Knights game](https://www.nightknights.eu/#/home)), in this tutorial we want to explain how to show further information, such as the **name of the restaurant** and an **interactive [Leaflet](http://leafletjs.com/) map** with the position of the restaurant marked on it. 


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
