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

Starting with searching for all the bars and nightclubs, I found out that Foursquare returned a maximum of 50 responses. From that I concluded that there would not be a very good map. But later when I created the list of bars in close proximity, I got more responses. 
I used the iterrow() method, instead of the faster but more intricate asyncio library. It took about 1 minute to iterate through the bars and get all neighbours, which was OK. 
![](https://github.com/PetterWe/Coursera_Capstone/blob/master/Folium_bars_of_Stockholm.PNG)

Using the NetworkX library I created a graph out of the DataFrame with bars and used the inbuilt draw() method (which in turn use Matplotlib) to visualize the graph. It turned out that with the conditions there were several sub graphs.
I used only the biggest sub graph for the bar tour/Eulerian walk.
I used the Eulerize function to create a graph in which one can do a Eulerian walk (i.e. visit each node once and only once). The Eulerize function in NetworkX adds nodes so that it is possible to do a Eulerian walk. In this case that would correspond to duplicating some bars (i.e. visiting them more than once). 
But the doing the Eulerian walk with the Eulerian_circuit() function I got the ordered list of bars in order to create the Eulerian walk.
![](https://github.com/PetterWe/Coursera_Capstone/blob/master/nx_graph_subgraphs.PNG)
Using Folium is quite cumbersome and the documentation is very sparse when comparing with NetworkX and pandas/numpy/etc.
I used only the CircleMarker and the PolyLine functions, but it is hard to make sure the data is right and often times there is no error message but no map is displayed. In the future I might consider using something else.
But feeding the ordered list of bars from the Eulerian circuit with some tweaking into Folium I got the map I wanted.

## **Results**
I got the map I wanted, but with more time I might have tried to make it more user friendly.
![](https://github.com/PetterWe/Coursera_Capstone/blob/master/Folium_Eulerian_walk_of_bars.PNG)

## **Discussion**
The map included a lot more results than I first thought since I got more responses when iterating through the bars.
But there were a lot of results that I dubt are actual bars and missed some that I know are there. So the Foursquare dataset is not complete. With more time I might have run it against Google to compare.

In the final map there were some results I would have removed with time, since they did not really belong in the final set.


## **Conclusion**
Foursquare did not return all bars (and some bars that are not there) in Stockholm.

It was not possible to do a Eulerian walk through the bars returned by Foursquare.
 
The Eulerian walk was done by adding extra nodes, but I got a list and it is displayed on a map. With more time this could be done for other cities. And I think if I were to do it again, I'd start with iterating over the bars, since that seemed to give the best result.