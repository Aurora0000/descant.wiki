# /api/v0.1/
## /api/v0.1/users/
### GET /api/v0.1/users/
Gets a list of all users in this format:

    {
        "user1": {
            "id": 1,
            "groups": [1, 2, 3]
        },
        "user2": {
            "id": 2,
            "groups": [1]
        }
    }

### POST /api/v0.1/users/
Error, use the registration system instead.

### PUT /api/v0.1/users/
Error, why would you want to replace all users?

### DELETE /api/v0.1/users/
Error, if you delete all users then your own account will be broken.

## /api/v0.1/threads/
### GET /api/v0.1/threads/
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

### POST /api/v0.1/threads/
Adds a new thread with the specified parameters.

### PUT /api/v0.1/threads/
Error, can't bulk-edit threads.

### DELETE /api/v0.1/threads/
Deletes **every** thread.

## /api/v0.1/threads/:id
### GET /api/v0.1/threads/:id
Gets the specified thread in full detail, plus replies between min and max.

    {
        "firstPost": {
            "id": 412,
            "title": "Example Thread",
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
