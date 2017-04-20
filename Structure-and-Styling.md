# Structure and Styling

## Structure

The content of this site is largely modeled after the site IMDB, using the domain of Game of Thrones. Similarly to how IMDB organizes its data into the pillars of movies/TV shows and actors, we decided to organize the information from the Game of Thrones universe into the pillars of episodes, houses, and characters. These three were chosen due to their importance in organizing and understanding all the information of the show. The Episodes pillar breaks the information up into the chunks in which most viewers digest the new information of the show. Understanding the characters and houses involved and the events that occur with each new episode is integral. The pillar of houses was chosen as it is a way the show and books in this series organizes the characters. Many of the traits of a character and the relationships that character forms can be traced back to the house they belong to. To fully understand the dynamic in the seven kingdoms, one must fully understand how the houses relate to one another. The pillar of character was chosen because when it comes down to it, characters are the most basic block of the show. The plot focuses around the characters and their interactions with one another. While it may not be necessary to know every one of the thousands of characters, many characters characters will go long periods between being mentioned. Having a way to easily search through characters, see their houses, and be able to go back to the episodes that the character has appeared in before is extremely important for every viewer that doesn’t have a photographic memory.

## content

Each of the the main pillars we have chosen has five key attributes defined to describe it. The attributes are as follows: Episodes: Name, Title, Father, Mother, Spouse, Allegiances, and Played By Houses: Name, Region, Words, Current Lord, Heir, and Overlord Characters: Name, Season, Previous Episode, Next Episode, Characters

The episode pilliar is connected to to the characters who appeared in that particular episode. The house pillar is connected to the characters who are the current lord of the house and the heir to the house. The characters pillar is connected to the house pillar of the house a character has allegiance to. We believe this structure and organization of the site make it easiest for the user to get all the information they would want to know.

## Styling

When deciding how to style this site we wanted to give it a similar feel to the show. The show is often very dark and ominous. While watching, the viewer is in constant fear that something bad is about to happen. The occasional glimmer of hope keeps viewers waiting for something good to happen that is long lasting. To create this effect we start with our landing paging having a lighter color pallet. As the user gets deeper and deeper into the site the pages start to have a darker and darker theme.  

With the use of Bootstrap we were able to create an app that is functional and beautiful across multiple platforms, including mobile. The bootstrap framework includes HTML, CSS and Javascript, which allows for the building the frontend of this site to be responsive and dynamic. Bootstrap is also easy to use and customize to the needs of the site. Making use of one, or many of Bootstrap’s predefined templates allows for developers to build better looking sites with less effort. 

After two iterations, we decided that our site's theme colors were too dark and hindering readability. We decided to do a complete overhaul of styling. We found new photos to uses as the background of our splash page and decided to model the styling of our site from those. We kept similar ideas from our original styling such as the site's theme getting darker the farther you go. Here are some pictures of our original styling to show the progression:

![Old splash page](https://github.com/ayeryn/cs373-idb/blob/dev/Screen%20Shot%202017-04-11%20at%208.00.48%20PM.png)

![Old model page](https://github.com/ayeryn/cs373-idb/blob/dev/Screen%20Shot%202017-04-11%20at%208.01.06%20PM.png)

![Old about page](https://github.com/ayeryn/cs373-idb/blob/dev/Screen%20Shot%202017-04-11%20at%208.01.15%20PM.png)

You can see how the site currently looks at www.youknownothing.fyi.

## User FLow

The navigation bar that persists on all pages of the site allows the user to easily navigate to the pages he or she would like to explore. The Navigation bar contains links to a page for each of our pillars, the site’s about page, and two ways to navigate to the splash page. The user can get to the splash page by clicking either the ‘home’ button or on the words ‘you know nothing.’ We were able to get the navbar to persist using AngularJS to include the navbar on every HTML page. 
 	
When the user navigates the the about page they will find information about the members of the group who created this project and other information that is relevant to the building of this site.  	

When the user navigates to the pages for each one of our pillars they will find a model that contain individual elements for each pillar and their associated attributes. These models can be sorted in ascending and descending order based on each attribute by clicking on the toggle arrow. We also used a script to toggle the orientation of the arrow to indicate which column is being used for sorting. Clicking one of the elements of a pillar will link the user to an individual pillar page. These pages link back to the main pillar page. 
 	
The dynamic rendering of a new page by clicking on a link is done by the use of Flask. All images and scripts are also dynamically rendered using Flask.  	

Our app makes use of Javascript to make out site interactive to user input. For phase one of our project, most of our Javascript was used in the sorting of the models. We also make use of an open source Javascript library to have different quotes from the show being typed out on the splash page.