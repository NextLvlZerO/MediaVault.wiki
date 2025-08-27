# Media

### Objects

- **Media:**
```json 
{
  "id": "<backend_id>",
  "type": "<type (movie/series)>",
  "title": "<title>",
  "details": "<details>",
  "poster": "<poster url (base64 mögl, aber weniger sinnvoll)>",
  "rating": "<rating>",
  "amount": "<Anzahl der verfügbaren Kopien>"
}
```

--- 

### [DONE] /api/v1/media/{type}/best-rated?page="number of page"&page-size="size of page" [GET]
- route that returns best <amount> rated movies/series
- **return**:
```
[Media, ...]
```

---


### [DONE] /api/v1/media/{type}/all?page="number of page"&page-size="size of page" [GET]
- route that returns movies/series
- **return**:
```
[Media, ...]
```


---

### [DONE] /api/v1/media/{type}/filter [POST]
- route that returns movies that pass filter
- **body**:
```json
[
  {
    "genre":[String, ...],
    "price":Double,
    "rating":Int
}
]
```

- **return**:
```
[Media, ...]
```

---

### [DONE] /api/v1/genre/all [GET]
- route that returns all genres supported 
- **return**:
```json
[
   {
    "id": "Number id",
    "title": "Genre title"
  },
]
```

---

### [DONE] /api/v1/media/search?query="mediatitle" [GET]
- route that returns 1-5 items with matching query title (maybe just check for substring)
- **return**:
```
[Media, ...]
```

---

# Item

### [DONE] /api/v1/media/item/"id" [GET]
- route that returns details for media item
- **return**: 
```json
{
  "type": "<type>",
  "title": "<title>",
  "details": "<details>",
  "poster": "<poster url (base64 mögl, aber weniger sinnvoll)>",
  "rating": "<rating>",
  "amount": "<Anzahl der verfügbaren Kopien>"
  "available": "<true/false>",
  "price": "<price>"
 }
```

---


### [DONE] /api/v1/media/{id}/reviews [GET]
- route that returns all reviews for media item
- **return**:
```json
[
  {
    "title": "<review title>",
    "details": "<review body text>",
    "rating": "<Number 1-5>",
    "verified": "<user lent this item in the past ? true : false>"
  }, {}
]
```

---

### [DONE] /api/v1/media/{id}/review/create [POST]
- route that puts new review
- **body**:
```json
{
  "title": "<review title>",
  "details": "<review body text>",
  "rating": <Number 1-5>
}
```

---



# Watchlist

### [DONE] /api/v1/user/{id}/watchlist [GET]
- route that returns user watchlist
- **return**:
```
[Media, ...]
```

---

### [DONE] /api/v1/user/{id}/media/{id}/watchlist [GET]
- route that returns if media is on watchlist

### [DONE] /api/v1/user/{id}/watchlist/media/{id} [PUT]
- route that adds or removes media item from watchlist (isOnWatchlist ? remove : add)

---

# History

### [DONE] /api/v1/history/user/{id}[GET]
- route that returns user lend history
- *media items should be dynamically added to the history when lent*
- **return**:
```
[Media, ...]
```
---

### [DONE] /api/v1/user/{id}/currently-lending [GET]
- route that returns currently lending media
- **return**:
```
[Media, ...]
```

---

# Login

### [DONE] /api/v1/login [GET]
- route that returns 200 and jwt cookie if credentials match
- **body**:
```json
{
  "username": "<username>",
  "password": "<password hash>"
}
```

---

### [DONE] /api/v1/register [POST]
- route that returns 200 if credentials can be registered
- **body**:
```json
{
  "username": "<username>",
  "password": "<password>"
}
```

---

# User


### Objects

- **User:**
```json 
{
  "id": "<backend_id>",
  "username": "<username>"
}
```

---

### [DONE] /api/v1/user/{id}/lend/media/{id} [POST]
- route that lets the user lend an item
- **body**: 
```json
{
  "days": "Number"
}
```
  
---

### [DONE] /api/v1/user/{id}/expand/media/{id} [PUT]
- route that lets the user expand the lending time for an item he is currently lending (needs to be checked via backend :)
- **body**: 
```json
{
  "days": "Number"
}
```

---

### [DONE] /api/v1/user/{id}/add-user/{id2} [POST]
- route that sends friend request to user (adds the ids to the request table)

---

### [DONE] /api/v1/user/{id}/remove-user/{id2} [PUT]
- route that removes friend

---

### [DONE] /api/v1/user/{id}/accept-user/{id2} [PUT]
- route that accepts friend request to user (adds the ids to the friends-with table, deletes ids from request table)

---


### [DONE] /api/v1/user/{id}/deny-user/{id2} [PUT]
- route that denies friend request to user (deletes ids from request table)

---

### [DONE] /api/v1/user/{id}/friends [GET]
- route that gets all friends of user
- **return**:
```json
["User", "User", "..."]
```

---

# Subscription

### /api/v1/subscription/types [GET]
-route that returns all subscription types
-**return**
```json
["SubscriptionType", "SubscriptionType", "..."]
```

---

### /api/v1/subscription/update/{type}/user/{id} [PUT]
- route that updates subscription

---

### /api/v1/subscription/cancel/user/{id} [PUT]
- route that cancels subscription

---

# Message

### [macht zer0] /api/v1/user/{id}/message/{id} [POST]
- **body**:
```json
{
   "message": "m",
}
```

---

### [macht zer0] /api/v1/user/{id}/message/{id} [GET]
- **return**:
```json
[
  Message, Message
]
```