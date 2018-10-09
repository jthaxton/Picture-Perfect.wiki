# Backend Routes

## HTML
* ``GET / StaticPagesController#root``

## API Endpoints
### ``users``
* ``GET /api/users`` - returns user information of displayed photos in the main feed
* ``POST /api/users`` - sign up

### ``session``
* ``POST /api/session`` - log in
* ``DELETE /api/session`` - log out

### ``photos``
* ``GET /api/photos`` - returns relevant photos
* ``GET /api/photo/:id`` - returns selected photo
* ``POST /api/photos`` - uploads a photo
* ``PATCH /api/photos/:id/edit`` - edits photo description
* ``DELETE /api/photos/:id`` - deletes selected photo

### ``follows``
* ``POST /api/users/:id/follows`` - follow a user
* ``DELETE /api/users/:id/follows`` - unfollow a user