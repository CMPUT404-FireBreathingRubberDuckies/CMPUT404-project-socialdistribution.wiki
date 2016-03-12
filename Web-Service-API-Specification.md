**A nice version of this documentation can be found at: https://rawgit.com/CMPUT404-FireBreathingRubberDuckies/CMPUT404-project-socialdistribution/master/api_documentation/socialp2papi.html**

Our web application is at http://socialp2p.herokuapp.com/ and the api at http://socialp2p.herokuapp.com/api/

These are the API endpoints:

**Endpoint**

`/api/author`

**Sample Request:**

`GET /api/author`

**Sample Response:**

```json
[
    {
        "id": "523a3adc-8419-4c07-9eef-fe86a6c2e801",
        "host": "http://socialp2p.herokuapp.com/",
        "displayname": "adam",
        "url": "http://socialp2p.herokuapp.com/api/author/523a3adc-8419-4c07-9eef-fe86a6c2e801",
        "friends": [
            {
                "id": "a727114f-6873-4e10-85a0-5ced9d88b1b7",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "ivan",
                "url": "http://socialp2p.herokuapp.com/api/author/a727114f-6873-4e10-85a0-5ced9d88b1b7"
            },
            {
                "id": "f00736c9-63ae-4539-8ba2-4f5a22631110",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "mary",
                "url": "http://socialp2p.herokuapp.com/api/author/f00736c9-63ae-4539-8ba2-4f5a22631110"
            }
        ]
    },
    {
        "id": "f00736c9-63ae-4539-8ba2-4f5a22631110",
        "host": "http://socialp2p.herokuapp.com/",
        "displayname": "mary",
        "url": "http://socialp2p.herokuapp.com/api/author/f00736c9-63ae-4539-8ba2-4f5a22631110",
        "friends": [
            {
                "id": "a727114f-6873-4e10-85a0-5ced9d88b1b7",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "ivan",
                "url": "http://socialp2p.herokuapp.com/api/author/a727114f-6873-4e10-85a0-5ced9d88b1b7"
            },
            {
                "id": "523a3adc-8419-4c07-9eef-fe86a6c2e801",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "adam",
                "url": "http://socialp2p.herokuapp.com/api/author/523a3adc-8419-4c07-9eef-fe86a6c2e801"
            }
        ]
    }
]
```


**Endpoint**

`/api/author/<author-id>`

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

**Endpoint**

`/api/posts`

**Sample Request**

`GET /api/posts`

**Sample Response**

```json
[
    {
        "id": "7f0996d2-def2-424e-94f7-9b1c323d39cb",
        "author": {
            "id": "a727114f-6873-4e10-85a0-5ced9d88b1b7",
            "host": "http://socialp2p.herokuapp.com/",
            "displayname": "ivan",
            "url": "http://socialp2p.herokuapp.com/api/author/a727114f-6873-4e10-85a0-5ced9d88b1b7"
        },
        "published": "2016-03-11T06:24:51.481828Z",
        "content_type": "text/plain",
        "title": "First!",
        "content": "My first post, woohoo!"
    },
    {
        "id": "94136a58-cb72-41c0-93e6-30c6ec578052",
        "author": {
            "id": "a169ea75-0746-47fe-b52f-e424c94da2cc",
            "host": "http://socialp2p.herokuapp.com/",
            "displayname": "john",
            "url": "http://socialp2p.herokuapp.com/api/author/a169ea75-0746-47fe-b52f-e424c94da2cc"
        },
        "published": "2016-03-11T06:24:10.117472Z",
        "content_type": "text/plain",
        "title": "Newbie",
        "content": "I'm new here!"
    }
]
```

**Endpoint**

`/api/posts/<post-id>`

**Sample Request:**

`GET /api/posts/7f0996d2-def2-424e-94f7-9b1c323d39cb`

**Sample Response:**

```json

{
    "id": "7f0996d2-def2-424e-94f7-9b1c323d39cb",
    "author": {
        "id": "a727114f-6873-4e10-85a0-5ced9d88b1b7",
        "host": "http://socialp2p.herokuapp.com/",
        "displayname": "ivan",
        "url": "http://socialp2p.herokuapp.com/api/author/a727114f-6873-4e10-85a0-5ced9d88b1b7"
    },
    "published": "2016-03-11T06:24:51.481828Z",
    "content_type": "text/plain",
    "title": "First!",
    "content": "My first post, woohoo!"
}
```


`PUT /api/author/<author-id>`

`DELETE /api/author/<author-id>`

`GET /api/friendrequest`

`POST /api/friendrequest`