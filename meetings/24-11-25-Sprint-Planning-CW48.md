---
title: 11/25 Sprint Planning CW48
---
# Sprint Planning, Week 48

November 25th, 2024, 15:00 - 16:00

Attendance: 
| Matrikelnummer | Last Name | First Name | Email | 
| -------- | -------- | -------- | ------- |
|12402384 	| Vranjes 	    | Marko 	| e12402384@student.tuwien.ac.at      |
|12027408 	| Ender 	    | Leonhard 	| leonhard.ender@tuwien.ac.at         |
|11915290 	| Stromberger 	| Alexander | alexander.stromberger@tuwien.ac.at  |
|12024704 	| Ploner 	    | Alex 	    | e12024704@student.tuwien.ac.at      |
|12433704 	| Kulic 	    | Ilija 	| e12433704@student.tuwien.ac.at      |
|11911128 	| Rabmer 	    | Josef 	| josef.rabmer@tuwien.ac.at           |


### Discussion of Last Sprint:
- search bar, frontend improvements, backend api spec implementation are done
- elastic search setup ticket was extended and remains a wip (minimum setup is included in backend merge)
- importer ticket (tiss + geoserver) is 80% done

### Planning for Next Sprint:
- importer ticket will be completed by Ilija
  - additional ticket for importing person data (#42) 
- extended search functionality (#43)
  - full text elastic search and geosearch
  - work split between AlexS and Josef
- add HTU event import functionality to importer (#45), assigned to AlexP
- implement explore page (#44), assigned to Marko
- integrate the mvp implementations from the last sprint and make sure they actually run on kubernetes (#46), assigned to Leonhard


### General Discussion:
- what is searchable:
  - person by name (person geoobject)
  - "notes" field not searchable
  - only text search, no geolocations etc.
- we use unit tests for search endpoint
  - test basic hard requirements, like finding a well-known lecture hall by its name
- problem with backend tests in pipeline: for testing, a mongodb instance is required, but currently it's not possible to launch docker containers in the pipeline
  - potentially there is a way to launch a mongodb, or mock the database (see issue #39)
- frontend tests don't work
  - test environment doesn't fulfill the requirements for mapbox
  - same for axios
  - addressed by issue #41 


### Misc. Decisions:
- office hours not included in data (or anywhere else in the project, i.e. out of scope)

### Organizational
- Leonhard can't attend the Jour Fixe on Nov 26th
  - Marko is going to take notes instead