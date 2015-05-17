# /api/v0.1/
## /api/v0.1/users/
### GET /api/v0.1/users/
Gets a list of all users in this format:

    [
        {
            "id": 1,
            "username": "admin",
            "posts": [
                1,
                2
            ]
        }
        {
            "id": 2,
            "username": "test",
            "posts": [
                3,
                4
            ]
        }
    ]

### POST /api/v0.1/users/
Error, use the registration system instead.

### PUT /api/v0.1/users/
Error, why would you want to replace all users?

### DELETE /api/v0.1/users/
Error, if you delete all users then your own account will be broken.

## /api/v0.1/topics/
### GET /api/v0.1/topics/
Gets a brief list of all posts, or posts between ?min and ?max, e.g.

    /api/v0.1/posts/?min=10&max=30

In the format:

    {
        "post1": {
            "id": 1,
            "title": "Example Post",
            "replyCount": 54,
            "viewCount": 643,
            "lastPost": 43
        }
    }

### POST /api/v0.1/topics/
Adds a new topic with the specified parameters.

### PUT /api/v0.1/topics/
Error, can't bulk-edit topics.

### DELETE /api/v0.1/topics/
Deletes **every** topic.

## /api/v0.1/topics/:id
### GET /api/v0.1/topics/:id
Gets the specified topic in full detail, plus replies between min and max.

    {
        "firstPost": {
            "id": 412,
            "title": "Example Topic",
            "contents": "Blah, blah, blah, blah, blaaaaaaah.",
            "authorID": 4,
            "authorName": "Alice"
        },
        "replies": [
            "reply1": {
                "id": 414, 
                "contents": "Blah to you too!",
                "authorID": 7,
                "authorName": "Bob"
            }
        ]
    }
