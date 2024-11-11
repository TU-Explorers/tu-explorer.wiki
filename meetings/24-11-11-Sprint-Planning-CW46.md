---
title: 11/11 Sprint Planning CW46
---
# Sprint Planning, Week 46

November 11th 2024, 18:00 - 19:00

Attendance: 
| Matrikelnummer | Last Name | First Name | Email | 
| -------- | -------- | -------- | ------- |
| 12402384 | Vranjes 	    | Marko 	| e12402384@student.tuwien.ac.at      |
| 12027408 | Ender 	    | Leonhard 	| leonhard.ender@tuwien.ac.at         |
| 11915290 | Stromberger    | Alexander | alexander.stromberger@tuwien.ac.at  |
| 12024704 | Ploner 	    | Alex      | e12024704@student.tuwien.ac.at      |
| 12433704 | Kulic 	    | Ilija 	| e12433704@student.tuwien.ac.at      |
| 11911128 | Rabmer 	    | Josef 	| josef.rabmer@tuwien.ac.at           |



### Discussion of last sprint:
- Backend setup: merged
- API spec: is undergoing very minor changes, will be merged later today
- Docker compose: done, will be merged today
  - new issue for creating (multi-stage) docker files
- frontend setup: merge request filed today, will be reviewed by tomorrow
- importer setup: merged 
- testing strategy wiki page: done
- SCRUM guidelines and Veranstaltungskalender Analysis remain in backlog


### Planning for next sprint:
- three issues for frontend: search, info window, and map rework
- one issue for setting up elasticsearch
- one issue for gathering room data from tiss and the geoserver to facilitate search
- one issue for implementing api spec in backend


### General Discussion:
- should we work contract-first on the backend?
  - implement api as good as we can OR generate resources from spec and implement
  - will be decided by Josef and AlexS next week
- what happens if the importer tries to add the same event twice?
  - importer has to guarantee that no event is added twice with different ids
-  Marko can't be there in person for JF tomorrow
- Josef will send an email to tutor regarding room


### Decisions:
- extend sprints to 2 weeks
- use multi-stage docker files to build the backend
- Add ant design to tech stack