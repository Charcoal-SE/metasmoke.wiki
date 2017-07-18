### Route Name
Posts by ID

### Route URL

    /api/posts/:ids

### Description & Usage
This route allows you to retrieve data about posts by specifying their IDs. Replace `:ids` in the URL with a semicolon-delimited list of metasmoke post IDs, and all database fields on each post object will be returned.

You can use the `per_page` query string parameter to adjust how many results you get, up to a maximum of 100.

The `has_more` field in the response indicates if there are more results available than have been returned in this result set; use the `page` query string parameter to get the next page of results. `?page=1` will return the first page; `?page=2` the second, and so on.

### Example
**Request:**

    HTTP/1.1 GET /api/posts/20191;20192

**Response:**

    {
        "has_more": false,
        "items": [
            {
                "autoflagged": {
                    "flagged": false,
                    "names": [],
                    "users": []
                },
                "body": "<p>(spammy text, lots of it)</p>\n",
                "count_fp": 0,
                "count_naa": 0,
                "count_tp": 2,
                "deleted_at": null,
                "feedbacks": [
                    {
                        "feedback_type": "tpu-",
                        "user_name": "Meanie"
                    },
                    {
                        "feedback_type": "tpu-",
                        "user_name": "Eenie"
                    }
                ],
                "id": 20192,
                "is_fp": false,
                "is_naa": false,
                "is_tp": true,
                "link": "//askubuntu.com/questions/741932",
                "manual_flags": {
                    "users": []
                },
                "reason_weight": 196,
                "revision_count": 0,
                "site_id": 29,
                "stack_exchange_user_id": 15385,
                "title": "Spammy Title",
                "user_link": "//askubuntu.com/u/514570",
                "user_reputation": 1,
                "username": "Redacted User",
                "why": "Body - Position 781-797: example.com\nPost - Link at end: http://example.com/product-promotion/</a>"
            },
            {
                "autoflagged": {
                    "flagged": false,
                    "names": [],
                    "users": []
                },
                "body": "<p>(Another similar spam post)</p>\n",
                "count_fp": 0,
                "count_naa": 0,
                "count_tp": 2,
                "deleted_at": null,
                "feedbacks": [
                    {
                        "feedback_type": "tpu-",
                        "user_name": "Meanie"
                    },
                    {
                        "feedback_type": "tpu-",
                        "user_name": "Eenie"
                    }
                ],
                "id": 20191,
                "is_fp": false,
                "is_naa": false,
                "is_tp": true,
                "link": "//drupal.stackexchange.com/questions/193526",
                "manual_flags": {
                    "users": []
                },
                "reason_weight": 196,
                "revision_count": 0,
                "site_id": 86,
                "stack_exchange_user_id": 15384,
                "title": "This is Spammy Too",
                "user_link": "//drupal.stackexchange.com/u/58614",
                "user_reputation": 1,
                "username": "Redacted User",
                "why": "Body - Position 417-433: example.com\nPost - Link at end: http://example.com/product-promotion/</a>"
            }
        ]
    }