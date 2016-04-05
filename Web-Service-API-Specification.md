Our web application is at http://socialp2p.herokuapp.com/ and the api at http://socialp2p.herokuapp.com/api/

These are the API endpoints:

# Authors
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

# Posts

**Endpoint**

`/api/posts`

**Sample Request**

`GET /api/posts`

**Sample Response**

```json
{
    "count": 2,
    "query": "posts",
    "size": 50,
    "posts": [
        {
            "id": "dec377fb-088b-45b3-848b-59dc83b34bea",
            "author": {
                "id": "b160f931-8283-4968-b755-23aaf52d0aff",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "xiaohui",
                "url": "http://socialp2p.herokuapp.com/api/author/b160f931-8283-4968-b755-23aaf52d0aff"
            },
            "published": "2016-03-11T05:26:42.729902Z",
            "content_type": "text/plain",
            "content": "I love SFO!",
            "title": "",
            "visibility": "PUBLIC",
            "comments": [],
            "count": 0
        },
        {
            "id": "2cc236d4-a9b2-4ca2-836e-1d165285d368",
            "author": {
                "id": "b160f931-8283-4968-b755-23aaf52d0aff",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "xiaohui",
                "url": "http://socialp2p.herokuapp.com/api/author/b160f931-8283-4968-b755-23aaf52d0aff"
            },
            "published": "2016-03-11T05:28:50.472601Z",
            "content_type": "text/plain",
            "content": "LOL",
            "title": "",
            "visibility": "PUBLIC",
            "comments": [],
            "count": 0
        }
    ],
    "next": null,
    "previous": null
}
```

**Endpoint**

`/api/posts/<post-id>`

**Sample Request:**

`GET /api/posts/7f0996d2-def2-424e-94f7-9b1c323d39cb`

**Sample Response:**

```json
{
    "posts": [
        {
            "id": "29ead42b-280b-4274-a2d2-71fad44a867b",
            "author": {
                "id": "8d31ad52-640b-47d5-b109-43a432dc3c53",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "ivan",
                "url": "http://socialp2p.herokuapp.com/api/author/8d31ad52-640b-47d5-b109-43a432dc3c53"
            },
            "published": "2016-03-16T23:08:37.802475Z",
            "content_type": "text/plain",
            "content": "This is a new post!",
            "title": "",
            "visibility": "PUBLIC",
            "comments": [
                {
                    "id": "d38fc481-510a-4140-be5f-510a008d9336",
                    "comment": "Hi Ivan",
                    "published": "2016-03-21 00:11:40.229267+00:00",
                    "author": {
                        "id": "b160f931-8283-4968-b755-23aaf52d0aff",
                        "host": "http://socialp2p.herokuapp.com/",
                        "displayname": "xiaohui",
                        "url": "http://socialp2p.herokuapp.com/api/author/b160f931-8283-4968-b755-23aaf52d0aff"
                    }
                }
            ],
            "count": 1
        }
    ],
    "count": 1,
    "query": "posts"
}
```

**Endpoint**

`/api/posts/<post-id>/comments`

**Sample Request:**

`GET /api/posts/18270ead-bada-46bd-9965-ebd211215d69/comments/`

**Sample Response:**

```json
{
    "count": 1,
    "next": null,
    "comments": [
        {
            "id": "cbff8a1d-6c96-441d-b8da-536d69e917c2",
            "comment": "Very nice post!",
            "published": "2016-04-05 05:33:56.912017+00:00",
            "author": {
                "id": "ece60213-2b53-4537-85da-789f97485f80",
                "host": "http://socialp2p.herokuapp.com/",
                "displayname": "alex",
                "url": "http://socialp2p.herokuapp.com/api/author/ece60213-2b53-4537-85da-789f97485f80"
            }
        }
    ],
    "query": "comments",
    "size": 50,
    "previous": null
}
```

# Friends

**Endpoint**

`/api/friends/<author-id>`

**Sample Request:**

`GET /api/friends/eafe91ca-822d-4aa8-9371-242009ebc9eb/`

**Sample Response:**
```json
{
    "query": "friends",
    "uuid": "eafe91ca-822d-4aa8-9371-242009ebc9eb",
    "authors": [
        "02976601-e55f-47c7-85fd-c14ae9f29383"
    ]
}
```

**Endpoint**

`/api/friendrequest`

**Sample Request:**

```
POST /api/friendrequest

{
    "query":"friendrequest",
    "author": {
        "id":"eafe91ca-822d-4aa8-9371-242009ebc9eb",
        "host":"http://socialp2p.herokuapp.com/",
        "displayName":"b160f931-8283-4968-b755-23aaf52d0aff",
        "url":"http://socialp2p.herokuapp.com/api/author/b160f931-8283-4968-b755-23aaf52d0aff"
    },
    "friend": {
        "id":"8d31ad52-640b-47d5-b109-43a432dc3c53",
        "host":"http://socialp2p.herokuapp.com/",
        "displayName":"ivan",
        "url":"http://socialp2p.herokuapp.com/api/author/8d31ad52-640b-47d5-b109-43a432dc3c53"
}
```