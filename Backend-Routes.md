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
* `DELETE /api/stocks/:id` - remove a stock

### **`transactions`**
* `GET /api/transactions` - returns relevant transactions (filtered by data/params)
* `GET /api/transactions/:id` - returns transaction
* `POST /api/transactions` - creates a transaction
* `PATCH /api/transactions/:id` - edit a transaction