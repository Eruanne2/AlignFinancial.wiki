# Frontend Routes

* `/` (`AuthRoute`)
  * `Splash`
  * `SplashNavBar`
  * `LogInSidebar` (toggle visibility)
* `/login` (`AuthRoute`)
  * `NavBar` (empty)
  * `SignInForm`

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