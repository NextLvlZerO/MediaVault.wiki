# Media

### Objects

- **Media:**
```json 
{
  "id": "<backend_id>",
  "type": "<type>",
  "title": "<title>",
  "details": "<details>",
  "poster": "<poster url (base64 mögl, aber weniger sinnvoll)>",
  "rating": "<rating>",
  "amount": "<Anzahl der verfügbaren Kopien>"
}
```

--- 

### /api/v1/media/movies/best-rated?page="number of page"&page-size="size of page" [GET]
- route that returns best <amount> rated movies
- **return**:
```
[Media, ...]
```

---


### /api/v1/media/movies/all?page="number of page"&page-size="size of page" [GET]
- route that returns movies
- **return**:
```
[Media, ...]
```


---

### /api/v1/media/series/all?page="number of page"&page-size="size of page" [GET]
- route that returns series
- **return**:
```
[Media, ...]
```

---


### /api/v1/media/search?query="mediatitle" [GET]
- route that returns 1-5 items with matching query title (maybe just check for substring)
- **return**:
```
[Media, ...]
```

---

# Item

### /api/v1/media/item/"id" [GET]
- route that returns details for media item
- **return**: 
```json
{
  "id": "<backend_id>",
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


### /api/v1/media/{id}/reviews [GET]
- route that returns all reviews for media item
- **return**:
```json
[
  {
    "user": "<username>",
    "title": "<review title>",
    "details": "<review body text>"
    "rating": "<Number 1-5>",
    "verified": "<user lent this item in the past ? true : false>"
  }, {}
]
```

---

### /api/v1/media/{id}/review/create/ [POST]
- route that puts new review
- **body**:
```json
{
  "user": "<username> won't be needed, cause username should be in jwt",
  "title": "<review title>",
  "details": "<review body text>",
  "rating": "<Number 1-5>"
}
```

---



# Watchlist

### /api/v1/user/"id"/watchlist [GET]
- route that returns user watchlist
- **return**:
```
[Media, ...]
```

---

### /api/v1/user/"id"/watchlist?media-id="media item id" [PUT]
- route that adds or removes media item from watchlist (isOnWatchlist ? remove : add)

---

# History

### /api/v1/user/"id"/history [GET]
- route that returns user lend history
- *media items should be dynamically added to the history when lent*
- **return**:
```
[Media, ...]
```
---

### /api/v1/user/"id"/currently-lending [GET]
- route that returns currently lending media
- **return**:
```
[Media, ...]
```

---

### /api/v1/user/"id"/expand?media-id="id for media item" [POST]
- route that lets the user expand the lending time for an item he is currently lending (needs to be checked via backend :)

---

# Login

### /api/v1/login [GET]
- route that returns 200 and jwt cookie if credentials match
- **body**:
```json
{
  "username": "<username>",
  "password": "<password hash>"
}
```

---

### /api/v1/register [POST]
- route that returns 200 if credentials can be registered
- **body**:
```json
{
  "username": "<username>",
  "password": "<password hash>"
}
```


