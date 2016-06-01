### Route Name
Posts by ID

### Route URL

    /api/posts/:ids

### Description & Usage
This route allows you to retrieve data about posts by specifying their IDs. Replace `:ids` in the URL with a semicolon-delimited list of metasmoke post IDs, and all database fields on each post object will be returned.

Available fields are:

    t.string   "title"
    t.text     "body",                   limit: 65535
    t.string   "link"
    t.datetime "post_creation_date"
    t.datetime "created_at"
    t.datetime "updated_at"
    t.integer  "site_id"
    t.string   "user_link"
    t.string   "username"
    t.text     "why",                    limit: 65535
    t.integer  "user_reputation"
    t.integer  "score"
    t.integer  "upvote_count"
    t.integer  "downvote_count"
    t.integer  "stack_exchange_user_id"
    t.boolean  "is_tp",                                default: false
    t.boolean  "is_fp",                                default: false

### Example
**Request:**

    GET /api/posts/20191;20192

**Response:**

*TBC*