# Hosting on Heroku
* Allows others to view website without pulling from github
* Creates an off machine host for the website

# Users / Auth
* A user should be able to securely login to their account through a simple form
* A user should be able to create an account with username, email and password and be automatically directed to their Campaigns page
* A user should be able to easily log out with a single click on a dropdown menu from the Navbar
* A user session should persist on refresh / until their cookie expires

# Campaigns
* On successful log-in a user should be directed to a page displaying a list of their campaigns
* A user should be able to create, edit, and delete a campaign from this page, as well as read basic info such as a description

# Tags
* When on a specific Campaign page, a user should be able to create new Tags, sorted into Categories (Sessions, Player Characters, Non-Player Characters, etc.)
* These tags will be displayed in a toolbar on the left of the screen, in a list of collapsible Categories.
* Clicking on a tag will open up a menu of actions for that tag (edit, delete/archive, pin to board, etc.)
* Pinning a Tag will display it on the center of the page with a chronologically ordered list of Notes associated to it
* Pinned Tags can be rearranged and unpinned easily, with the ability to filter Notes by associated Session
* *Stretch Goal* - A Tag should optionally be associated to a basic Stat Block for turn tracking purposes

# Notes
* A user should be able to easily create a Note in a text field at the bottom of the page and post it to the database
* If a Tag name preceded by a "#" is included in a Note's text, it will automatically be added to the Notes associated with that tag, or prompt the creation of a new Tag
* By default, a Note will be associated to the current session Tag
* A user should be able to edit a note's contents and Tags, as well as delete a Note from all associated Tags
* *Stretch Goal* - A user should be able to add Rich Text stylings to a note