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
- Frontend setup (#13): merge request filed today, will be reviewed by tomorrow
- Importer setup (#16): merged 
- Testing strategy wiki page (#7): done
- SCRUM guidelines (#9) and Veranstaltungskalender Analysis (#12) remain in backlog
- CI/CD pipeline (#20) will be done in next sprint


### Planning for Next Sprint:
- Three issues for frontend: search (#23), info window (#24), and map rework (#26)
- One issue for setting up elasticsearch (#22)
- One issue for gathering room data from tiss and the geoserver to facilitate search (#27)
- One issue for implementing api spec in backend (#21)


### General Discussion:
- Should we work contract-first on the backend?
  - Implement api as good as we can OR generate resources from spec
  - Will be decided by Josef and AlexS next week
- What happens if the importer tries to add the same event twice?
  - Importer has to guarantee that no event is added twice with different ids (i.e. the ids have to be built deterministically) 


### Misc. Decisions:
- Extend sprints to 2 weeks
- Use multi-stage docker files to build the backend
- Add ant design to tech stack

### Organisational
- Marko can't be there in person for JF tomorrow 
  - Tutor has been contacted, but no reply yet
  - Marko will join remotely from the bus if possible
- Josef will send an email to tutor regarding room, since it's unclear if the room used for the last JF is permanent