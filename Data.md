We will be getting our Data from several sources.

### Neighborhood Info

We will be scrapping [Wikipedia](https://en.wikipedia.org/wiki/Arrondissements_of_Paris) in order to retrieve information about the neighborhoods of Paris. There we can find a table with not only the name of all neighborhoods but also its area and population. Both of this fields are very important for our analysis. Area will allows to define the radius where we should focus our search for venues pertaining to that neighborhood. Population will help us define if a neighborhood is residential or commercial, in other words, will help us cluster the neighborhoods.

### Neighborhood Coordinates

Regarding coordinates for each of the neighborhoods of Paris,  we will use website [Latitude](https://latitude.to/) which has coordinates for several places in the world, including Paris's _arrondissements_.

### Venue Data

Finally we will be using **Foursquare** to obtain venue information for each neighborhood. We will be interested in getting number of venues in each neighborhood by type, number of total check-ins they receive and also how many of them are unique visitors. This last bit of information can help separate touristic neighborhoods from others since those should have a higher number of unique visitors.