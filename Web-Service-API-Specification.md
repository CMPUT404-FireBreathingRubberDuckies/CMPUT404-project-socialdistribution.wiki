**A nice version of this documentation can be found at: https://rawgit.com/CMPUT404-FireBreathingRubberDuckies/CMPUT404-project-socialdistribution/master/api_documentation/socialp2papi.html**

Our web application is at http://socialp2p.herokuapp.com/ and the api at http://socialp2p.herokuapp.com/api/

These are the API endpoints:

`GET /api/author`

**Endpoint**

`GET /api/author/<author-id>`

**Sample Request:**

`GET /api/author/44f22aa8-20f2-483d-92a1-8ff3d176fe8e`

**Sample Response:**

```json
{
    "id": "44f22aa8-20f2-483d-92a1-8ff3d176fe8e",
    "host": "http://socialp2p.herokuapp.com/",
    "displayname": "john",
    "url": "http://socialp2p.herokuapp.com/api/author/44f22aa8-20f2-483d-92a1-8ff3d176fe8e",
    "friends": []
}
```



`PUT /api/author/<author-id>`

`DELETE /api/author/<author-id>`

`GET /api/friendrequest`

`POST /api/friendrequest`

`GET /api/posts`