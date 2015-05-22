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
