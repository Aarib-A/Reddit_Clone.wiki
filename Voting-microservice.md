Requirmetent 1 - Upvote a post [PASSED]
```
curl -i http://127.0.0.1:5000/r/gaming/posts/1200/comments
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 996
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:39:52 GMT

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
```
 curl -i -X PUT http://127.0.0.1:5000/r/gaming/posts/1200/karma/**increment**
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 996
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:41:21 GMT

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
    "karma": 2,
    "owner_name": "Just some guy",
    "post_body": "the original COD:MW is still alot better than the reboot.",
    "post_id": 1200,
    "post_title": "Good taste",
    "upvotes": 2
  }
}
```

Requirmetent 2 - Downvote a post [PASSED]
```
curl -i http://127.0.0.1:5000/r/gaming/posts/1200/comments
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 996
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:46:24 GMT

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
    "karma": 3,
    "owner_name": "Just some guy",
    "post_body": "the original COD:MW is still alot better than the reboot.",
    "post_id": 1200,
    "post_title": "Good taste",
    "upvotes": 3
  }
}
```
```
curl -i -X PUT http://127.0.0.1:5000/r/gaming/posts/1200/karma/****decrement****
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 996
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:46:56 GMT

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
    "downvotes": 1,
    "karma": 2,
    "owner_name": "Just some guy",
    "post_body": "the original COD:MW is still alot better than the reboot.",
    "post_id": 1200,
    "post_title": "Good taste",
    "upvotes": 3
  }
}
```
requirement 3 - Report the number of upvotes and downvotes for a post

```
curl -i http://127.0.0.1:5000/r/gaming/posts/1200/comments
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 996
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:57:28 GMT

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
    **"downvotes": 1,**
    **"karma": 2,**
    "owner_name": "Just some guy",
    "post_body": "the original COD:MW is still alot better than the reboot.",
    "post_id": 1200,
    "post_title": "Good taste",
    **"upvotes": 3**
  }
}
```

requirement 4 -List the n top-scoring posts to any community
```
curl -i http://127.0.0.1:5000/r/all
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 1078
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 21:59:56 GMT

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
      "downvotes": 1,
      "karma": 2,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 3
    },
    {
      "Owner_ID": 9000,
      "comm_name": "weebs",
      "date": "2020-03-09 21:33:24.130711",
      "downvotes": 0,
      "karma": 1,
      "owner_name": "Just some guy",
      "post_body": "Darth Vader: Your feelings for her are not real.\nStarkiller: THEY ARE TO ME.",
      "post_id": 737,
      "post_title": "Relatable to every weeb",
      "upvotes": 1
    }
  ]
}
```

requirment 5 - Given a list of post identifiers, return the list sorted by score

```
curl -i -X GET http://127.0.0.1:5000/sort?list=1200,787
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 696
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 22:09:00 GMT

{
  "results": [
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
      "downvotes": 1,
      "karma": 2,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 3
    }
  ]
}
```
```
curl -i -X POST -H "Content-Type: application/json" -d '{"list": [1200, 787]}' http://127.0.0.1:5000/sort
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 696
Server: Werkzeug/1.0.0 Python/3.6.9
Date: Mon, 09 Mar 2020 22:26:27 GMT

{
  "results": [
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
      "downvotes": 1,
      "karma": 2,
      "owner_name": "Just some guy",
      "post_body": "the original COD:MW is still alot better than the reboot.",
      "post_id": 1200,
      "post_title": "Good taste",
      "upvotes": 3
    }
  ]
}
```