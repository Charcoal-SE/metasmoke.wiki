### Route Name
Posts by Feedback

### Route URL

    /api/posts/feedback

### Description & Usage

This route provides a list of posts that have a specified feedback type on them. Specify the type of feedback by passing a valid feedback type (usually, one of `tpu-`, `fp-`, `naa-`, or `ignore-`, but there are other valid types) as the `type` query string parameter.

You can use the `per_page` query string parameter to adjust how many results you get, up to a maximum of 100.

The `has_more` field in the response indicates if there are more results available than have been returned in this result set; use the `page` query string parameter to get the next page of results. `?page=1` will return the first page; `?page=2` the second, and so on.