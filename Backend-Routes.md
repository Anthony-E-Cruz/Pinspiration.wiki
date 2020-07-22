# Backend Routes/

## HTML 
* GET / StaticPagesController#root

## API Endpoints

***

### Users
* GET /api/users - returns user information of user collages 
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### collages 
* GET /api/collages - returns relevant collages (filtered by data / params)
* GET /api/collages/:id - returns collage
* POST /api/collages - creates a collage
* PATCH /api/collages/:id - edit a collage
* DELETE /api/collages/:id - remove a collage

### images
* GET /api/images




