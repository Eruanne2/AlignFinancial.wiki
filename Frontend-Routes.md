# Frontend Routes

* `/`
  * `Splash`
  * `SplashNavBar`
  * `LogInSidebar` (toggle visibility)
* `/login`
  * `NavBar` (empty)
  * `SignInForm`

* `/signup`
  * `NavBar` (empty)
* `/signup/open-account`
  * `NewAcctForm`
* `/signup/create-user`
  * `NewUserForm`
* `/signup/deposit`
  * `NewTransactionForm`

* `/dashboard/:userId`
  * `NavBar`
  * `Snapshot`
  * `AcctsIndex`
    * `AcctView`

* `/account-detail/:accountId`
  * `AcctDetail`
  * `TranfersIndex`
    * `TransferDetail`

* `/profile/userId`
  * `UpdateUserForm`

* `/transfer`
  * `NewTransferForm`
  * `TransfersIndex`
    * `TransferDetail`

* `/open-account`
  * `NewAcctForm`