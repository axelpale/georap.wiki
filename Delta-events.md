## Delta vs REST

- Deltas when no private response is required
- REST HTTP when a private response is required:
  - login, jwt token reveal
  - invitation, email successful
  - invitation, form ok
  - password reset
  - file upload, upload successful, file id revela

## From clients to server

Client emits these events to server. Server may or may not approve them. If approves, the events cause modifications to location collection and possibly other collections. Client is responsible for correctly formatted messages.

Events and their properties:

- location_create
  - clientGeneratedId
  - username/token
  - lat
  - lng
- location_remove
  - locationId
  - clientGeneratedId
  - username
- location_name_change
  - locationId
  - username
  - changedName
- location_geom_change
  - locationId
  - username
  - clientGeneratedId
  - changedLatitude
  - changedLongitude
- location_tags_change
  - locationId
  - clientGeneratedId
  - username
  - changedTags
- location_attachment_create
  - locationId
  - clientGeneratedId
  - username
  - fileId
- location_attachment_remove
  - locationId
  - clientGeneratedId
  - username
  - attachmentId
- location_story_create
  - locationId
  - clientGeneratedId
  - username
  - markdown
- location_story_change
  - locationId
  - clientGeneratedId
  - username
  - changedMarkdown
- location_story_remove
  - locationId
  - clientGeneratedId
  - username
  - storyId
- location_visit_create
  - locationId
  - clientGeneratedId
  - username
  - visitYear

## From server to clients

If database changes, server emits to client about the changes

Events and their properties:

- location_created
  - locationId
  - clientGeneratedId
  - username
  - serverTimestamp
- location_removed
  - locationId
  - clientGeneratedId
  - username
  - serverTimestamp
- location_name_changed
  - locationId
  - clientGeneratedId
  - username
  - serverTimestamp
  - oldName
  - newName
- location_geom_changed
  - locationId
  - username
  - serverTimestamp
  - oldGeom
  - newGeom
- location_tags_changed
- location_attachment_created
  - attachmentId
- location_attachment_removed
- location_story_created
  - storyId
- location_story_changed
- location_story_removed
- location_visit_created
- location_visit_changed
- location_visit_removed
- user_created
  - username
  - serverTime
- user_logged_in
  - username
  - serverTime
- user_logged_out
  - username
  - serverTime
- event_created (?)
  - serverTime
  - event