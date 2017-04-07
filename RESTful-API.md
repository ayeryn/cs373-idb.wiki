### RESTful API

## API

Our API supports GET requests for listing all episodes, houses, and characters. It also supports GET requests for a specific episode, house, or character by id. At this point in the development process, we have no intention of supporting POST, UPDATE, or DELETE.

## Examples

The following are examples of our supported GET requests:

### List All Episodes:

GET: http://youknownothing/api/episodes

Response 200 (application/json)

Body:

        {
            "episodes": [
                {
                    "name": "The Kingsroad", 
                    "predecessor": "Winter Is Coming", 
                    "season": 1, 
                    "successor": "Lord Snow"
                }, 
                {
                    "name": "Lord Snow", 
                    "predecessor": "The Kingsroad", 
                    "season": 1, 
                    "successor": "Cripples, Bastards, and Broken Things"
                }, 
                {
                    "name": "Winter Is Coming", 
                    "predecessor": null, 
                    "season": 1, 
                    "successor": "The Kingsroad"
                },
                {
                    ...
                }
            ]
        }
        
### Get Information on Specific Episode 

GET: http://youknownothing.fyi/api/episodes/{name}

Parameters

    name (String) - name of the specific episode

Response 200 (application/json)

Body:

        {
            "episode": {
                "name": "Winter Is Coming", 
                "predecessor": null, 
                "season": 1, 
                "successor": "The Kingsroad"
            }
        }
        
### List All Houses:

GET: http://youknownothing/api/houses

Response 200 (application/json)

Body:

        {
            "houses": [
                    {
                        "current_lord": null, 
                        "name": "Henly (House Ashford)", 
                        "overlord": null, 
                        "region": null, 
                        "title": null
                    }, 
                    {
                        "current_lord": null, 
                        "name": "Norren (House Mooton)", 
                        "overlord": null, 
                        "region": null, 
                        "title": "Maester"
                    }, 
                    {
                        "current_lord": null, 
                        "name": "House of the Undying servitor", 
                        "overlord": null, 
                        "region": null, 
                        "title": null
                    }, 
                    {
                        ...
                    }
            ]
        }

### Get Information on Specific House

GET: http://youknownothing.fyi/api/houses/{name}

Parameters

    name (String) - name of the specific house

Response 200 (application/json)

Body:

        {
            "house": {
                "current_lord": null, 
                "name": "House Stark", 
                "overlord": "House Baratheon of King's Landing", 
                "region": "North", 
                "title": "King in the North"
            }
        }
        
### List All Characters:

GET: http://youknownothing/api/characters

Response 200 (application/json)

Body:

        {
            "characters": [
                {
                    "actor": null, 
                    "father": null, 
                    "house": "House Hightower", 
                    "mother": null, 
                    "name": "Abelar Hightower", 
                    "spouse": null, 
                    "titles": "Ser"
                }, 
                {
                    "actor": null, 
                    "father": null, 
                    "house": "House Frey", 
                    "mother": null, 
                    "name": "Addam Frey", 
                    "spouse": null, 
                    "titles": "Ser"
                }, 
                {
                    "actor": null, 
                    "father": null, 
                    "house": null, 
                    "mother": null, 
                    "name": "Addam", 
                    "spouse": null, 
                    "titles": "Ser"
                },
                {
                    ...
                }
        ]
    }

### Get Information on Specific Character 

GET: http://youknownothing.fyi/api/characters/{name}

Parameters

    name (String) - name of the specific character

Response 200 (application/json)

Body:

        {
            "character": {
                "actor": null, 
                "father": null, 
                "house": "House Stark", 
                "mother": null, 
                "name": "Jon Snow", 
                "spouse": null, 
                "titles": "Lord Commander of the Night&apos;s Watch"
            }
        }
