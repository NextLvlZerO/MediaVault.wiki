# Media

### Objects

- **Media:**
```json 
{
  "type": "<type>",
  "title": "<title>",
  "details": "<details>",
  "poster": "<poster url (base64 mögl, aber weniger sinnvoll)>",
  "rating": "<rating>",
  "amount": "<Anzahl der verfügbaren Kopien>"
}
```

--- 

### /api/media/best-rated [GET]
- route that returns best 10 rated movies
- **return**:
```
[Media, ...]
```

---


### /api/media/movies [GET]
- route that returns movies
- ?100 movies, maybe lazy loading, random order?
- **return**:
```
[Media, ...]
```


---

### /api/media/series [GET]
- route that returns series
- ?100 series, maybe lazy loading, random order?
- **return**:
```
[Media, ...]
```

---

# Item

### /api/media/item?<title> [GET]
- route that returns details for media item
- **return**: 
```json
{
  "title": "<title>",
  "details": "<media summary>",
  "available": "<true/false>",
  "price": "<price>"
 }
```

---


### /api/media/reviews?<title> [GET]
- route that returns all reviews for media item
- param title is the title of the media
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

### /api/media/review?<title> [POST]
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

### /api/user/watchlist [GET]
- route that returns user watchlist
- **return**:
```
[Media, ...]
```

---

### /api/user/watchlist?<title> [PUT]
- route that adds or removes media item from watchlist (isOnWatchlist ? remove : add)

---

# History

### /api/user/history [GET]
- route that returns user lend history
- *media items should be dynamically added to the history when lent*
- **return**:
```
[Media, ...]
```

---

# Login

### /api/login [GET]
- route that returns 200 and jwt cookie if credentials match
- **body**:
```json
{
  "username": "<username>",
  "password": "<password hash>"
}
```

---

### /api/register [POST]
- route that returns 200 if credentials can be registered
- **body**:
```json
{
  "username": "<username>",
  "password": "<password hash>"
}
```


