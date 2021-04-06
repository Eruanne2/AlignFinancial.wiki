# Frontend Routes

* `/` (`AuthRoute`)
  * `Splash`
  * `SplashNavbar`
    * `LoginSidebar` (hidden)
      * `LoginForm`
* `/login` (`AuthRoute`)
  * `LoginPage`
    * `Navbar` (empty)
    * `LoginForm`

* `/signup` (`AuthRoute`)
  * `Navbar` (empty)
* `/signup/create-user`
  * `NewUserForm`
* `/signup/open-account`
  * `NewAcctForm`
* `/signup/deposit`
  * `NewTransactionForm`

* `/dashboard/:userId` (`ProtectedRoute`)
  * `Navbar`
    * `SettingsSidebar` (hidden)
  * `Snapshot`
  * `AcctsIndex`
    * `AcctView`

* `/account-detail/:accountId` (`ProtectedRoute`)
  * `Navbar`
    * `SettingsSidebar` (hidden)
  * `AcctDetail`
  * `TranfersIndex`
    * `TransferDetail`

* `/profile/userId` (`ProtectedRoute`)
  * `Navbar`
    * `SettingsSidebar` (hidden)
      * `UpdateUserForm`

* `/transfer` (`ProtectedRoute`)
  * `Navbar`
    * `SettingsSidebar` (hidden)
  * `NewTransferForm`
  * `TransfersIndex`
    * `TransferDetail`

* `/open-account`
  * `Navbar`
    * `SettingsSidebar` (hidden)
  * `NewAcctForm`