# Backend Routes

## HTML
* `GET / ` → `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` → `API::UsersController#create`- create a new account
* `GET /api/users/:id` → `API::UsersController#show` - the user can view their own account info
* `PATCH /api/users/:id`→ `API::UsersController#update` - the user can update their own account info
### `accounts`
* `GET /api/accounts`→ `API::AccountsController#index` - view all accounts in the dashboard
* `POST /api/accounts`→ `API::AccountsController#create` - create a new account
* `GET /api/accounts/:id`→ `API::AccountsController#show` - view an account-specific page
### `transfers`
* 
* 