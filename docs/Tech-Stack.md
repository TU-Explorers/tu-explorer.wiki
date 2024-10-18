List of possible frameworks and technologies for every component of the project.

# Frontend
For the frontend we have yet to agree on a specific framework. We need a somewhat capable, not too bulky framework that can handle decently complex dynamic rendering. It should also not be too complex in order for new people to be able to learn it in a reasonable amount of time if they have never worked with it before. Our project will have a focus on frontend so this decision is important!

Possible options include:
- [Angular](https://angular.dev/overview) ... a lot of us have worked with it, familiar and capable, somewhat complex
- [React](https://react.dev/learn) ... more lightweight, easier to learn, popular so a lot of community support
- [Vue.js](https://vuejs.org/guide/introduction.html) ... very lightweight, modular, only use features that we need, i don´t think anyone has used it though however

# GeoServer
We are using an existing **GeoServer** run by the TU Wien. It contains all of the Geo Data about rooms, floor plans and buildings. The link to the project can be found [here](https://geoserver.org/). Just like the existing TUW Maps application, we will query information using the Web Map Service (WMS). The documentation for it can be found [here](https://docs.geoserver.org/latest/en/user/services/wms/index.html).

# Import Service
The import service will be built using **Python** due to its extensive tools for data scraping and parsing. Most things can be accomplished using pythons standard library and for more complex problems we will use [Selenium](https://www.selenium.dev/documentation/overview/) and/or [Beautiful Soup](https://beautiful-soup-4.readthedocs.io/en/latest/). 

# Backend
For our backend we need something that has a enough features to handle our various Rest API interfaces and interface with our database and our search service. 

Option A would be using Python. We could then use something like Flask for the Rest API which allows for fast development. Python also has very good support for MongoDB and ElasticSearch so that is also a plus.

Option B would be using Java along with a framework for JavaEE like Spring or Quarkus. Spring might be a little heavy but has all of the features we would ever need. Quarkus on the other hand is more light weight. It has great features and works especially well with container environments. In general JavaEE also has the advantage of handling a lot of things required for production. Things like configuration management, health monitoring and logging are all already provided.

# Database
To store all the data that we will accumulate from different sources, we will use **MongoDB**. Because our data is mainly unstructured and includes room data, events, buildings and general geo-data among other things, a document database was our choice. Another advantage is MongoDB's native support of geo-spatial data. A link to the documentation can be found [here](https://www.mongodb.com/docs/).

MongoDB also has connectors and plugins allowing our elastic search service to directly access the DB ([MongoDB Connector](https://www.elastic.co/guide/en/enterprise-search/current/mongodb-start.html), [Mongo River Plugin](https://github.com/richardwilly98/elasticsearch-river-mongodb)).

# Search Service
For a capable search solution, we will use **ElasticSearch**. It is an established leader in the field and the go-to tool for complex search. An overview of the project can be found [here](https://www.elastic.co/elasticsearch). 