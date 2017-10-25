# Routes

## HTML Route
- GET / StaticPagesController#root

## Frontend Routes
- / - splash page when not logged in
- /home - homepage, shows photo index feed when logged in
- /about - page showing information about the app
- /login
- /signup
- /:username - profile page for users
- /profile - current user's profile page
- /photos/:id - show page for individual photos

####  TBD routes
- /photos/:id/edit - allow users to update title/description/metadata
- /upload - this will be a modal instead

## API Endpoints
* users
  * GET /api/users
  * POST /api/users - sign up
  * POST /api/users/:id/follow
  * DELETE /api/users/:id/unfollow
* photos
  * GET /api/photos
  * GET /api/photos/:id
  * POST /api/photos
  * PATCH /api/photos/:id
  * UPDATE /api/photos/:id
  * POST /api/photos/:id/favorite
  * DELETE /api/photos/:id/unfavorite
* session
  * CREATE /session
  * DESTROY /session/:id

#### alternately, without the custom routes:
* follows
  * POST /api/follows
  * DELETE /api/follows
* favorites
  * POST /api/favorites
  * DELETE /api/favorites