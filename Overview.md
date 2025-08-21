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
- user (user_id, username, password (hash))
- media (media_id, title, description, is_adult, release_date, genres, poster, amount, price, average_rating)
- media_genres (media_id, genre)
- currently_lending (lending_id, user_id, media_id, date)
- watchlist (watchlist_id ,user_id, media_id)
- history (history_id, user_id, media_id, date)
- subscription (subscription_id, user_id, type, active, expire_date)

- user_friends_with (friends_with_id, user1_id, user2_id)
- message (message_id, user1_id, user2_id, message, date)
- rating (rating_id, user_id, media_id, rating, date, verified, title, details)


---

### Services:

---

### Controller-APIs:
- /api/media/best-rated [GET]
- /api/media/movies [GET]
- /api/media/series [GET] (optional)
- /api/media/item?<title> [GET]
- /api/media/reviews?<title> [GET]
- /api/media/review?<title> [POST]
- /api/user/watchlist [GET]
- /api/user/watchlist?<title> [PUT]
- /api/user/history [GET]

---

### MVP CLI (stress test)

---