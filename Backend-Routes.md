# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users`-returns the user information for displayed posts
* `POST /api/users`-sign up
* `GET /api/users/:id`-get a specified user

### `session`
* `POST /api/session/`-log in
* `DELETE /api/session`-log out

### `posts`
* `GET /api/posts`-returns relevant chirps (filtered by data/params)
* `GET /api/posts/:id`-returns a post
* `POST /api/posts`-creates a post
* `PATCH /api/posts/:id`-edit a post
* `DELETE /api/posts/:id`-remove a post

### `likes`
* `POST /api/likes`-like a chirp
* `DELETE /api/likes/:id`-unlike a chirp