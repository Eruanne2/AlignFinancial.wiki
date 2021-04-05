# Frontend Routes

* `/` (`AuthRoute`)
  * `Splash`
  * `SplashNavbar`
  * `LoginSidebar` (toggle visibility)
    * `LoginForm`
* `/login` (`AuthRoute`)
  * `Navbar` (empty)
  * `LoginForm`

* `/signup` (`AuthRoute`)
  * `Navbar` (empty)
* `/signup/open-account`
  * `NewAcctForm`
* `/signup/create-user`
  * `NewUserForm`
* `/signup/deposit`
  * `NewTransactionForm`

* `/dashboard/:userId` (`ProtectedRoute`)
  * `Navbar`
  * `Snapshot`
  * `AcctsIndex`
    * `AcctView`

* `/account-detail/:accountId` (`ProtectedRoute`)
  * `Navbar`
  * `AcctDetail`
  * `TranfersIndex`
    * `TransferDetail`

* `/profile/userId` (`ProtectedRoute`)
  * `Navbar`
  * `UpdateUserForm`

* `/transfer` (`ProtectedRoute`)
  * `Navbar`
  * `NewTransferForm`
  * `TransfersIndex`
    * `TransferDetail`

* `/open-account`
  * `Navbar`
  * `NewAcctForm`