# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent recipies.
      * So that I can easily log out to keep my information secure.

## Playlists

### Create Playlists

* As a logged in user, I want to be able to create a new playlist.
  * When I'm on the `/new-playlist` page:
    * I can create a new playlist.
      * So that I can share my playlists with all users.

### Viewing Playlists

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent playlists.
  * When I'm on the `/playlists` page:
    * I can view the top 20 most recently posted playlists including my playlists.
      * So that I can view and interact with the playlists of other users.

* As a logged in _or_ logged out user, I want to be able to view a specific playlists and its associated reviews.
  * When I'm on the `/playlists/:id` page:
    * I can view the content of the playlist, as well as the associated songs.
      * So that I can view and interact with the playlists of other users.

### Updating playlists

* As a logged in user, I want to be able to edit my playlists by clicking an Edit button associated with the playlists on the individual playlist's page.
  * When I'm on the `/playlists/:id` pages:
    * I can click "Edit" to make permanent changes to playlists I have posted.
      * So that I can fix any errors I make in my playlists.

### Deleting playlists

* As a logged in user, I want to be able to delete my playlists by clicking a Delete button associated with the playlist on the individual playlist's page.
  * When I'm on the `/playlists/:id` pages:
    * I can click "Delete" to permanently delete a playlist I have posted.
      * So that when I realize I don't need that grouping of songs, I can delete it.

## Reviews

### Create reviews

* As a logged in user, I want to be able to create reviews for a playlist
  * When I'm on an individual playlists page:
    * I can create a review for that playlist
      * So that I make reviews for any playlist

### Viewing reviews

* As a logged in _or_ logged out user, I want to be able to view all reviews.
  * When I'm on the `/playlist/:id` page:
    * I can view all of the reviews for the playlist
      * So that I can read what other people think about the playlist

### Updating reviews

* As a logged in user, I want to be able to edit my reviews
  * When I'm on the `/playlist/:id`, or `/users/:id/reviews` pages:
    * I can edit my reviews
      * So that I can fix any errors I make when reviewing a playlist

### Deleting reviews

* As a logged in user, I want to be able to delete my reviews
  * When I'm on the `/users/:id/reviews` or the `/playlist/:id` pages:
    * I can delete my review
      * So that when I realize I actually don't like a playlist, I can remove remove my review

## Songs

### Save songs

* As a logged in user, I want to be able to save new songs to my profile.
  * When I'm on an individual songs page:
    * I can save that song to my profile
      * So that I can keep track of all of the individual songs that I like.

### Viewing songs

* As a logged in _or_ logged out user, I want to be able to view all songs.
  * When I'm on the `/songs/:id` page:
    * I can view all of the details for a song
      * So that I can read what artists worked on a song, and the song lyrics

### Updating Songs

* As a logged in user, I want to be able to edit my saved songs by moving them to different playlists
  * When I'm on the `/songs/:id`, or `/playlist/:id`, or `/users/:id` pages:
    * I can move a song from one playlist to another
      * So that I can fix any errors I make when deciding which playlist a song should be on.

### Deleting saved songs

* As a logged in user, I want to be able to delete my saved songs by clicking the heart beside the song anywhere that song appears.
  * When I'm on the `/song/:id`, `/users/:id/songs`, or the `/playlist/:id` pages:
    * I can click the heart icon to permanently delete remove a song from my saved songs.
      * So that when I realize I actually don't like a song, I can remove it