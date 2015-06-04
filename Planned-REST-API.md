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
Error, use /api/auth/register/

### PUT /api/v0.1/users/
Error, why would you want to replace all users?

### DELETE /api/v0.1/users/
Error, if you delete all users then your own account will be broken.

## /api/v0.1/topics/
### GET /api/v0.1/topics/
#### Synonyms
- GET /api/v0.1/topics/newest/ (ordered by most recent topic)
- GET /api/v0.1/topics/newestreplies/ (ordered like a typical forum, where replies cause topics to go to the top)


Gets a brief list of all posts, or ?limit posts offset ?offset from the 1st item e.g.

    /api/v0.1/posts/?limit=50&offset=100

In the format:

    [
        {
            "id": 1,
            "title": "Test",
            "tag_ids": [
                1
            ],
            "author": 1,
            "author_name": "admin",
            "contents": "Hi!",
            "post_date": "2015-05-17T15:15:15.555555Z",
            "edit_date": null,
            "reply_count": 6
        }
    ]

### POST /api/v0.1/topics/
Adds a new topic with the specified parameters.

    {
        "title": "Title",
        "contents": "Message",
        "tag_ids": [
            1
        ]
    } 

### PUT /api/v0.1/topics/
Error, can't bulk-edit topics.

### DELETE /api/v0.1/topics/
Deletes **every** topic.

## /api/v0.1/topics/:id/
### GET /api/v0.1/topics/:id/
Gets the specified topic in full detail (same format as /api/v0.1/topics/ but without the surrounding [], and only 1 value will be returned)

### POST /api/v0.1/topics/:id/
Error

### PUT /api/v0.1/topics/:id/
Edits the topic (provided you have permissions). Takes same parameters as POST /api/v0.1/topics/.

### DELETE /api/v0.1/topics/:id/
Deletes the topic.

## /api/v0.1/topics/:id/replies/
### GET /api/v0.1/topics/:id/replies/
Gets all replies to topic :id, in format:

    [
        {
            "id": 104,
            "author": 1,
            "author_name": "admin",
            "contents": "test",
            "post_date": "2015-05-17T15:15:15.555555Z",
            "edit_date": null,
            "reply_to": 1
        }
    ]

### POST /api/v0.1/topics/:id/replies/
Adds new reply.

    {
        "contents": "Message"
    }

## /api/v0.1/posts/:id/
### GET /api/v0.1/posts/:id/
Gets post by ID.

    {
        "id": 104,
        "author": 1,
        "author_name": "admin",
        "contents": "Test",
        "post_date": "2015-05-17T15:15:15.555555Z",
        "edit_date": null,
        "reply_to": 1
    }

### PUT /api/v0.1/posts/:id/
Edits the post by ID, provided you have change_post permission. Same params at POST /api/v0.1/topics/:id/replies/

### DELETE /api/v0.1/posts/:id/
Deletes post by ID.

# Note
If ?limit and ?offset are specified, the list ([]) will be found in a slightly different place:

    {
        "count": 1,
        "next": null,
        "previous": null,
        "result": [

        ]
    }

The contents of that list will be as described previously.