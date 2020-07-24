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
  * CollageIndex
    * CollageIndexItem
* /users/:userId
  * ProfileComponent
  * CollageIndex
    * CollageIndexItem
* /Collages/new 
  * CollageForm
* /Collages/:collageID
  * CollageComponent 
  * ImageShow for Collage
* /images/new
  * ImageUploadForm
* /images/:imageID
  * ImageShow
  