### Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

### NavBar
* `NavBar`
  * Components

### Photos
* `PhotoIndexContainer` + `PhotoIndex`
  * Route: `/#`
  * State: `photos`, `users`
  * Components:
    * `PhotoIndexItem`
      * State: `photos[:id]`, `users[:username]`, `ui`

* `ProfileIndexContainer` + `PhotoIndex`
  * Route: `/#/:username`
  * State: photos, users
  * Components:
    * `PhotoIndexItem`
      * State: `photos[:id]`, `users[:username]`, `ui`

* `PhotoShowContainer` + `PhotoShow`
  * Route: `/#/:username/:photoId`
  * State: `photos[:id]`, `users[:id]`, `ui`