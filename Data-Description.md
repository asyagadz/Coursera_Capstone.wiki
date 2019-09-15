In order to perform the current objective, we are using three main sources for data:

## 1. New York City:
We use the following public source to get the data for the boroughs, neighborhoods and their geographical coordinates: [link](https://geo.nyu.edu/catalog/nyu_2451_34572)
The data is downloaded as a JSON file and after extraction we get the geo coordinates of each neighborhood.
The data we get after the extraction from the JSON file is in the following format:

| Borough      | Neighborhood   | Latitude      | Longitude |
| -------------|:--------------:| -------------:| ---------:|
| Bronx        | Wakefield      | 40.894705     |-73.847201 |
| Bronx        | Co-op City     | 40.874294     |-73.829939 |
| Bronx        | Eastchester    | 40.887556     |-73.827806 |


## 2. Toronto data
Get Toronto's data for the neighborhoods from the [Wiki page](https://en.wikipedia.org/wiki/List_of_postal_codes_of_Canada:_M)
We use that data to group the neighborhoods in the existing boroughs of the city, by the Postcode of each borough. 
After the initial web-scraping of the data from Wikipedia, we do some cleaning and refining of the data, in order to get for each postcode and borough a list of all neighborhoods that fall within that postcode. 
After that we use the following csv to get each postcode geographic coordinates /[csv ](http://cocl.us/Geospatial_data)/

The final data after cleaning looks like this:

| Postcode  | Borough         | Neighborhood               | Latitude  | Longitude |
| ----------|:---------------:| --------------------------:| ---------:| ---------:| 
| M3A       | North York      | Parkwoods                  |43.753259  |-79.329656 |
| M4A       | North York      | Victoria Village           |43.725882  |-79.315572 |
| M5A       | Downtown Toronto| Harbourfront, Regent Park  |43.654260  |-79.360636 |


## 3. Foursquare API data: 
After obtaining the geographical coordinates of the neighborhoods of the two cities, we use those coordinates to get all venues information /venues geo coordinates, venue categories/ that Foursquare data has for the venues located within those geo coordinates provided as input. 
The output we get for each of the cities and the venues is:

| Neighborhood  | Neighborhood Lat | Neighborhood Log | Venue          | Venue Lat | Venue Log | Venue Category     |
| --------------|:---------------: | ----------------:| --------------:| ---------:|----------:| ------------------:|
| Parkwoods     | 43.753259        | -79.329656       |Brookbanks Park |43.751976  |-79.33214  | Park               |
| Parkwoods     | 43.753259        | -79.329656       |KFC             |43.754387  |-79.333021 |Fast-food restaurant|
| Parkwoods     | 43.753259        | -79.329656       |Variety Store   |43.751974  |-79.333114 |Food & Drink Shop   |


After that we use clustering as unsupervised data mining technique in order to group the existing neighborhoods based on venues' data in such a way, that neighborhoods in the same group (called a cluster) are more similar (in some sense) to each other than to those in other groups (clusters). Following this approach, we get several new clusters of neighborhoods for each of the two cities that we can compare based on the venue characteristics that fall within. 