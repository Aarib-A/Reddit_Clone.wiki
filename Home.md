Welcome to the Reddit_Clone wiki!

Regarding Posting microservice:
requirement 1 - create new Post  [FAILED]


`curl -i -X POST -H "Content-Type: application/json" -d '{"post_id" : 1, "owner_name" : "Just some guy", "post_title" : "Relatable to every weeb", "post_body" : "Darth Vader: Your feelings for her are not real.\nStarkiller: THEY ARE TO ME.", "owner_id" : 9000}' http://127.0.0.1:5000/r/weebs/submit

Reddit_Clone/reddit_clone.py", line 113, in preparing_reddite_post
    row_id = insert_into_posts(conn, tupl)
  File "/mnt/c/Users/AR-LEGION-LAPTOP/Documents/GitHub/Reddit_Clone/reddit_clone.py", line 75, in insert_into_posts
    cur.execute(sql, task)
sqlite3.OperationalError: disk I/O error`
