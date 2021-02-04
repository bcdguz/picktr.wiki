# Backend Routes

## HTML
* `GET /StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - Returns Username and updates state with user's photos and albums
* `POST /api/users` - Sign up a user with username and password

### `photos`
* `GET /api/photos` - Returns all photos (Add some sort of limit depending on html formatting)
* `GET /api/photos/:id` - Returns title, description, user_id and album_id for photo
* `POST /api/photos` - Creates a new photo
* `PATCH /api/photos/:id` - Edits an existing photo
* `DELETE /api/photos/:id` - Deletes a photo

(Still working on albums, comments, and tags)