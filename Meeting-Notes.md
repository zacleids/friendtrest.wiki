##2016-09-22
		
- Database technology?
	- NOSQL officially
		- DynamoDB, Redis, other options?
			- DynamoDB suggested by AWS and will be demoed
			- Redis is threadsafe & asynchronous
- Can we store Java objects in the database?
	- http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBMapper.html
- UML
	- User
	- Review
	- Reviewable objects
		- Abstract Item inherited by Book, Movie, Music
		- Reviewable Interface?
		- id and ISBN same thing?
- Friends & Followers?
	- Friends for now
- Roles for Acceptance Tests
	- Zac
		- Movie search/query
		- Retrieve Review objects for a movie
	- Sean
		- Changing password
		- Account information
	- Austin
		- Submit review/form
		- Click review
	- Cody
		- Login
		- Account Edit


##2016-10-13

- Urgent Tasks (In order of importance)
	- Cody
		1. Login Page
			- Cosmetic (DONE)
			- Functionality
		2. Facebook Login
	- Zac
		1. Database
		2. Search
		3. Add data (Admin)
	- Austin
		1. Dashboard
			- Cosmetic
			- Link to other pages
			- Display dummy content
		2. Database
	
	- Everyone
		1. Data
		2. Logout
		3. Record Reviews
