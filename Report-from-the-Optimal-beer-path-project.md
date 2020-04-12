## **Summary**
The project was valuable in that it gave me the freedom to solve the problem I chose, in the way I chose. 
It was also interesting to work a bit more with Folium which was quite heavy going, whereas NetworkX was very simple to use.
Overall most time was spent with data cleaning, and the part I initially though would be most challenging, working with the toplogy, proved simple since the NetworkX libarary was very simple to use.
The path found spanned more than 200 bars which was more than I expected.

## **Introduction**
Everybody knows that when you are out with friends the hardest part of the evening is to decide where to go. Also you do not want to go too far from where you are, since that will dampen the mood of your rare night out. Since you are not out too often you really want to make the most of the night.

So, using the Foursquare API and 'Cocktail' (or 'beer' or what seems most interesting...) as search query I'll find the path through Stockholm,Sweden, where you have to walk the shortest path between bars (radius 500m) and still visit the most or all of the bars in the Foursquare API response and not visit the same bar twice.

The first step will be to request all venues fulfilling the search query within a large radius from the city centre (more than 500m, more like 5km). For each venue we get latitude, longitude, and distance (from the latitude and longitude specified in the request), thus we can create a map of all venues(nodes).

Next is to calculate which venues/nodes are within the specified distance (500 m or other if that works better) from eachother and thus are within walking distance/share an edge. This will also be illustrated on a map.

The last part is to find the path with the most venues/nodes and then illustrate it.

## **Data**
We'll use the keywords: 'name', 'lat', 'lng', 'distance' from the Foursquare API when searching for a specific type of venue.

The initial query will be for lat:59.331668, long:18.060226, which is T-Centralen in the Stockholm city centre. One also specify a range. In the initial query this will be set to approx 5km to encompass all bars within the city centre.

The response will be saved in a dataframe and parsed so that each venue will be a node.

Then a search query(with input of the 'lat' and 'lng' keywords) will be done for each venue to see which other venues are within the "walking distance" range of about 500m (the 'distance' keyword). These will be the edges for our graph and saved in a new dataframe with nodes and edges.

## **Methodology**
At the onset of the project a few prerequisites were given, one being that one should use the Foursquare API.
Using the Foursquare API and doing something interesting and new and not creating a very big project, I concluded that I'd solve the enigma of doing a Eulerian walk across all bars in Stockholm.

## **Results**

## **Discussion**

## **Conclusion**
