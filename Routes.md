# Routes

## HTML
* `GET/``StaticPagesController#root`

## API Endpoints
`users`
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`photos`
* `GET /api/photos?profile=true` - returns recent photos of users that current user follows
* `POST /api/photos` - posts a photo
* `GET /api/photos/:photoId` - shows a photo
* `PATCH /api/photos/:photoId/edit` - edit a photo's caption
* `DELETE /api/photos/:photoId` - remove a photo

`likes`
* `POST /api/photos/:photoId/likes` - like a photo
* `DELETE /api/likes/:likeId` - unlike a photo

`comments`
* `POST /api/photos/:photoId/comments` - post a comment
* `DELETE /api/comments/:commentId` - delete a comment

## Frontend Routes
* `/login`
* `/signup`
* `/` - photos feed, homepage
* `/users/:userId` - user profile
* `/photos/:photoId` - photo show
* `/photos/:photoId/edit` - update a photo caption