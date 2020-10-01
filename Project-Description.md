# Project Description

The following are the technologies that are going to be used in this project: Python/MySQL/MongoDB/ElasticSearch. 
In addition, the web framework that will be used is Flask framework with Jinja2 templating. 

The basic features needed for the flask app are: 

Register a user with a username, First name, Last name, email, and password. Save the user data in MySQL database 
Login user (Validate the user information: username and password from MySQL). Make sure you use ORM to insert and query data in MySQL (Eg: SQLAlchemy) 
After user logs in, display a keyword search box. (Something like Google Search Box) 

In the backend, Add data(any type of data) in MongoDB as well as index the data in ElasticSearch. Make sure both the MongoDB and ES have the same data with same "_id" for every document (dump the data manually Eg. Calendar events data, flight data, etc.) 

Display search results from Elastic Search with pagination when a keyword search is made 
When a user clicks on any item from the search results a new tab should be opened to display the item details from MongoDB 

Bonus: Usage of ODMs for Elastic Search and MongoDB. (elasticsearch-dsl for ES and MongoEngine for MongoDB), Write scrapers to dump the data in MongoDB and ES 