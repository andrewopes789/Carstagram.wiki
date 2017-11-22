## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`

## Photos
* `PhotoIndexContainer` + `PhotoIndex`
  * Route: `/`
  * State: `photos`, `users`
  * Components:
    * `PhotoIndexItem`
      * State: `photos[:id]`, `users[:id]`, `ui`

* `ProfileIndexContainer` + `ProfilePhotoIndex`
  * Route: `/users/:userId`
  * State: `photos`, `users`
  * Components:
    * `ProfilePhotoIndexItem`
      * State: `photos[:id]`, `users[:id]`, `ui`

* `PhotoShowContainer` + `PhotoShow`
  * Route: `/photos/:photoId`
  * State: `photos[:id]`, `users[:id]`, `ui`

* `PhotoFormContainer` + `PhotoForm`
  * Edit Photo Caption:
     * Route: `/photos/:photoId/edit`
     * State: `errors.PhotoForm`
  * Upload Photo:
     * Route: `/photos/new`
     * State: `errors.PhotoForm`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/login` and `/signup`
  * State: `errors.login`