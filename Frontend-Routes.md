* Root
  * Provider
    * App
      * BrowserRouter
        * Pages
          * Navbar
            * LoginSignupModal
          * Switch
            * CampaignsList
            * CampaignPage
              * TagsList
              * Board
              * NoteForm

The following routes will render depending on the current url

* /
  * If no current user, a splash page with site info and prompting login/signup
  * If a valid current user, redirect to /users/:id/campaigns
* /users/:userId/campaigns
  * A page listing all campaigns belonging to the current user, as well as the ability to create a new campaign
* /campaigns/:campaignId
  * A dashboard displaying a campaign's Tags, dynamic lists of Notes within selected Tags, and a form to create new Notes