### Summary
GDP Map is a JavaScript data visualization project which uses world map to show each country's GDP.
The map will show different colors to indicate different amounts of GDP.


### Functionality & MVP
* When user hovers on the country in the map, the map will show the name of that country.
* When user chooses different year, the map will show all countries' GDP in that year.

### Libraries and Data
* [datamaps](https://github.com/markmarkoh/datamaps)
* jQuery
* GDP Data: [The World Bank](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD)

### Wireframe
![wireframe](https://github.com/chaofan85/GDP_Map/blob/master/docs/wireframe.png?raw=true)

### Architecture and Technologies
This project will be implemented with the following technologies:
* `JavaScript` and `jQuery` for manipulating the DOM
* `datamaps` library for rendering the world map

In addition, there's a JSON file with the GDP data in this project.

### Implementation Timeline
Day 1: Setup the world map in the `index` page and organize the data.

Day 2: Render map with GDP data with only the data in the latest year.

Day 3: Add slider to render the map to show the GDP in different years.

Day 4: Do some styling and add country information