# API Routes

## User Session Routes
* `GET /api/session` Restore the user session
* `POST /api/session` User log in 
* `DELETE /api/session` User log out
* `POST /api/users` User Sign up
* `POST /api/users/:userId` Update user and return updated user
* `GET /api/users` Return list of users

## Subscriptions
* `GET /api/subscriptions/userId` Returns a list of users a user subscribes to

## Subscribers
* `GET /api/subscribers/userId` Returns a list of users a user  