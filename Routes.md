## Current

- R01: /
- R02: /assets
- R03: /api/locations/:id/attachments
- R04: /account/login
- R05: /account/changePassword
- R06: /account/sendResetPasswordEmail
- R07: /account/resetPassword
- R08: /account/sendInviteEmail
- R09: /account/singup
- R10: /login
- R11: /logout
- R12: /invite
- R13: /password
- R14: /signup/:token
- R15: /reset/:token
- R16: /locations/:id
- R17: /locations/put
- R18: /locations/get
- R19: /locations/del
- R20: /locations/getMarkersWithin

## Future

- R21: /news (F21)
- R22: /email (F17)
- R23: /users (F26, F22)
- R24: /users/:name (F27, F32)
- R25: /search (F23, F24)
- R26: /export (F33)

## Proposition

### HTML

- /
- /account/login
- /account/logout
- /account/email
- /account/password
- /account/password/reset/:token
- /account/invitation (send invitation)
- /account/invitation/:token (receive invitation)
- /events
- /locations/:id
- /locations/:id/exports/gpx
- /locations/:id/exports/kml
- /users
- /users/:name
- /search
- /exports (page for full db exports)
- /exports/gpx
- /exports/kml
- /exports/kml/network (dynamic kml of the full db)
- /assets

### JSON

- /api
  - /events GET
  - /events/:id GET
  - /account/login POST
  - /account/password POST
  - /account/reset/email POST
  - /account/reset
  - /account/invitation/email POST
  - /markers GET
  - /locations PUSH
  - /locations/:id GET, DEL
  - /locations/:id/name PUSH
  - /locations/:id/coordinates PUSH
  - /attachments GET, PUSH
  - /attachments/:id GET, DEL
  - /visits
  - /visits/:id GET, PUSH, DEL
  - /stories
  - /stories/:id
  - /users
  - /users/:name
  - /uploads POST

### SocketIO JSON

- /api/events
- /api/markers
- /api/locations
- /api/locations/:id
- /api/users