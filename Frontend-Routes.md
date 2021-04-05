# Frontend Routes

* `/` (`AuthRoute`)
  * `Splash`
  * `SplashNavbar`
  * `LoginSidebar` (initially hidden)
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
  * `SettingsSidebar` (initially hidden)
  * `Snapshot`
  * `AcctsIndex`
    * `AcctView`

* `/account-detail/:accountId` (`ProtectedRoute`)
  * `Navbar`
  * `SettingsSidebar` (initially hidden)
  * `SettingsSidebar`
  * `AcctDetail`
  * `TranfersIndex`
    * `TransferDetail`

* `/profile/userId` (`ProtectedRoute`)
  * `Navbar`
  * `SettingsSidebar` (initially hidden)
  * `UpdateUserForm`

* `/transfer` (`ProtectedRoute`)
  * `Navbar`
  * `SettingsSidebar` (initially hidden)
  * `NewTransferForm`
  * `TransfersIndex`
    * `TransferDetail`

* `/open-account`
  * `Navbar`
  * `SettingsSidebar` (initially hidden)
  * `NewAcctForm`