Report

Introduction:  
	&nbsp;&nbsp;&nbsp;&nbsp; You know nothing is an internet database with all things Game of Thrones. The goal of this site is to allow users to easily navigate through the plethora of information that comes from the six seasons of this television show on HBO using a beautiful GUI. The following report will outline the design choices that were made in the building of this website, and will also give details about the steps taken in implementing those design choices.

Use case:  
	&nbsp;&nbsp;&nbsp;&nbsp; Anyone who has watched the show Game of Thrones, or read the books that compose the ice and fire series, knows that information in the Game of Thrones universe is abundant and confusing. Important characters and houses are introduced each episode or chapter, and understanding connections between these new houses and characters is often difficult. This site aims to enhance the way a user explores the world of ice and fire, allowing them to search and discover relationships between our pillars of episodes, houses and characters. The use of our website, or provided API, allows viewers and readers to seamlessly create a clearer picture and fully immerse themselves in all things ice and fire. 

Frontend:

Structure  
	&nbsp;&nbsp;&nbsp;&nbsp; The content of this site is largely modeled after the site IMDB, using the domain of Game of Thrones. Similarly to how IMDB organizes its data into the pillars of movies/TV shows and actors, we decided to organize the information from the Game of Thrones universe into the pillars of episodes, houses, and characters. These three were chosen due to their importance in organizing and understanding all the information of the show. The Episodes pillar breaks the information up into the chunks in which most viewers digest  the new information of the show. Understanding the characters and houses involved and the events that occur with each new episode is integral. The pillar of houses was chosen as it is a way the show and books in this series organizes the characters. Many of the traits of a character and the relationships that character forms can be traced back to the house they belong to. To fully understand the dynamic in the seven kingdoms, one must fully understand how the houses relate to one another. The pillar of character was chosen because when it comes down to it, characters are the most basic block of the show. The plot focuses around the characters and their interactions with one another. While it may not be necessary to know every one of the thousands of characters, many characters characters will go long periods between being mentioned. Having a way to easily search through characters, see their houses, and be able to go back to the episodes that the character has appeared in before is extremely important for every viewer that doesn’t have a photographic memory.
	&nbsp;&nbsp;&nbsp;&nbsp; Each of the the main pillars we have chosen has five key attributes defined to describe it. The attributes are as follows:
Episodes: Name, Title, Father, Mother, Spouse, Allegiances, and Played By
Houses: Name, Region, Words, Current Lord, Heir, and Overlord
Characters: Name, Season, Previous Episode, Next Episode, Characters

The episode pilliar is connected to to the characters who appeared in that particular episode.
The house pillar is connected to the characters who are the current lord of the house and the heir to the house.
The characters pillar is connected to the house pillar of the house a character has allegiance to.
We believe this structure and organization of the site make it easiest for the user to get all the information they would want to know.

Design  
	&nbsp;&nbsp;&nbsp;&nbsp; When deciding how to style this site we wanted to give it a similar feel to the show. The show is often very dark and ominous. While watching, the viewer is in constant fear that something bad is about to happen. The occasional glimmer of hope keeps viewers waiting for something good to happen that is long lasting. To create this effect we start with our landing paging having a lighter color pallet. As the user gets deeper and deeper into the site the pages start to have a darker and darker theme.
	&nbsp;&nbsp;&nbsp;&nbsp; With the use of Bootstrap we were able to create an app that is functional and beautiful across multiple platforms, including mobile. The bootstrap framework includes HTML, CSS and Javascript, allowing the those building the frontend of this site that is responsive and dynamic, while being easy to use and customize to the needs of the site. Making use of one, or many of Bootstrap’s predefined templates allows for developers to build better looking sites with less effort. For our navigation bar we made use of the fixed top navbar template, for our splash page we used the carousel template.
	&nbsp;&nbsp;&nbsp;&nbsp; The navigation bar that persists on all pages of the site allows the user to easily navigate to the pages he or she would like to explore. The Navigation bar contains links to a page for each of our pillars, the site’s about page, and two ways to navigate to the splash page. The user can get to the splash page by clicking either the ‘home’ button or on the words ‘you know nothing.’ We were able to get the navbar to persist using AngularJS to include the navbar on every HTML page.
	&nbsp;&nbsp;&nbsp;&nbsp; When the user navigates the the about page they will find information about the members of the group who created this project and other information that is relevant to the building of this site.
	&nbsp;&nbsp;&nbsp;&nbsp; When the user navigates to the pages for each one of our pillars they will find a model that contain individual elements for each pillar and their associated attributes. These models can be sorted in ascending and descending order based on each attribute  by clicking on the toggle arrow. We also used a script to toggle the orientation of the arrow to indicate which column is being used for sorting. Clicking one of the elements of a pillar will link the user to an individual pillar page. These pages link back to the main pillar page. 
	&nbsp;&nbsp;&nbsp;&nbsp; The dynamic rendering of a new page by clicking on a link is done by the use of Flask. All images and scripts are also dynamically rendered using Flask. 
	&nbsp;&nbsp;&nbsp;&nbsp; Our app makes use of Javascript to make out site interactive to user input. For phase one of our project, most of our Javascript was used in the sorting of the models. We also make use of an open source Javascript library to have different quotes from the show being typed out on the splash page.

Backend:

Routing  
        &nbsp;&nbsp;&nbsp;&nbsp; The backend is Python with the Flask framework. In our application file, the routing is taken care of to all of the different pages so that when you click on a link, it is specified to link to a specific route which then renders a template. Right now we have all of the routes for each page manually coded. 	
	

Hosting  
        &nbsp;&nbsp;&nbsp;&nbsp; The application itself is hosted on AWS using elastic beanstalk. The process for hosting the application was pretty straight forward. We started off installing the elastic beanstalk cli on our machines. From there, inside of our project directory, we initialized an elastic beanstalk application using the command   

&nbsp;&nbsp;&nbsp;&nbsp;  ```eb init```  

Once elastic beanstalk was initialized, it was time to create a new environment. Running the command     

&nbsp;&nbsp;&nbsp;&nbsp; ```eb create```  

creates that new environment. Part of this step is specifying your application name and the domain the application would run on.  At this point, all of the code that we committed to github would be served to domainname.elasticbeanstalk.com. Every time we change the code, it must simply be pushed to our branch on github and then running the command “eb deploy” updates our website. We bought a domain name through namecheap that we wanted our application to point to so we used AWS route 53 to achieve that. On the namecheap side, we configured the CNAME to point to our elastic beanstalk address and our URL to redirect to the domain name we bought. On the AWS side, we created a new hosted zone with our elastic beanstalk domain. Now our application can be found at our specified domain. Our application is currently comprised of static pages. When using Flask, there needs to be a specified static folder apart from the templates. The javascript files, css files, and images should all live in the static folder. The only files that should be in the templates folder are the html files. A little bit of configuration also has to take place for these files to all sync up. In the main directory, a   

&nbsp;&nbsp;&nbsp;&nbsp; ```.ebextensions```

 folder needs to be created. Within that folder, the file   
 
&nbsp;&nbsp;&nbsp;&nbsp; ```python.config```
 
needs to be created. This configuration file is responsible for telling AWS that there is a python application that contains static files. 

Templates  
	&nbsp;&nbsp;&nbsp;&nbsp; All of our templates are html files. Currently, we have populated the files with data ourselves. Therefore, we have one html file for every page. In another phase, we plan on implementing one template for every model that data can be fed into. 

Models  
	&nbsp;&nbsp;&nbsp;&nbsp; The models for our project are spelled out in   

```app/models.py```

 This file serves as a template for what each model should contain. For example, each instance of the house model has the attributes id, name, region, words, current lord, heir, and overlord. This way our database knows how each of the models should be formatted. Currently, our database in empty, but in an upcoming phase we will be populating the database with data, in which case our models.py will come in handy. 
	
Running our Application Locally  
	&nbsp;&nbsp;&nbsp;&nbsp; These are the steps you should take if you want to run our application locally on your machine.   

 &nbsp;&nbsp;&nbsp;&nbsp; 1) Clone our git repo   

&nbsp;&nbsp;&nbsp;&nbsp; ```git clone https://github.com/ayeryn/cs373-idb.git```

&nbsp;&nbsp;&nbsp;&nbsp; 2) Start the virtualenv

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ```source venv/bin/activate```
 
 &nbsp;&nbsp;&nbsp;&nbsp; 3) Install the requirements   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ```pip install -r requirements.txt```

  
&nbsp;&nbsp;&nbsp;&nbsp; 4) Run the application    

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ```python application.py```

API:  
        &nbsp;&nbsp;&nbsp;&nbsp; Our API supports GET requests for listing all episodes, houses, and characters. It also supports GET requests for a specific episode, house, or character by id. At this point in the development process, we have no intention of supporting POST, UPDATE, or DELETE.