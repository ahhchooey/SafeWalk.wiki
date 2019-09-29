### `intersections`
+ `GET /api/intersections/all`
    * This route accepts a query object that contains information about the start and end locations.
    * It then runs these locations through variations of Dijkstra's in order to generate a list node paths.
    * Then it runs the node paths through Mapbox's directions API.
    * Returns an object that has a keys of generated routes with corresponding values. The corresponding values are also objects that contain two keys, directions and route. Both of these keys have associated values of arrays. Directions relates to an array of objects that holds information on the turn-by-turn directions, and the distance and duration to the next intersection. Route relates to and array of arrays, each containing the longitude and latitude of the intersection.
