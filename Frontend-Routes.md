# Frontend Routes

* `/` (`AuthRoute`)
  * `Splash`
  * `SplashNavBar`
  * `LoginSidebar` (toggle visibility)
    * `LoginForm`
* `/login` (`AuthRoute`)
  * `NavBar` (empty)
  * `LoginForm`

* `/signup` (`AuthRoute`)
  * `NavBar` (empty)
* `/signup/open-account`
  * `NewAcctForm`
* `/signup/create-user`
  * `NewUserForm`
* `/signup/deposit`
  * `NewTransactionForm`

* `/dashboard/:userId` (`ProtectedRoute`)
  * `NavBar`
  * `Snapshot`
  * `AcctsIndex`
    * `AcctView`

* `/account-detail/:accountId` (`ProtectedRoute`)
  * `AcctDetail`
  * `TranfersIndex`
    * `TransferDetail`

* `/profile/userId` (`ProtectedRoute`)
  * `UpdateUserForm`

* `/transfer` (`ProtectedRoute`)
  * `NewTransferForm`
  * `TransfersIndex`
    * `TransferDetail`

* `/open-account`
  * `NewAcctForm`