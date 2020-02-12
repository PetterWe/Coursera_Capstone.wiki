**Excerpt from the Foursquare response, searching for a specific venue category**:

`'meta': {'code': 200, 'requestId': '5e4319d677af03001b2201fa'},`\n
 `'response': {'venues': [{'id': '518abaa7498ef1e5955b5549',`\n
    `'name': 'NYCxDESIGNxCOCKTAIL',`\n
    `'location': {'address': '250 Greenwich St',`\n
     `'lat': 40.712897,`\n
     `'lng': -74.012532,`
     `'labeledLatLngs': [{'label': 'display',`
       `'lat': 40.712897,`
       `'lng': -74.012532}],`
     `'distance': 329,`

We'll use the keywords: 'name', 'lat', 'lng', 'distance'


The initial query will be for lat:59.331668, long:18.060226, which is T-Centralen in the Stockholm city centre. 
One also specify a range. In the initial query this will be set to approx 5km to encompass all bars within the city centre. 
The response will be saved in a dataframe and parsed so that each venue will be a node.
Then a search query(with input of the 'lat' and 'lng' keywords) will be done for each venue to see which other venues are within the "walking distance" range of about 500m (the 'distance' keyword). These will be the edges for our graph and saved in a new dataframe with nodes and edges.

