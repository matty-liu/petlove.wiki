Frontend Routes
* `/login`
* `/signup`
* `/home` 			- homepage
* `/users/:userId` 		- user profile
* `/questions`
* `/messages` 			- index messages
* `/messages/new`		- create message
* `/messages/show` 		- show messages

API Endpoints

users
* `GET /api/users`			- returns the user information
* `POST /api/users`			- sign up
* `PATCH /api/users/:user_id`		- edit user info
* `GET /api/users/:user_id`		- individual user show page

session
* `POST /api/session`			- sign in user
* `DELETE /api/session`

messages
* `GET /api/messages?user_id`		- returns all messages (filtered by data/params)
* `POST /api/messages/:user_id`		- creates a message
* `GET /api/messages/:message_id`	- show specific message

questions/answers
* `GET /api/questions/` 			- returns all questions (filtered by data/params)
* `POST /api/questions/question_id/answer`	-post answer
* `PATCH /api/questions/question_id/answer`	-edit answer
