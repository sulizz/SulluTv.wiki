# **Backend Routes**  
## HTML  
`GET /` `StaticPagesController#root`

## Users
   * `POST /api/users` - sign up user

## Session
   * `POST /api/session` - Log in user
   * `POST /api/session` - log out user

## Videos
   * `GET /api/videos`  - return all videos
   * `GET /api/videos/:id`. - returns a specific video
   * `POST /api/videos` - upload a video
   * `PATCH /api/videos/:id` - edit a specific video
   * `DELETE /api/videos/:id` - Delete a specific video

## Comments
  * `GET /api/videos/:video_id/comments` -returns comments from a specific video
  * `POST /api/videos/:video_id/comments` - Comment on a specific video
  * `PATCH /api/videos/:video_id/comments/:id` - Edit comment on a specific video
  * `DELETE /api/videos/:video_id/comments/:id` - Delete comment on a specific video

## Likes 

  * `POST /api/videos/:video_id/likes` - like a specific video
  * `DELETE /api/videos/:video_id/likes` - Dislike a specific video
