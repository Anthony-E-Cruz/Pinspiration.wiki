* Root 
  * App
    * NavBar
    * (main content)
    * footer

The routes listed below will render within main content.

* /
  * Splash
* /login
  * SessionForm 
* /signup
  * SignupForm
* /feed
  * BoardIndex
    * BoardIndexItem
* /users/:userId
  * ProfileComponent
  * BoardIndex
    * BoardIndexItem
* /boards/new 
  * BoardForm
* /boards/:boardID
  * BoardComponent 
  * PinShow for Boards
* /pin/new
  * ImageUploadForm
* /pins/:pinID
  * PinShow
  