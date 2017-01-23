#Open Brew Format Description
All field descriptions use the format `name`:`type`:`description`

#### Document Body  
`openBrewVersion`: Defines the version of the Open Brew Format, i. e. "1.0.0"  
`encoding`: Defines the encoding of the current json document, standard ist "UTF-8"  
`recipes` An array containing the beer recipes

#### Recipe
`version`: Defines the version of the recipe. Every change increases the value by 1  
`type`: Brew type, i. e. "Amber Lager. Do we need an enumeration here?
`name`: Name of the recipe in multiple languages. 