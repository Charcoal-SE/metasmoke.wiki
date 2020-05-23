## Q: Why is search broken?
**A: It's not.**

You're probably here because you're wondering why you got results that didn't include the search term you used. This is a limitation of MySQL. A significant proportion of our corpus of posts include special characters, non-ASCII text, and in particular CJK (Chinese, Japanese, Korean) text. [MySQL is unable to parse these in a FULLTEXT index](https://dev.mysql.com/doc/refman/8.0/en/fulltext-restrictions.html), which is what search uses for the body field by default.

## Q: What's the LIKE checkbox for?
**A: see above.**

The LIKE checkbox is there for cases in which you're not convinced you got the correct results from a default search. You can use this to ask MySQL to use a LIKE operator instead of searching by FULLTEXT index. Bear in mind that your search query will perform _significantly_ slower.