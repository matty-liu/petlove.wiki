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

Preference Questions

Name | Data Type | Details
--- | --- | ---
* Gender: |		text |			optional
* Age Range: |		text |			optional
* Connection: |		text |			optional


Preferences are based on explicit factors, age/location preferences from the user profile and will be used to
filter the matches. 

Match questions are based on personality questions and give a compatibility rating based on the user's answers.

Questions

Name | Data Type | Details
--- | --- | ---
Personality Question |	text	|		optional
Foreign_key: user_id

Answers

Name | Data Type | Details
--- | --- | ---
Match Answers	|	string	|		optional
Foreign_key: user_id, question_id

Will use join table to connect users and answers.


Messages

Name | Data Type | Details
--- | --- | ---
Title: |		string	|		required
Body:	|		text |			required
Read:	|		boolean |			
	Foreign_key: sender_id
	Foreign_key: reciever_id