Everybody knows that when you are out with friends the hardest part of the evening is to decide where to go. 
Also you do not want to go too far from where you are, since that will dampen the mood of your rare night out. 
Since you are not out too often you really want to make the most of the night.

So, using the Foursquare API and 'Cocktail' (or 'beer' or what seems most interesting...) as search query I'll find the path through Stockholm,Sweden, where you have to walk the shortest path between bars (radius 500m) and still visit the most or all of the bars in the Foursquare API response and not visit the same bar twice.

The first step will be to request all venues fulfilling the search query within a large radius from the city centre (more than 500m, more like 5km). For each venue we get latitude, longitude, and distance (from the latitude and longitude specified in the request), thus we can create a map of all venues(nodes).

Next is to calculate which venues/nodes are within the specified distance (500 m or other if that works better) from eachother and thus are within walking distance/share an edge. This will also be illustrated on a map.

The last part is to find the path with the most venues/nodes and then illustrate it (and perhaps try it IRL...?). This algorithm can then be applied to other cities as well (there seems to be about 60 hits in Stockholm for the Foursquare API, which is far from all bars, thus Foursquare would not be the optimal choice of API really), but we'll see if there is time to do this. It might be that I need to find some other location with more hits if there are not enough bars returned from Foursquare.
We'll probably use Dijkstras algorithm to calculate the path
https://medium.com/apprentice-journal/the-graph-theory-an-introduction-in-python-5906d5be0e4b

This is similar to the "Seven Bridges of Königsberg" problem, although with a lot more "bridges"...
We'll see how this goes...

https://en.wikipedia.org/wiki/Seven_Bridges_of_K%C3%B6nigsberg