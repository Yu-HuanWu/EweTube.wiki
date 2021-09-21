# HTML

* `GET /` `StaticPagesController#root`

***

# API Endpoints

## `users`
* `GET /api/users` - returns user profile page
* `POST /api/users` - signs up a new user

## `videos`
* `GET /api/videos` - returns relevant videos feed
* `GET /api/videos/:id` - returns an individual video
* `POST /api/videos` - uploads a video
* `PATCH /api/videos/:id` - updates a video
* `DELETE /api/videos/:id` - removes a video

## `comments`
* `GET /api/comments` - returns relevant comments
* `GET /api/comments/:id` - returns an individual comment
* `POST /api/comments` - posts a comment
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment


## `likes`
* `POST /api/likes` - likes a video
* `DELETE /api/likes` - unlikes a video