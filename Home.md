#Open Brew Format Description
Here we go with some documentation. Each field will appear by it's name, type and description.

## Supported Unit Types
Some elements need a concrete specification of their unit types. The supported unit types for the respective element are  defined below.  

| Element    | Type   | Possible Values                   |
|------------|--------|-----------------------------------|
| volumeUnit | string | liter, milliliter                 |
| weightUnit | string | kilogram, gram                    |
| ratioUnit  | string | gramPerLiter, percent             |
| tempUnit   | string | celsius, fahrenheit, kelvin       |
| timeUnit   | string | hour, minute, second, millisecond |
| tasteUnit  | string | ibu                               |
| chemicalUnit| string | dh, ppm                           |

## Elements in order of their apperance

#### Document Body  
| openBrewVersion    | string | Defines the version of the Open Brew Format (major.minor.patch)                          |
|--------------------|--------|------------------------------------------------------------------------------------------|
| encoding           | string | Defines the encoding of the current json document, standard ist "UTF-8"                  |
| recipeName         | string | The Name of the beer brewing recipe                                                      |
| recipeVersion      | int    | Defines the version of the recipe. Every change increases the value by 1, beginning by 1 |
| brewStyle          | string | Brew style, i. e. "Amber Lager". Freetext, too much variations here                      |
| descriptions       | array  |                                                                                          |
| totalAmount        | object |                                                                                          |
| originalWort       | object |                                                                                          |
| hightGravityFactor | object |                                                                                          |
| bitterness         | object |                                                                                          |
| carbonDioxide      | object |                                                                                          |
| author             | object | Provides information about the author of the current recipe                              |
| ingredients        | object |                                                                                          |
| brewSteps          | array  |                                                                                          |

#### Author
| Element  | Type   | Description                    |
|----------|--------|--------------------------------|
| alias    | string | The brewer alias of the author |
| forename | string | Forename of the author         |
| surname  | string | Surname of the author          |
| url      | string | Homepage of the author         |

#### Expected Result
			"expectedResult": {
				"totalAmount": {
					"amount": 20,
					"unit": "litre",
					"display": "L"
				},
				"originalExtract": {
					"amount": 13.5,
					"unit": "percent",
					"display": "°P"
				},
				"bitterness": {
					"amount": 26,
					"unit": "ibu"
				},
				"colourEbc": 20.7,
				"carbonDioxide": {
					"amount": 5,
					"unit": "gramsPerLitre",
					"display": "g/Liter"
				}
			}

## Recurring Types

#### Multi language texts
| Element  | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| language | string | Defines the language by ISO 639-1, i. e. "en" |
| text     | string | The text value in the specified language      |