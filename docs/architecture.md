---
title: Architecture
---


```mermaid
classDiagram
    class POIType{
        <<enumeration>>
        STUDY_HALL
        CANTEEN
        FACHSCHAFT
    }

    class GeoObject {
        +string name
    }
    GeoObject "*" --> "1" Location: locatedAt

    class TemporaryNotification {
        +string notification
        +timestamp fromTime
        +timestamp untilTime
    }
    GeoObject "*" --> "*" TemporaryNotification: hasNotification


    class DataSource {
        +string name
        +timestamp lastUpdated
    }
    DataSource *-- GeoObject: importedFrom

    class Event {
        +string description
        +timestamp fromTime
        +timestamp untilTime
    }
    GeoObject <|-- Event

    class Lecture {
        +string name
    }

    class Person {
        +string contactDetails
        +string officeHours
    }
    GeoObject <|-- Person

    class Location {
        +double latitude
        +double longitude
        +uint floor
    }

    class POI {
        +POIType type
        +string description
    }
    GeoObject <|-- POI

    class Room {
        +string roomCode
    }
    GeoObject <|-- Room
    Room "*" <-- "*" Lecture: usesRoom
    Wing <-- Room

    class Wing {
    }
    GeoObject <|-- Wing

    class Building {
        +string address
    }
    GeoObject <|-- Building
    Building *-- Wing


```

## Deployment Diagram (C4)
WIP


```mermaid
C4Deployment
title TUW Navigator Deployment

Deployment_Node(mob, "User's Mobile Device", "Android or iOS") {
    Container(mobile, "Single Page App", "Provides the User Interface")
}

Deployment_Node(nav, "TUW Navigator", "K8S Cluster") {
    Container(backend, "Backend", "Provides REST APIs for the frontend and importers")
    Container(elastic, "ElasticSearch", "Indexes the geodata to make it full-text searchable")
    Container(mongo, "MongoDB", "Central source-of-truth for the geodata")
}

Deployment_Node(tuw, "TU Wien", "TU Wien data center") {
    Container(geoserver, "GeoServer", "Map data and Routing")
    Container(tiss, "TISS", "TU Wien Information System")
}

Deployment_Node(imp, "TUW Navigator Importer") {
    Container(tissimp, "TISS Importer", "Extracts data from TISS")
    Container(htuimp, "HTU Events Importer", "Extracts data from HTU Events")
}

Rel(mobile, geoserver, "Requests map tiles")
Rel(mobile, backend, "Uses the Backend's APIs")
Rel(backend, mongo, "Writes and reads geodata")
Rel(backend, geoserver, "Makes navigation, reverse geocoding requests")
Rel(elastic,mongo, "Syncs data")
Rel(backend, elastic, "Searches geodata")
Rel(backend, tiss, "Requests user's ICAL calendar")

Rel(tissimp, backend, "Imports TISS data")
Rel(tissimp, tiss, "Requests room and adressbook data")
Rel(htuimp, backend, "Imports HTU event data")
```

![1070087967294631976-i-1296810385839493200-gc-1293925853264089152-1293925853612212274-11683.600000023](uploads/162da5a9d800bc6e00100a90d9395cb9/1070087967294631976-i-1296810385839493200-gc-1293925853264089152-1293925853612212274-11683.600000023.png)