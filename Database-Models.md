### Database Models

## Templates

All of our templates are html files. These files are dynamically populated with the information from our database models, and act as a way to visually display all of the information we have stored. Each one of our pillars has its own unique html template, in which a table is filled with a single page at a time. 
Models

The models for our project are spelled out in

    app/models.py

This file serves as a template for what each model should contain. For example, each instance of the house model has the attributes id, name, region, words, current lord, heir, and overlord. This way our database knows how each of the models should be formatted. 

## UML Diagram

Our models adhere to this UML diagram

![](https://raw.githubusercontent.com/ayeryn/cs373-idb/master/uml_image.jpeg)
