# API Routes

## User Session Routes
* `GET /api/session` Restore the user session
* `POST /api/session` User log in 
* `DELETE /api/session` User log out
* `POST /api/users` User Sign up
* `GET /api/users` Return list of users

## Videos
* `GET /api/videos` Get a list of videos
* `GET /api/videos/:videoId` Get a specific video

## Comments 
* `GET /api/videos/:videoId/comments` Return a list of comments for a specific video
* `POST /api/videos/:videoId/comments` Add a comment to an image and return comment
* `PUT /api/comments/:commentId` Edit a comment and return updated comment
* `DELETE /api/comments/:commentId` Remove a comment from the database and return updated list of comments

## Playlists
* `GET /api/users/:userId/playlist` Return a list of playlists for a user
* `POST /api//playlists/video` Add a video to a specific playlist owned by the session user
* `POST /api/playlists` Add a new playlist to the session users playlist return playlists
* `PUT /api/playlists/:playlistsId` Edit name of the playlists return list of playlists
* `DELETE /api/playlists/:playlistId` Remove a playlist form the users playlists
* `DELETE /api/playlists/:playlistJoinsId` Remove a video form the users playlists


## Likes 

### Videos
* `GET /api/videos/:videoId/likes` return a list of likes on a specific video
* `POST /api/videos/:videoId/likes` Add a like to a video and return likes
* `DELETE /api/videos/:videoId/likes` Remove a like from a video and return likes

### Comments
* `GET /api/comments/:commentId/likes` return a list of like on a specific comment
* `POST /api/comments/:commentId/likes` add a like to a comment and return like
* `DELETE /api/comments/:commentId/likes` Remove a like from a comment and return likes



## Subscriptions
* `GET /api/users/:userId/subscriptions` Returns a list of users a user subscribes to
* `GET /api/users/:userId/subscribers` Return a list of users that subscribe to a user
* `POST /api/users/:userId/subscriptions` Add a user for the session user to follow and return user
* `DELETE /api/users/:userId/subscriptions` Remove a user form the session users subscriptions




