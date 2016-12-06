##2016-12-3

- Planning presentation
	- Austin
		- User Story
	- Cody
		- Demo (How it works)
	- Zac
		- Technologies


##2016-11-15

- Planning out final tasks
	- Austin
		- Integrating Reviews with Items
		- Placing review function on the main page
	- Cody
		- Creating User accounts in our own DB in the FB login process
		- Beautify everyone's page who needs it after they're done with functionality
	- Zac
		- Finish OMDB integration
		- Finish search page functionality

##2016-10-27

- Intervention with Sean
	- Terms of his continuing in the group:
		- 80% code coverage by Tuesday
		- No help from group members
		- Not allowed to miss another class

- Weekend Tasks
	- Updated PivotalTracker for the weekend
	- Cody
		- refine Facebook integration
		- user accounts in DB*
	- Zac
		- search page
		- advanced search
		- JSON Display
	- Austin
		- search index
		- main page
		- rating functionality
	- Bucket
		- connect friends
		- write tests

- Future Meetings
	- 10/28 5pm-8pm (Library)
	- 10/30 TBD
    
- Update Wiki<br>
        - add UML and Wireframes<br>
        - add slides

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
