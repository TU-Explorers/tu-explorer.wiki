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


![1070087967294631976-i-1296810385839493200-gc-1293925853264089152-1293925853612212274-11683.600000023](uploads/162da5a9d800bc6e00100a90d9395cb9/1070087967294631976-i-1296810385839493200-gc-1293925853264089152-1293925853612212274-11683.600000023.png)