# Backend Routes

## HTML
* ``GET/`` ``StaticPagesController#root``

## API Endpoints

### ``session``
* ``POST /api/session`` - login 
* ``DELETE /api/session`` - logout

### ``users``
* ``GET /api/users`` - for channel and upload search (tentatively for channel search)
* ``PATCH /api/users/:id`` - edit user information (thumbnail, username)

### ``subscriptions``
* ``POST /api/users/:user_id/subscriptions`` - subscribe to a channel
* ``GET /api/users/:user_id/subscriptions/:id`` - show single subscription
* ``DELETE /api/users/:user_id/subscriptions/:id`` - unsubscribe to a channel

### ``videos``
* ``GET /api/users/:user_id/videos`` - get all videos from user
* ``GET /api/users/:user_id/subscription_videos`` - get all subscribed videos
* ``GET /api/videos`` - get relevant videos (``recommended``, ``trending``, ``recently uploaded``, etc.)
* ``POST /api/videos`` - upload video
* ``GET /api/videos/:id`` - show video (with ``ratings``, ``subscriptions``, and  ``comments``)
* ``PATCH /api/videos/:id`` - edit video
* ``DELETE /api/videos/:id`` - delete video
* ``POST /api/videos/:video_id/add_view`` - add view to video

### ``comments``
* ``POST /api/videos/:video_id/comments`` - create a comment
* ``GET /api/videos/:video_id/comments/:id`` - bring back information on one comment
* ``PATCH /api/videos/:video_id/comments/:id`` - edit a comment
* ``DELETE /api/videos/:video_id/comments/:id`` - remove comment

### ``ratings``
* ``POST /api/videos/:video_id/ratings`` - rate a video
* ``GET /api/videos/:video_id/ratings/:id`` - get an individual rating
* ``PATCH /api/videos/:video_id/ratings/:id`` - change a rating (``like`` to ``dislike``)
* ``DELETE /api/videos/:video_id/ratings/:id`` - remove a rating

### ``search``
* ``GET /api/search`` - search for dropdown menu
* ``GET /api/full_search`` - search for search page