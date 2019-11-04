```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "rich",
        email: "rich@gmail.com",
        stockIds: [2, 3],
        watchListIds: [4, 5],      
      },
    },
    stocks: {
      1: {
        id: 1,
        company_name: "Amazon",
        ticker: "AMZN",
        authorId: 1,
      },
      2: {
        id: 2,
        company_name: "Alphabet",
        ticker: "GOOGL",
        authorId: 1,
      },
      3: {
        id: 3,
        company_name: "Visa",
        ticker: "V",
        authorId: 1,
      }
    },
    transactions: {
      1: {
        id: 1,
        user_id: 1,
        stock_id: 1,
        shares: 4,
        price: 1783.53
      }
    },
    portfolio: {
      1: {
        id: 1,
        user_id: 1,
        balance: 1234522.24
      }
    },
    watchlist: {
      1: {
        id: 1,
        stock_id: 10,
        user_id: 1
      },
      2: {
        id: 2,
        stock_id: 12,
        user_id: 1
      },
      3: {
        id: 3,
        stock_id: 23,
        user_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
```