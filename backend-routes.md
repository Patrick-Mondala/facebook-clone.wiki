# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/users/:userId` - returns the user information
* `PATCH /api/users/:userId` - edit user information
* User Search Feature
    - `GET /api/users` - returns list of users
    - `POST /api/users/:name` - returns users that match the `name` wildcard
    - `POST /api/users/:userId/:name` - returns friends of `current_user` that match the `name` wildcard