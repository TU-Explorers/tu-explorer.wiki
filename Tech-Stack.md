List of possible frameworks and technologies for every component of the project.

# Frontend

# GeoServer
We are using an existing GeoServer run by the TU Wien. It contains all of the Geo Data about rooms, floor plans and buildings. The link to the project can be found [here](https://geoserver.org/). Just like the existing TUW Maps application, we will query information using the Web Map Service (WMS). The documentation for it can be found [here](https://docs.geoserver.org/latest/en/user/services/wms/index.html).

# Import Service

# Backend
To store all the data that we will accumulate from different sources, we will use MongoDB. Because our data is mainly unstructured and includes room data, events, buildings and general geo-data among other things, a document database was our choice. Another advantage is MongoDB's native support of geo-spatial data. A link to the documentation can be found [here](https://www.mongodb.com/docs/).

# Database

# Search Service
For a capable search solution, we will use Elasticsearch. It is an established leader in the field and the go-to tool for complex search. An overview of the project can be found [here](https://www.elastic.co/elasticsearch). 