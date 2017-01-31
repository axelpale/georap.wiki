## S01: Successful login

See F01.

Steps:

1. User types in service root URL
1. Server receives the request
1. Server responses with the single page app (SPA)
1. Browser loads the single page app
1. SPA runs the router
1. SPA router redirects to /account/login
1. SPA opens Login view
1. User types in email and password and submits
1. Login view requests Account model for log in
1. Account model does HTTP POST /api/account/login
1. Server routes it to Account Login handler
1. Handler calls Account model for the user: Users.getUser(email)
1. Handler calls user.validatePassword(password)
1. Handler sends a success response JSON with JWT token
1. SPA Account model receives the response
1. SPA Account model stores the token
1. SPA Account model emits login successful and returns
1. SPA Login view closes
1. SPA Main controller listens the model for successful login
1. SPA Main controller routes to map /
1. SPA Main controller asks Map view to start loading markers.
1. SPA Map view calls Markers model getWithin.
1. SPA Markers model does HTTP GET /api/markers/
1. Server responses with the markers
1. ...

## Open a location and edit the coordinates

Main questions to answer:

- how is a location formed
- how is the edit sent to server
- how the edit propagates to other users
- how the views of the editor response to the change

Steps:

1. User clicks on a marker, Map emits location_focus event
1. Router reacts to the event by going to /location/:id
1. Route is defined to fetch Location model and open Location View
1. Card asks Location View to render itself.
   - Problem: Location view cannot render itself without Card
   - Solution: Card should give Location View only a DOM mounting point.
1. Card commands Location View to bind itself.
   - Problem: in case of rerender, View should know to rebind.
   - Solution: Card only gives the mounting point, View takes care of the rest.
1. Foo

## Attachment upload

## Editing a story