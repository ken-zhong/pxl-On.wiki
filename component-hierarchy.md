# React Component Hierarchy

## General
- `Root`
  - `App`
    - `Navbar`
    - `Mainpage` (all components here)
    - `Footer`

### Navbar
- `Navbar`
  - Components:
    - `NavSessionContainer` + `NavSession`
      -State: `session`

### Users

- `Home`
  - Route: `/`
  - State: `session`
  - Components
    - `Masthead`
    - `PhotoScrollxContainer` + `PhotoScroll`
- `UserProfileContainer` + `UserProfile`
  - Route: `/:username`
  - State: `session` + `user`
  - Components
    - `UserProfile`
    - `Masthead`
    - `PhotoScrollxContainer` + `PhotoScroll`

### Photos
- `PhotoScrollContainer` + `PhotoScroll`
  - State: `photos`
- `PhotoItemContainer` + `PhotoItem`
  - State: `photos`
  - Route: `/#/photos/pho`

### Masthead
  - `Masthead`
    - State: `session` + `users`

### Session
- `SessionFormContainer` + `SessionForm`
  - Route: `/#/login` and  `/#/signup`
  - State: `errors.login`

**Note**: One component reused for both login and signin

### About
- `About`
  - Route: `/#/about`
