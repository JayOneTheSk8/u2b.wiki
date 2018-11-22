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
* ``PATCH /api/videos/:id`` - edit video
* ``DELETE /api/videos/:id`` - delete video

### ``comments``
* ``GET /api/videos/:video_id/comments`` - get all comments for given video
* ``POST /api/videos/:video_id/comments`` - create a comment
* ``GET /api/videos/:video_id/comments/:id`` - bring back information on one comment
* ``PATCH /api/videos/:video_id/comments/:id`` - edit a comment
* ``DELETE /api/videos/:video_id/comments/:id`` - remove comment

### ``likes``
* ``POST /api/video/:video_id/likes`` - like a video
* ``DELETE /api/video/:video_id/likes`` - remove "like" from a video

### ``dislikes``
* ``POST /api/video/:video_id/dislikes`` - dislike a video
* ``DELETE /api/video/:video_id/dislikes`` - remove "dislike" from a video