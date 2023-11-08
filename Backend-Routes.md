# Backend Routes

## HTML

* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `items`
* `GET /api/items` - returns all items
* `GET /api/items/:id` - returns specificied item

### `reviews`
* `POST /api/reviews` - create a new review
* `DELETE /api/reviews/:id` - delete a specific review
* `PATCH /api/reviews/:id` - edit a specific review

### `cart_items`
* `POST /api/cart_items` - create a new association between a item and a user
* `DELETE /api/cart_items/:id` - delete an association between a item and a user
* `PATCH /api/cart_items/:id` - update attribute of a cart_item (quantity)