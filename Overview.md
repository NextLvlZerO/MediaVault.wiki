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

#### Free Tier
- 1x lendig at a time
- normal price

#### Premium Tier
- 5x lendings at a time
- -15% price

#### Delux Tier
- infinite lendings at a time
- -25% price

---

# Backend

### Springboot



#### Models:
- user (user_id, username, password (hash))
- media (media_id, title, details, is_adult, release_date, genres, poster, amount, price, average_rating)
- media_genres (media_id, genre)
- currently_lending (lending_id, user_id, media_id, date)
- watchlist (watchlist_id ,user_id, media_id)
- history (history_id, user_id, media_id, date)
- subscription (subscription_id, user_id, type, active, expire_date)

- user_friends_with (friends_with_id, user1_id, user2_id)
- message (message_id, user1_id, user2_id, message, date)
- review (rating_id, title, details, user_id, media_id, rating, date, verified)


---

### Services:

---

### Controller-APIs:
- /api/v1/media/best-rated [GET]
- /api/v1/media/movies [GET]
- /api/v1/media/series [GET] (optional)
- /api/v1/media/item?<title> [GET]
- /api/v1/media/reviews?<title> [GET]
- /api/v1/media/review?<title> [POST]
- /api/v1/user/watchlist [GET]
- /api/v1/user/watchlist?<title> [PUT]
- /api/v1/user/history [GET]

---

### MVP CLI (stress test)

---