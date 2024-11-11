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


### Discussion of Last Sprint:
- Backend setup (#14): merged
- API spec (#15): is undergoing very minor changes, will be merged later today
- Docker compose (#18): done, will be merged today
  - new issue (#25) for creating (multi-stage) docker files
- frontend setup (#13): merge request filed today, will be reviewed by tomorrow
- importer setup (#16): merged 
- testing strategy wiki page (#7): done
- SCRUM guidelines (#9) and Veranstaltungskalender Analysis (#12) remain in backlog
- CI/CD pipeline (#20) will be done in next sprint


### Planning for Next Sprint:
- three issues for frontend: search (#23), info window (#24), and map rework (#26)
- one issue for setting up elasticsearch (#22)
- one issue for gathering room data from tiss and the geoserver to facilitate search (#27)
- one issue for implementing api spec in backend (#21)


### General Discussion:
- should we work contract-first on the backend?
  - implement api as good as we can OR generate resources from spec
  - will be decided by Josef and AlexS next week
- what happens if the importer tries to add the same event twice?
  - importer has to guarantee that no event is added twice with different ids (i.e. the ids have to be built deterministically) 


### Decisions:
- extend sprints to 2 weeks
- use multi-stage docker files to build the backend
- Add ant design to tech stack

### Organisational
- Marko can't be there in person for JF tomorrow 
  - Tutor has been contacted, but no reply yet
  - Marko will join remotely from the bus if possible
- Josef will send an email to tutor regarding room, since it's unclear if the room used for the last JF is permanent