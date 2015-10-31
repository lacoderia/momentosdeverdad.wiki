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

### Get nearest by latitude and longitude  

GET /places/nearest_by_lat_long.json  
_http://localhost:3000/places/nearest_by_lat_long.json_  
Get the nearest places from a lat, long coordinate
**Parameters**  
- lat (float, query param required)  
- long (float, query param required)  

Returns an array of place objects, null ONLY if no places are saved in the database.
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
### Get by story id  
GET /stories/ID.json  
_http://localhost:3000/stories/ID.json_  
Gets stories by id  
**Parameters:**  
- ID (integer, required)  

**Result data structure:**  
- story object
    - id (integer)  
    - description (string)  
    - vote_plus (integer)  
    - vote_minus (integer)  
    - active (boolean)  
    - picture (string)  
    - author_name (string)  
    - author_email (string)  
    - place (object):  
        - id (integer)  
        - description (string)  
        - name (string)  
        - longitude (float)  
        - latitude (float)  
        - ratio (float) 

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

## Facebook  
### Setup  
Add the following script after the opening _<body>_ tag on each page you want to load it:  
`window.fbAsyncInit = function() {`  
    `FB.init({`  
      `appId      : '907881252606673',`  
      `xfbml      : true,`  
      `version    : 'v2.3'`  
    `});`  
  `};`  
  
  `(function(d, s, id){`  
     `var js, fjs = d.getElementsByTagName(s)[0];`  
     `if (d.getElementById(id)) {return;}`  
     `js = d.createElement(s); js.id = id;`  
     `js.src = "//connect.facebook.net/en_US/sdk.js";`  
     `fjs.parentNode.insertBefore(js, fjs);`  
   `  }(document, 'script', 'facebook-jssdk'));`  
  
### Share on Facebook  
Use the following JS function:  
`function shareFB() {`  
  `FB.ui({`  
    `method: 'feed',`  
    `name: Name,`  
    `caption: Caption,`  
    `description: Description,`  
    `link: URL`,  
    `picture: Picture`,  
  `}, function(response){`    
  `});`
`}`

**Parameters:**  
- Name: Momentos de Verdad: + Venue's name (string)  
- Caption: Use author's name (string)  
- Description: Use story's description (string)  
- URL: Use story's URL. (string)  
- Picture: Use story's picture URL (string)  