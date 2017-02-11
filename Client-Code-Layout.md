Note difference:
- Models vs functional DAL
- Events and state: location events vs content entries

Views
- Component, initialized with DOM node.
- Emits 'rendered'
- Takes care of requesting data and stuff.



DAL for Server API: Stores & Event listeners:

- Events store (is api)
- Users store (is api)
- Markers store (is api and also a cache)
- Location store (is api and also a cache)

Routes

Structure:

- stores/
  - locations.js, singleton
  - users.js, singleton
- views/
- app.js
- router.js, singleton
- index.html
- index.js