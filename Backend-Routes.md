# API Endpoints

## users
* GET api/users/:userId
  * Returns a user based on wildcard id.
* POST api/users
  * Sign-up for an account

## session
* POST api/session
  * Log-in to your account
* DELETE api/session
  * Log-out of your account

## campaigns
* POST api/campaigns
  * creates a new campaign with the current user as its user_id
* GET api/campaigns/:campaignId
  * reads all info about a specific campaign as well as associated tags and sets them to the frontend state
* PUT api/campaigns/:campaignId
  * edits metadata about the specified campaign
* DELETE api/campaigns/:campaignId
  * archives a specified campaign

## tags
* POST api/tags
  * creates a new tag associated to the currently displayed campaign
* GET api/tags/:tagId
  * reads specific information about a tag as well as eagerly loading all associated notes
* PUT api/tags/:tagId
  * edits information about a specific tag
* DELETE api/tags/:tagId
  * archives a spedified tag

## notes
* POST api/notes
  * creates a new note with associated tags
* GET api/notes/:noteId
  * gets information about a specific note
* PUT api/notes/:noteId
  * updates the contents of a note or which tags it is associated with
* DELETE api/notes/:noteId
  * archives a specific note