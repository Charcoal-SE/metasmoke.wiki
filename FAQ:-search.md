## Q: Why is search broken?
**A: It's not.**

There is a change to the MS search, and consequently, the search now behaves differently.

In the past, if one search `aaa bbb`, MS will return posts containing exactly `aaa bbb`. However, now we are using fulltext index, and MS will return posts containing *word* `aaa` **or** `bbb`. Think of it like Google. When you google `best spam in stackexchange`, Google may return `best spam posted on stackexchange`. If a post only contains the *word* `aaab` but neither `aaa` nor `bbb`, it will not be returned, even though `aaab` contains `aaa`.

Further more, there is a limitation of MySQL. A significant proportion of our corpus of posts include special characters, non-ASCII text, and in particular CJK (Chinese, Japanese, Korean) text. [MySQL is unable to parse these in a FULLTEXT index](https://dev.mysql.com/doc/refman/8.0/en/fulltext-restrictions.html), which is what search uses for the body field by default.

## Q: What's the LIKE checkbox for?
**A: see above.**

The LIKE checkbox is there if you want the old MS search behaviour back. You can use this to ask MySQL to use a LIKE operator instead of searching by FULLTEXT index. When you are validating a watch/blacklist rule, you should probably check this (or `regex` checkbox). Bear in mind that your search query will perform _significantly_ slower.