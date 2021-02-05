# Backend Routes

## HTML
* `GET /StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - Returns a user with by `id`
* `POST /api/users` - Sign up a user with username and password

### `session`
* `DELETE /api/session` - Logout a user
* `POST /api/session` - Login a user

### `photos`
* `GET /api/photos` - Returns all photos (Add some sort of limit depending on html formatting)
* `GET /api/photos/:id` - Return a photo using `id`
* `POST /api/photos` - Creates a new photo
* `PATCH /api/photos/:id` - Edits an existing photo by `id`
* `DELETE /api/photos/:id` - Deletes a photo with at `id`

### `albums`
* `GET /api/albums/:id` - Returns an album by `id`
* `POST /api/albums` - Creates a new album
* `DELETE /api/albums/:id` - Deletes an album from its `id`

### `comments`
* `POST /api/comments` - Creates a new comment
* `DELETE /api/comments/:id` - Deletes a comment by its `id`

### `tags`
* `POST /api/tags` - Creates a new tag
* `DELETE /api/tags/:id` - Deletes a tag by its `id`