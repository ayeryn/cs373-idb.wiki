# Search Capabilities

Users can search our website by using the search bar at the top of the page in the navigation bar. The search bar is a form, and when the search icon is pressed, the form is submitted. The form is a simple text input form that was created in our navigation bar html file. The information entered into the form is then sent to our search method inside our ```views.py```. 

Within our ```views.py``` file there is a method called search. This method takes in a phrase and performs search queries on our database. Our database is not very big and we have no intention of it growing so a simple SQL query does suffice in this case. We use the phrase that our form passes into the method. We then modify the phrase so that it can be included into SQL queries. 

In our SQL queries, we simply union between the 3 models and if the name matches, we return the entry name and the model name. 

Finally, we run 2 SQL queries, one using AND and one using OR. These results are then passed along to our search results page where 2 tables are shown. The exact results table shows the results of the **AND** query and the similar results table shows the results of the **OR** query. 