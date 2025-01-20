---
title: 01/20 Sprint Planning CW4
---

# Sprint Planning, Week 4

January 20th, 2025, 18:30 - 20:00

Attendance: 
| Matrikelnummer | Last Name        | First Name | Email                               | 
| -------------- | ---------------- | ---------- | ----------------------------------- |
| 12402384 	 | Vranjes 	    | Marko 	 | e12402384@student.tuwien.ac.at      |
| 12027408 	 | Ender 	    | Leonhard 	 | leonhard.ender@tuwien.ac.at         |
| 11915290 	 | Stromberger 	    | Alexander  | alexander.stromberger@tuwien.ac.at  |
| 12024704 	 | Ploner 	    | Alex 	 | e12024704@student.tuwien.ac.at      |
| 12433704 	 | Kulic 	    | Ilija 	 | e12433704@student.tuwien.ac.at      |
| 11911128 	 | Rabmer 	    | Josef 	 | josef.rabmer@tuwien.ac.at           |


### Discussion of Last Sprint:
- Explore page: Essentially done, one last button change before merge
- Fetch Wing and Building Info: In Review
- Rooms with missing boundaries: All rooms but two work now
- Routing UI: Is implemented, but getting a UI rework this week
- Routing Backend: Atominstitut + Arsenal added, everything should work now
- TUW Veranstaltungskalender Import: Done, in review now
- Room sharing is done & merged

### Planning for Next Sprint:
- search by lecture & room schedule get implemented by importing events
- finish routing service
- k8s config
- finish open merge requests
- add more test cases, including manual integration testing
- Room Info Window UI Rework

### General Discussion:
- How do we implement the "search by lecture" feature?

  Once per week, scrape the events from the room schedules on TISS and import them into the backend. These events will be searchable through a separate ES index.