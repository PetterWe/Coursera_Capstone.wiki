Everybody knows that when you are out with friends the hardest part of the evening is to decide where to go. 
Also you do not want to go too far from where you are, since that will dampen the mood of your rare night out. 
Since you are not out too often you really want to make the most of the night.

So, using the Foursquare API and 'Cocktail' (or 'beer' or what seems most interesting...) as search query I'll find the path through Stockholm,Sweden, where you have to walk the shortest path between bars (radius 500m) and still visit the most or all of the bars in the Foursquare API
response and not visit the same bar twice.

The first step will be to request all venues fulfilling the search query within a large radius from the city centre (more than 500m,
more like 5km).

This is similar to the "Seven Bridges of Königsberg" problem, although with a lot more options...
We'll see how this goes...