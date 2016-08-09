### Route Name
Create Feedback

### Route URL

    POST /api/w/post/:id/feedback

### Description & Usage

This route allows an app to submit feedback through the API. There must be a metasmoke user logged in when the route is requested; requests to any write route without a user logged in will result in a 401 Unauthorized response. There is no OAuth solution offered; you simply need to send your users to `/users/sign_in` so that they can sign in.

Specify the feedback type being added by using the `type` parameter. The `:id` parameter in the URL should be replaced with the metasmoke ID of the post; use the [posts by URL](https://github.com/Charcoal-SE/metasmoke/wiki/Posts-by-URL) route to get the metasmoke ID if you don't already have it.

> **Heads up:** sending *any* type of positive feedback using this route will additionally blacklist the user with SmokeDetector.

This route will return all feedback on the post targeted once it has completed adding the new feedback.

### Example
**Request:**

    HTTP/1.1 POST /api/w/post/20191/feedback?type=tpu-

**Response:**

    [
        {
            "id":16657,
            "message_link":null,
            "user_name":"Ferrybig",
            "user_link":null,
            "feedback_type":"tpu-",
            "post_id":20191,
            "post_link":"//drupal.stackexchange.com/questions/193526",
            "user_id":null,
            "is_invalidated":false,
            "invalidated_by":null,
            "invalidated_at":null,
            "chat_user_id":null,
            "created_at":null,
            "updated_at":null
        },
        {
            "id":16662,
            "message_link":null,
            "user_name":"JamesENL",
            "user_link":null,
            "feedback_type":"tpu-",
            "post_id":20191,
            "post_link":"//drupal.stackexchange.com/questions/193526",
            "user_id":null,
            "is_invalidated":false,
            "invalidated_by":null,
            "invalidated_at":null,
            "chat_user_id":null,
            "created_at":null,
            "updated_at":null
        }
    ]

(the response will also include the created feedback, which has been omitted here for brevity)