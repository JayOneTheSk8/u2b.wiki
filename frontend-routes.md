# Frontend Routes

Component Hierarchy:

* ``Root``
    * ``App``
        * ``NavBar``
        * (main content)

Components in (main content):
* ``Modal``

* ``/``
    * ``VideoIndexContainer``
* ``/videos/:videoId``
    * ``VideoShowContainer``
* ``/users/:userId/videos``
    * ``UserVideoIndexContainer``
* ``/users/:userId/subscriptions``
    * ``SubscriptionsPageContainer``
* ``/users/:userId/edit``
    * ``UserEditFormContainer``
* ``/results``
    * ``SearchPage``
* ``/upload``
    * ``VideoUploadContainer``
* ``/videos/:videoId/edit``
    * ``EditVideoContainer``
* ``/signup``
    * ``SigninFormContainer``
* ``/login``
    * ``LoginFormContainer``