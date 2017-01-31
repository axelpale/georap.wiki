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

## Open a location, notice a change in coordinates, and edit the coordinates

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
   - Problem: what if the mounting point does not yet exist as is the case with nested views
   - Solution: parent view must create a DOM node for each child view.
1. Card commands Location View to bind itself.
   - Problem: in case of rerender, View should know to rebind.
   - Solution: Card only gives the mounting point, View takes care of the rest.
1. User sees the Location form.
1. Somewhere else another user changes the coordinates.
1. The change propagates to Location Model. Location Model listens Events Model for new location events.
1. Location Model emits the change
1. View listens for the changes and updates the rendered HTML accordingly
1. User notices a change in the value.
1. User wants to modify the value more and presses on edit button. Form opens.
1. User inputs new values and submits the form
1. Location View places a loading animation near coordinates
1. Location View closes the form.
1. Location view calls Model setCoordinates
1. Model does HTTP POST /api/locations/:id/coordinates
1. Server validates the request
1. Server calls Locations Model for the location and gets Location Model
1. Server asks Location Model to setCoordinates
1. Location Model updates the document in DB
1. Location Model calls Events Model to add a document about the new coordinates
1. Event Model stores the Event doc to db and broadcasts it to all users
1. Location Model returns
1. Server does success response. No data is attached to the response.
1. On SPA, Location Model receives success response and calls success callback
1. On Location View, success callback is executed and form closed.
1. Note that the loading animation does not yet change, only until the Event has been received.
1. On SPA, Events Model receives the broadcasted event
1. A handler in Location Model is triggered and the Model updated.
1. Location Model emits the change
1. Location View reacts to the change and updates the coordinates. The loading animation is removed.
1. On the background, Map View listens Markers Model that listens Events Model and thus reacts by updating the correct marker on the map.

## Attachment upload

## Editing a story