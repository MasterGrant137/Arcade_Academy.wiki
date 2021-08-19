## Reviews
* signed-in users can post new reviews
  * `POST /api/games/:game_id/new_review`
* signed-in users can delete reviews they posted
  * `DELETE /api/games/:game_id/:review_id`

## Review Likes
* signed-in users can like/unlike games
  * `POST /api/games/:game_id/likes`
  * `POST /api/games/:game_id/likes`
* Bonus: signed-in users can like/unlike reviews of games
  * `POST /api/games/:game_id/:review_id`

## Marked Games as Played/Not Played

