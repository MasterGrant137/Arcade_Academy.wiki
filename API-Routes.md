## Reviews
* signed-in users can post new reviews
  * `POST /api/reviews`
* signed-in users can delete reviews they posted
  * `DELETE /api/reviews/:review_id`

## Review Likes
* signed-in users can like/unlike games
  * `POST /api/likes`
  * `PATCH /api/likes` (for unliking or changing like state)
* Bonus: signed-in users can like/unlike reviews of games
  * `POST /api/reviews/:review_id`

## Marked Games as Played/Not Played

