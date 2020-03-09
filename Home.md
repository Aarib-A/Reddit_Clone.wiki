Welcome to the Reddit_Clone wiki!

Regarding Posting microservice:

requirement 1 - create new Post  [PASSED]


```
curl -i http://127.0.0.1:5000/r/all
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 694
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 20:50:48 GMT

{
  "posts": [
    {
      "Owner_ID": 1,
      "comm_name": "weebs",
      "date": "2020-03-08 01:54:47.039908",
      "downvotes": 1,
      "karma": 4,
      "owner_name": "Mike",
      "post_body": "BC Raphtalia is best waifu",
      "post_id": 787,
      "post_title": "Why Sheild Hero is good?",
      "upvotes": 5
    },
    {
      "Owner_ID": 9000,
      "comm_name": "gaming",
      "date": "2020-03-08 02:01:35.184508",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 1
    }
  ]
}
```
```
curl -i -X POST -H "Content-Type: application/json" -d '{"post_id" : 737, "owner_name" : "Just some guy", "post_title" : "Relatable to every weeb", "post_body" : "Darth Vader: Your feelings for her are not real.\nStarkiller: THEY ARE TO ME.", "owner_id" : 9000}' http://127.0.0.1:5000/r/weebs/submit
HTTP/1.0 302 FOUND
Content-Type: text/html; charset=utf-8
Content-Length: 263
Location: http://127.0.0.1:5000/r/weebs/posts/1200/comments
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 20:52:02 GMT

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2 Final//EN">
<title>Redirecting...</title>
<h1>Redirecting...</h1>
<p>You should be redirected automatically to target URL: <a href="/r/weebs/posts/1200/comments">/r/weebs/posts/1200/comments</a>.  If not click the link.
```
```
to targehttp://127.0.0.1:5000/r/all
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 1078
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 20:52:26 GMT

{
  "posts": [
    {
      "Owner_ID": 1,
      "comm_name": "weebs",
      "date": "2020-03-08 01:54:47.039908",
      "downvotes": 1,
      "karma": 4,
      "owner_name": "Mike",
      "post_body": "BC Raphtalia is best waifu",
      "post_id": 787,
      "post_title": "Why Sheild Hero is good?",
      "upvotes": 5
    },
    {
      "Owner_ID": 9000,
      "comm_name": "weebs",
      "date": "2020-03-09 20:52:02.503934",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "Darth Vader: Your feelings for her are not real.\nStarkiller: THEY ARE TO ME.",
      "post_id": 737,
      "post_title": "Relatable to every weeb",
      "upvotes": 1
    },
    {
      "Owner_ID": 9000,
      "comm_name": "gaming",
      "date": "2020-03-08 02:01:35.184508",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 1
    }
  ]
}
```


requirement 2 - deleting and existing Post [PASSED]
```
curl -i http://127.0.0.1:5000/r/all
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 1067
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 20:08:52 GMT

{
  "posts": [
    {
      "Owner_ID": 1,
      "comm_name": "weebs",
      "date": "2020-03-08 01:54:47.039908",
      "downvotes": 1,
      "karma": 4,
      "owner_name": "Mike",
      "post_body": "BC Raphtalia is best waifu",
      "post_id": 787,
      "post_title": "Why Sheild Hero is good?",
      "upvotes": 5
    },
    {
      "Owner_ID": 9000,
      "comm_name": "weebs",
      "date": "2020-03-08 01:57:45.491327",
      "downvotes": 0,
      "karma": 2,
      "owner_name": "Just some guy",
      "post_body": "There are not games starring Spike Speagle, we the fans demand it.",
      "post_id": 800,
      "post_title": "issues with anime games",
      "upvotes": 2
    },
    {
      "Owner_ID": 9000,
      "comm_name": "gaming",
      "date": "2020-03-08 02:01:35.184508",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 1
    }
  ]
}
```
```
 curl -i -X POST http://127.0.0.1:5000/r/post/800/del
HTTP/1.0 302 FOUND
Content-Type: text/html; charset=utf-8
Content-Length: 209
Location: http://127.0.0.1:5000/
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 20:16:04 GMT

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2 Final//EN">
<title>Redirecting...</title>
<h1>Redirecting...</h1>
<p>You should be redirected automatically to target URL: <a href="/">/</a>.  If not click the link.
```
```
 curl -i http://127.0.0.1:5000/r/all
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 694
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 20:16:26 GMT

{
  "posts": [
    {
      "Owner_ID": 1,
      "comm_name": "weebs",
      "date": "2020-03-08 01:54:47.039908",
      "downvotes": 1,
      "karma": 4,
      "owner_name": "Mike",
      "post_body": "BC Raphtalia is best waifu",
      "post_id": 787,
      "post_title": "Why Sheild Hero is good?",
      "upvotes": 5
    },
    {
      "Owner_ID": 9000,
      "comm_name": "gaming",
      "date": "2020-03-08 02:01:35.184508",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 1
    }
  ]
}
```

Requirment 3 - Retrieve an existing post [PASSED]
```
curl -i http://127.0.0.1:5000/r/gaming/posts/1200/comments
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 996
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 20:56:04 GMT

{
  "comments": [
    {
      "comment_body": "Ditto",
      "comment_id": 258164,
      "date": "2020-03-09 19:26:41.699580",
      "downvotes": 0,
      "karma": 1,
      "owner_id": 1,
      "parent_id": 134679,
      "post_id": 1200,
      "upvotes": 1
    },
    {
      "comment_body": "I wholly agree. You can't beat the originals. The orginal modern warfare series were part of my child hood. *exhale*, good times.",
      "comment_id": 134679,
      "date": "2020-03-09 19:23:26.603080",
      "downvotes": 0,
      "karma": 1,
      "owner_id": 124578,
      "parent_id": null,
      "post_id": 1200,
      "upvotes": 1
    }
  ],
  "post": {
    "Owner_ID": 9000,
    "comm_name": "gaming",
    "date": "2020-03-08 02:01:35.184508",
    "downvotes": 0,
    "karma": 1,
    "owner_name": "Just some guy",
    "post_body": "the original COD:MW is still alot better than the reboot.",
    "post_id": 1200,
    "post_title": "Good taste",
    "upvotes": 1
  }
}
```

requirement 4 - List the n most recent posts to a particular community [PASSED]
```
curl -i http://127.0.0.1:5000/r/weebs
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 727
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:00:48 GMT

{
  "results": [
    {
      "Owner_ID": 9000,
      "comm_name": "weebs",
      "date": "2020-03-09 20:52:02.503934",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "Darth Vader: Your feelings for her are not real.\nStarkiller: THEY ARE TO ME.",
      "post_id": 737,
      "post_title": "Relatable to every weeb",
      "upvotes": 1
    },
    {
      "Owner_ID": 1,
      "comm_name": "weebs",
      "date": "2020-03-08 01:54:47.039908",
      "downvotes": 1,
      "karma": 4,
      "owner_name": "Mike",
      "post_body": "BC Raphtalia is best waifu",
      "post_id": 787,
      "post_title": "Why Sheild Hero is good?",
      "upvotes": 5
    }
  ]
}
```

Requirement 5 - List the n most recent posts to any community [PASSED]
```
curl -i http://127.0.0.1:5000/
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 1078
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:03:23 GMT

{
  "posts": [
    {
      "Owner_ID": 9000,
      "comm_name": "weebs",
      "date": "2020-03-09 20:52:02.503934",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "Darth Vader: Your feelings for her are not real.\nStarkiller: THEY ARE TO ME.",
      "post_id": 737,
      "post_title": "Relatable to every weeb",
      "upvotes": 1
    },
    {
      "Owner_ID": 9000,
      "comm_name": "gaming",
      "date": "2020-03-08 02:01:35.184508",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 1
    },
    {
      "Owner_ID": 1,
      "comm_name": "weebs",
      "date": "2020-03-08 01:54:47.039908",
      "downvotes": 1,
      "karma": 4,
      "owner_name": "Mike",
      "post_body": "BC Raphtalia is best waifu",
      "post_id": 787,
      "post_title": "Why Sheild Hero is good?",
      "upvotes": 5
    }
  ]
}
```

requirment 6 - List the n most recent posts to any community [PASSED]
```
 curl -i http://127.0.0.1:5000/
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 1078
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:03:23 GMT

{
  "posts": [
    {
      "Owner_ID": 9000,
      "comm_name": "weebs",
      "date": "2020-03-09 20:52:02.503934",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "Darth Vader: Your feelings for her are not real.\nStarkiller: THEY ARE TO ME.",
      "post_id": 737,
      "post_title": "Relatable to every weeb",
      "upvotes": 1
    },
    {
      "Owner_ID": 9000,
      "comm_name": "gaming",
      "date": "2020-03-08 02:01:35.184508",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 1
    },
    {
      "Owner_ID": 1,
      "comm_name": "weebs",
      "date": "2020-03-08 01:54:47.039908",
      "downvotes": 1,
      "karma": 4,
      "owner_name": "Mike",
      "post_body": "BC Raphtalia is best waifu",
      "post_id": 787,
      "post_title": "Why Sheild Hero is good?",
      "upvotes": 5
    }
  ]
}
```

