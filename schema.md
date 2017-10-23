PetLove (okCupid Clone) - Schema

https://docs.google.com/document/d/1vaob1dS1c0oLN5fUeiSNRdqQklHGoWrfEfwaMXo4oKc/edit?usp=sharing

# Users
* Username: 		string			required
* Password Digest:	string			required
* Session Token:	string			required
* First Name: 		string			required
* Last Name: 		string			required
* Type: 		string			required
* Birthday: 		datetime		required
* Profile: 		text 			optional
* Location: 		text 			optional

Preference Questions
* Gender:			text			optional
* Age Range:		text 			optional
* Connection:		text 			optional


Preferences are based on explicit factors, age/location preferences from the user profile and will be used to
filter the matches. 

Match questions are based on personality questions and give a compatibility rating based on the user's answers.

Questions
* Personality Question	text			optional
	Foreign_key: user_id

Answers
* Match Answers		string			optional
	Foreign_key: user_id
	Foreign_key: question_id

Will use join table to connect users and answers.


Messages
* Title: 			string			required
* Body:			text			required
* Read:			boolean			
	Foreign_key: sender_id
	Foreign_key: reciever_id