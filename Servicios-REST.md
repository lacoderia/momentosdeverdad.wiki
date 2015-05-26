#General
##Response  
The response for all services is a JSON object with the following structure:  
- success = true or false
- result = if success is true, this contains the result object
- error = if success is false, this contains the error message  
Examples:  
    `{"success":true, "result":{}}`  
    `{"success":false, "error": "Some error"} ` 

#Services  
## Places  

### Available  
GET /places/available.json  
_http://localhost:3000/places/available.json_  
Get all the places that are marked as active  

Returns an array of place objects  
**Result data structure:**  
- place object  
    - id (integer)  
    - category (string)  
    - description (string)  
    - name (string)  
    - longitude (float)  
    - latitude (float)  
    - active (boolean)  
    - ratio (float)  

### Get by latitude and longitude  

GET /places/by_lat_long.json  
_http://localhost:3000/places/by_lat_long.json_  
Get the place(s) that are inside a place's radius  
**Parameters**  
- lat (float, query param required)  
- long (float, query param required)  

Returns an array of place objects, null if no match was found.  
**Result data structure:**  
- place object  
    - id (integer)  
    - category (string)  
    - description (string)  
    - name (string)  
    - longitude (float)  
    - latitude (float)  
    - active (boolean)  
    - ratio (float)  

## Stories  
### Get by place id    
GET /stories/by_place.json?place_id=ID
_http://localhost:3000/stories/by_place.json?place_id=ID_  
Gets stories by place  
**Parameters:**  
- place_id (integer, required)  

Returns an array of story objects  
**Result data structure:**  
- story object
    - id (integer)  
    - place_id (integer)
    - description (string)  
    - vote_plus (integer)  
    - vote_minus (integer)  
    - active (boolean)  
    - picture (string)  
    - author_name (string)  
    - author_email (string)  

### Mark story 
POST /stories/ID/mark.json  
_http://localhost:3000/stories/ID/mark.json_  
Marks a story as true or false, increasing its _vote_plus_ or _vote_minus_ value  
**URL Parameters:**  
- ID: story's id (integer)   

**Body Parameters:**  
- real: true or false (string)  

Returns the updated story object  
**Result data structure:**  
- story object
    - id (integer)  
    - place_id (integer)
    - description (string)  
    - vote_plus (integer)  
    - vote_minus (integer)  
    - active (boolean)  
    - picture (string)  
    - author_name (string)  
    - author_email (string)  

### Create story 
POST /stories.json  
_http://localhost:3000/stories.json_  
Creates a story  

**Body Parameters:**  
- story object  
    - place_id (integer, required)  
    - description (text, required)  
    - picture (picture base 64 object, required)  
    - user_attributes (user object, required)  
          - name (string, required)  
          - email (string, required)  

Returns a story object  
**Result data structure:**  
- story object
    - id (integer)  
    - place_id (integer)  
    - description (string)  
    - vote_plus (integer)  
    - vote_minus (integer)  
    - picture object
        - uid (string)  
        - source (complete URL - string)  
    - user object  
        - id (integer)  
        - name (string)  
        - email (string)  