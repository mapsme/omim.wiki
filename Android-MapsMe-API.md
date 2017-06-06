MapsMe app can handle following intents coming from external apps:

 * **Show a point on the map**
 * **Build a route** 

# Show the point on the map 

To show the point on the map you must send the intent with following parameters:

**Required**<br>
name: **action** - **com.mapswithme.maps.pro.action.SHOW_ON_MAP**<br>
name: **lat**; type: float - a latitude of the point<br>
name: **lon**; type: float - a longitude of the point<br>

# Build the route

To build the route you must send the intent with following parameters:

**Required**<br>
name: **action** - **com.mapswithme.maps.pro.action.BUILD_ROUTE**<br>
name: **lat_to**; type: float - a latitude of the end point<br>
name: **lon_to**; type: float - a longtitude of the end point<br>

**Optional**<br>
name: **lat_from**; type: float - a longitude of the start point<br>
name: **lon_from**; type: float - a longitude of the start point<br>  

**Note:** if the start point coordinates are not provided the current location will be considered as the start point.


   

