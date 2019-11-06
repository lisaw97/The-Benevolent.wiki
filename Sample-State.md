```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "veryRich123",
        email: "rich@gmail.com"
        first_name: "very"
        last_name: "rich"
      },
    },
    stocks: {
      1: {
        id: 1,
        companyName: "Amazon",
        ticker: "AMZN",
        userId: 1,
      },
      2: {
        id: 2,
        companyName: "Alphabet",
        ticker: "GOOGL",
        userId: 1,
      },
      3: {
        id: 3,
        companyName: "Visa",
        ticker: "V",
        userId: 1,
      }
    },
    transactions: {
      1: {
        id: 1,
        userId: 1,
        stockId: 1,
        shares: 4,
        price: 1783.53
      }
    },
    portfolio: {
      1: {
        id: 1,
        userId: 1,
        buyingPower: 1234522.24
      }
    },
    watchlist: {
      1: {
        id: 1,
        stockId: 10,
        userId: 1
      },
      2: {
        id: 2,
        stockId: 12,
        userId: 1
      },
      3: {
        id: 3,
        stockId: 23,
        userId: 1
      }
    },
    historicPrices: {
      1: {
        id: 1,
        stockId: 1,
        date: '01/01/2010',
        time: '01:22',
        marketPrice: 1763.23,
      }
    },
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