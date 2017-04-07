### Hosting

## AWS

The application itself is hosted on AWS using elastic beanstalk. The process for hosting the application was pretty straight forward. We started off installing the elastic beanstalk cli on our machines. From there, inside of our project directory, we initialized an elastic beanstalk application using the command

     eb init

Once elastic beanstalk was initialized, it was time to create a new environment. Running the command

     eb create

creates that new environment. Part of this step is specifying your application name and the domain the application would run on. At this point, all of the code that we committed to github would be served to domainname.elasticbeanstalk.com. Every time we change the code, it must simply be pushed to our branch on github and then running the command “eb deploy” updates our website. We bought a domain name through namecheap that we wanted our application to point to so we used AWS route 53 to achieve that. On the namecheap side, we configured the CNAME to point to our elastic beanstalk address and our URL to redirect to the domain name we bought. On the AWS side, we created a new hosted zone with our elastic beanstalk domain. Now our application can be found at our specified domain. Our application is currently comprised of static pages. When using Flask, there needs to be a specified static folder apart from the templates. The javascript files, css files, and images should all live in the static folder. The only files that should be in the templates folder are the html files. A little bit of configuration also has to take place for these files to all sync up. In the main directory, a

     .ebextensions

folder needs to be created. Within that folder, the file

     python.config

needs to be created. This configuration file is responsible for telling AWS that there is a python application that contains static files.