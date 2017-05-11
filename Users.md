### Route Name
Users

### Route URL

    /api/users

### Description & Usage
This route supplies a list of metasmoke users, optionally filtered by role.

You can use the `per_page` query string parameter to adjust how many results you get, up to a maximum of 100.

The `has_more` field in the response indicates if there are more results available than have been returned in this result set; use the `page` query string parameter to get the next page of results. `?page=1` will return the first page; `?page=2` the second, and so on.

Adding the option `role` query string parameter and providing one of the available metasmoke roles will filter the list of users that are returned. Currently, the available roles are:

 - reviewer
 - admin
 - code_admin
 - developer
 - flagger
 - core

### Example
**Request:**

    GET /api/users HTTP/1.1

**Response:**

    {
      "items": [
        {
            "id": 1,
            "username": "Undo",
            "stackexchange_chat_id": 73046,
            "meta_stackexchange_chat_id": 215468,
            "stackoverflow_chat_id": 1849664,
            "stack_exchange_account_id": 1703573
        },
      ],
      "has_more": true
    }