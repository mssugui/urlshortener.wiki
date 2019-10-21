Unless you change some configuration, this application is supposed to be running at:
```
http://localhost:8080/
```

To shorten your first URL, you should do a POST in http://localhost:8080/urls, with the following JSON request:
```
{
    "forwardURL": "http://www.google.com"
}
```

You will receive a JSON response similar to this one:
```
{
    "shortenedURL": "http://localhost:8080/44b438b8"
}
```

If you follow this shortenedURL, you will receive back the original URL you provided at the beginning.

In case you want to check the H2 in-memory database, you can do so.

Open http://localhost:8080/h2-console/
```
Database: jdbc:h2:mem:SHORTURLSDB
User: admin
Password: k5VHf77RdM
```