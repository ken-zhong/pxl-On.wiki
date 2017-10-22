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
      -State: session

### Users

- `Home`
  - Route: `/`
  - Photo Scroll Component
    - photo item
  - Components
    - `PhotoScrollxContainer` + `PhotoScroll`
- `UserProfileContainer` + `UserProfile`

### Photos
- `PhotoScrollxContainer` + `PhotoScroll`
  - Route:

- Photos
  - Route: /#/photos/pho

### Session
- `SessionFormContainer` + `SessionForm`
  - Route: `/#/login` and  `/#/signup`
  - State: `errors.login`
Note: One component reused for both login and signin

### About
- `About`
  - Route: `/#/about`
