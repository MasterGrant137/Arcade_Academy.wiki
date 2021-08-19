## "/"
The main home screen with a bunch of games, reviews, etc.
* GET /

## /profile
a users profile page that they will see when they are logged in.
can post to it if they are to change the 'played' status of any of their games.
* GET /profile
* POST(or PATCH or PUT?) /profile

## /profile/:profile_id
if we get to having friends, you could look at a friends profile page (or strangers profile page)
* GET /profile/:profile_id

## /signup
the sign up page. takes their info and makes them a profile. redirects to where they were (unless this proves too difficult, then it will redirect to their profile page)
* GET /signup
* POST /signup

## /login
form where they log in. Will redirect to where they were before logging in (or to where their own page if going back is too difficult)
* GET /login
* POST /login

## /games/:game_id
the profile page for any 1 game in the database. shows all the reviews and scores for that game. 
* GET /games/:game_id
* POST /games/:game_id

## /games/:game_id/new-review
form for where you would submit a new review for a game/:game_id page
* GET /games/:game_id/new-review
* POST /games/:game_id/new-review
