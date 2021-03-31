# Backend Routes

## HTML
* `GET / ` → `StaticPagesController#root`

## API Endpoints
### `sessions`
* `POST /api/session` → `API::SessionsController#new` - create new session (login)
* `DELETE /api/session/:id` → `API::SessionsController#destroy` - delete session (logout)
### `users`
* `POST /api/users` → `API::UsersController#create` - create new user (sign up)
* `GET /api/users/:id` → `API::UsersController#show` - return user details
* `PATCH /api/users/:id` → `API::UsersController#update` - edit user details
### `accounts`
* `GET /api/accounts` → `API::AccountsController#index` - return info for all accounts
* `POST /api/accounts` → `API::AccountsController#create` - create new account
* `GET /api/accounts/:id` → `API::AccountsController#show` - return account details and transactions
### `transfers`
* `POST /api/transfers` → `API::TransfersController#create` - create new transfer
* `GET /api/transfers` → `API::TransfersController#index` - return info for all transfers that belong to a user
* `GET /api/transfers/:id` → `API::TransfersController#show` - return transfer details