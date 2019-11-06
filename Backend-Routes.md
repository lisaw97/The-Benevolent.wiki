# **Backend Routes**

# **HTML**
* `GET /` `StaticPagesController#root`

## **API Endpoints**

### **`users`**
* `GET /api/users` - returns user's portfolio information
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`stocks`**
* `GET /api/stocks` - returns relevant stocks (filtered by data/params)
* `GET /api/stocks/:id` - returns stock

### **`transactions`**
* `GET /api/transactions` - returns relevant transactions (filtered by data/params)
* `POST /api/transactions` - creates a transaction

### **`watchlist`**
* `GET /api/watchlists` - returns relevant stocks on watchlist (filtered by data/params)
* `POST /api/watchlists` - add stock to watchlist
* `DELETE /api/watchlists` - remove stock from watchlist