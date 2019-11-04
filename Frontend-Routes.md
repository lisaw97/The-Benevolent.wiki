**# Frontend Routes**

Our components are organized as follows:

* `Root`
  * `App`
     * `NavBar`
     * (main component goes here)
     * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `PortfolioComponent`
  * `StockIndex`
     * `StockIndexItem`
* `/stocks/new`
  * `TransactionsForm`
* `/stocks/:stockId`
  * `StockShow`
* `/stocks/:stockId/edit`
  * `TransactionForm`
* `/portfolio`
  * `StockIndex`
     * `StockIndexItem`