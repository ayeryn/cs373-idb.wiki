## RESTful API: API:
 	Our API supports GET requests for listing all episodes, houses, and characters. It also supports GET requests for a specific episode, house, or character by id. At this point in the development process, we have no intention of supporting POST, UPDATE, or DELETE.
 ** see https://github.com/Sethalopod/cs373-idb/wiki/API-Endpoints **
## Database Models:
	
### Templates
 	All of our templates are html files. These files are dynamically populated with the information from our database models, and act as a way to visually display all of the information we have stored. Each one of our pillars has its own unique html template, in which a table is filled with a single page at a time. 
Models
 	The models for our project are spelled out in
app/models.py
This file serves as a template for what each model should contain. For example, each instance of the house model has the attributes id, name, region, words, current lord, heir, and overlord. This way our database knows how each of the models should be formatted. Currently, our database in empty, but in an upcoming phase we will be populating the database with data, in which case our models.py will come in handy.
