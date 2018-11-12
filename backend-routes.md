# Backend Routes

## HTML
* ``GET/`` ``StaticPagesController#root``

## API Endpoints

### ``users``
* ``GET /api/users`` - for channel and upload search (tentatively for channel search)
* ``POST /api/users`` - to sign up

### ``session``
* ``POST /api/session`` - login 
* ``DELETE /api/session`` - logout

### ``videos``
* ``GET /api/videos`` - get relevant videos (filtered by ``data`` / ``params``)
* ``POST /api/videos`` - upload videos
* ``GET /api/videos/:id`` - get specific video
* ``PATCH /api/video/:id`` - edit video
* ``DELETE /api/video/:id`` - delete video

### ``comments``
* ``GET /api/comments`` - get all comments logged in user made
* ``POST /api/comments`` - create a comment
* ``PATCH /api/comments/:id`` - edit a comment
* ``DELETE /api/comments/:id`` - remove comment

### ``likes``
* ``POST /api/video/:video_id/likes`` - like a video
* ``DELETE /api/video/:video_id/likes`` - remove "like" from a video

### ``dislikes``
* ``POST /api/video/:video_id/dislikes`` - dislike a video
* ``DELETE /api/video/:video_id/dislikes`` - remove "dislike" from a video