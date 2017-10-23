PetLove (okCupid Clone) - Schema

https://docs.google.com/document/d/1vaob1dS1c0oLN5fUeiSNRdqQklHGoWrfEfwaMXo4oKc/edit?usp=sharing

Users

Name | Data Type | Details
--- | --- | ---
Username: |		string	|		required
Password Digest: |	string	|		required
Session Token: |	string	|		required
First Name: |		string	|		required
Last Name: |		string	|		required
Type: |			string	|		required
Birthday: |		datetime/string |	required
Profile: |		text |			optional
Location: |		string |		optional
Gender: |		string |		optional
Age Range Min: |		int |			optional
Age Range Max: |		int |			optional
Connection: |		string |		optional


Preferences are based on explicit factors, age/location preferences from the user profile and will be used to
filter the matches. 

Match questions are based on personality questions and give a compatibility rating based on the user's answers.

Questions

Name | Data Type | Details
--- | --- | ---
Personality Question |	text	|		required
user_id | int | required, foreign_key 

Answers

Name | Data Type | Details
--- | --- | ---
Personality Answer	|	string	|		optional
user_id | int | required, foreign_key
question_id | int | required, foreign_key

Will use join table to connect users and answers.


Messages

Name | Data Type | Details
--- | --- | ---
Title: |		string	|	required
Body:	|		text |		required
Read:	|		boolean |	required		
sender_id | int | required, foreign_key 
receiver_id | int | required, foreign_key 