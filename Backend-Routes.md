# Backend Routes

## HTML
* `GET / ` → `StaticPagesController#root`

## API Endpoints
### `sessions`
* `POST /api/session` → `Api::SessionsController#create` - create new session (login)
* `DELETE /api/session/:id` → `Api::SessionsController#destroy` - delete session (logout)
### `users`
* `POST /api/users` → `Api::UsersController#create` - create new user (sign up)
* `GET /api/users/:id` → `Api::UsersController#show` - return user details
* `PATCH /api/users/:id` → `Api::UsersController#update` - edit user details
### `accounts`
* `GET /api/accounts` → `Api::AccountsController#index` - return info for all accounts
* `POST /api/accounts` → `Api::AccountsController#create` - create new account
* `GET /api/accounts/:id` → `Api::AccountsController#show` - return account details and transactions
* `DELETE /api/accounts/:id` → `Api::AccountsController#destroy` - delete account
### `transfers`
* `POST /api/transfers` → `Api::TransfersController#create` - create new transfer
* `GET /api/transfers` → `Api::TransfersController#index` - return info for all transfers
* `GET /api/transfers/:id` → `Api::TransfersController#show` - return transfer details