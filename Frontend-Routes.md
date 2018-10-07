# Frontend Routes

* ``Root``
 * ``App``
   * ``Navbar``
   * ``Main photo content``

The following routes will render the page body:

* ``/``
 * ``Splash``
* ``/login``
 * ``SessionForm``
* ``/signup``
 * ``SessionForm``
* ``/feed``
 * ``PhotoIndex``
   * ``PhotoIndexItem``
* ``/users/:userId``
 * ``Profile``
 * ``PhotoIndex``
   * ``PhotoIndexItem``
* ``/photo/:photoId``
 * ``PhotoShow``
