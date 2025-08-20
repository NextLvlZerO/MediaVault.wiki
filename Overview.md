# Frontend

### Login
#### Login Page:
- Create account functionality
- Login functionality

---

### General

#### Profile Page:
- Lend history o
- Watchlist o
- Friendlist
- Add friend functionality


#### Currently lending Page:
- expand lending

---

### Media

#### Homepage:
- Media views o
- Search functionality
- Filter functionality

#### Medium Page:
- Details o
- Lend now functionality o
- Wait for medium?
- Write review o

#### Checkout Page:
- Lending media
- Buying subscriptions

---

### Subscription

#### Subscription Page:
- Buy subscriptions
- End subscriptions

---

# Backend

### Springboot



#### Models:
- User (username, password (hash))
- Media (amount, price, title, summary, length)
- CurrentlyLending (user, media, date)
- Watchlist (user, media)
- History (user, media, date)
- Subscriptions (user, type, date)

- UserFriendsWith (user, user, date)
- Messages (user, user, message, date)
- Ratings (user, media, rating, date, verified, title, details)


---

### Services:

---

### Controller-APIs:
- /api/media/best-rated [GET]
- /api/media/movies [GET]
- /api/media/series [GET]
- /api/media/item?<title> [GET]
- /api/media/reviews?<title> [GET]
- /api/media/review?<title> [POST]
- /api/user/watchlist [GET]
- /api/user/watchlist?<title> [PUT]
- /api/user/history [GET]

---

### MVP CLI (stress test)

---