### You can get some statistics about the stored URLs.

**List the top N most requested shortened URLs**

* /statistics/mostRequested/:id
```
:id = [integer]
Lists the top :id most requested urls.
```
**List Shortened URLs with more hits than minHits**

* /statistics/higherThan?page=:id&pageSize=:id&minHits=:id
```
:id = [integer]
page = current page of pagination
pageSize = number of records in this page
minHits = minimum number of hits a Shortened URL should have be listed in this query.
```
**Total number of urls stored in database**
* /statistics/count

**List all URLs in the database**
* /statistics/list
```
Only a convenience method that I left available for debugging and learning purpose.
It should be removed from application when running for real.
```