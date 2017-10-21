# Routes

## HTML Route
- GET / StaticPagesController#root

## Frontend Routes
- / - splash page when not logged in
- / - homepage, shows feed when logged in
- /about - page showing information about the app
- /login
- /signup
- /:username - profile page for users
- /profile - current user's profile page
- /photos - index page featuring 'popular photos' scroll
- /photos/:id - show page for individual photos

####  TBD routes
- /photos/:id/edit - allow users to update title/description/metadata
- /upload - this will be a modal instead

## API Endpoints
* users
  * GET /api/users
  * POST /api/users - sign up
  * FOLLOW /api/users/:id/follow
  * UNFOLLOW /api/users/:id/unfollow
* photos
  * GET /api/photos
  * GET /api/photos/:id
  * POST /api/photos
  * PATCH /api/photos/:id
  * UPDATE /api/photos/:id
  * FAVORITE /api/photos/:id/favorite
  * UNFAVORITE /api/photos/:id/unfavorite


#### alternately, without the custom routes:
* follows
  * POST /api/follows
  * DELETE /api/follows
* favorites
  * POST /api/favorites
  * DELETE /api/favorites