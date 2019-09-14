In order to perform the current objective, we are using three main sources for data:

## 1. New York City:
We use the following public source to get the data for the boroughs, neighborhoods and their geographical coordinates: [link](https://geo.nyu.edu/catalog/nyu_2451_34572)
The data is downloaded as a JSON file and after extraction we get the geo coordinates of each neighborhood.

## 2. Toronto data
Get Toronto's data for the neighborhoods from the [Wiki page](https://en.wikipedia.org/wiki/List_of_postal_codes_of_Canada:_M)
We use that data to group the neighborhoods in the existing boroughs of the city, by the Postcode of each borough. 
After the initial web-scraping of the data from Wikipedia, we do some cleaning and refining of the data, in order to get for each postcode and borough a list of all neighborhoods that fall within that postcode. 
After that we use the following csv to get each postcode geographic coordinates /[csv ](http://cocl.us/Geospatial_data)/

## 3. Foursquare API data: 
After obtaining the geographical coordinates of the neighborhoods of the two cities, we use those coordinates to get all venues information /venues geo coordinates, venue categories/. that Foursquare data has for the venues located within those geo coordinates provided as input. 
After that we use clustering as unsupervised data mining technique in order to group the existing neighborhoods based on venues' data in such a way, that neighborhoods in the same group (called a cluster) are more similar (in some sense) to each other than to those in other groups (clusters). Following this approach, we get several new clusters of neighborhoods for each of the two cities that we can compare based on the venue characteristics that fall within. 