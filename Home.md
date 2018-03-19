In this tutorial we explain how to modify the existing [GWAP-enabler](https://github.com/STARS4ALL/gwap-enabler) to build a new GWAP that aims to classify OpenStreetMap restaurants on the basis of their type of cuisine. 
After having collected all the Milano restaurants with a valid name, we take as a Ground Truth all the restaurants with the type of cuisine already specified. All the remaining restaurants are the target of our classification process. 

In the following pages we explain 
* the technological prerequisites and the steps to set up a new game
* the process to collect data and generate the dataset
* some changes we want to make to the enabler in order to add further information and functionalities to the game. 

 and how to generate the required datasets, we detailed the changes we want to apply to the GWAP-enabler in order to implement the modifications required for this use case. Since in the GWAP-enabler when we ask a user to classify a resource we show him/her only the image of the given item (cf. the implementation of the [Night Knights game](https://www.nightknights.eu/#/home)), in this tutorial we want to explain how to show further information, such as the **name of the restaurant** and an **interactive [Leaflet](http://leafletjs.com/) map** with the position of the restaurant marked on it. 