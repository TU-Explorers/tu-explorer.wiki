# Features
This page documents the planned features as well as any adjustments to the original [[Contract|docs/Project-Contract]] made during the project.

## Iceberg List 

Taken directly from from the [[Project Contract|docs/Project-Contract]].

| #     | Feature | Notes | Priority | Effort |
| ----- | ------- | ----- | -------- | ------ |
| 1.1 | Basic Map | Geoserver + Mapbox | H | 3 |
| 1.2 | Change Floors |  | H | 5 |
| 2.1 | Room Info Window | Frontend | H | 2 |
| 2.2 | Room Data Fetching | Name, Building, Accessibility | H | 3 |
| 2.3 | Room Schedule |  | M | 3 |
| 2.4 | Share | Button for sharing unique link to room  | L | 1 |
| 2.5 | Links | GUT, TISS | L | 1 |
| 3.1 | Search for Rooms |  | H | 8 |
| 3.2 | Search for Offices by Occupants |  | M | 3 |
| 3.3 | Search History | Frontend only | M | 1 |
| 4.1 | Personal Events Today | Based on TISS calendar integration | H | 3 |
| 4.2.1 | HTU Events |  | M | 3 |
| 4.2.2 | TUW "Veranstaltungskalender" |  | L | 3 |
| 4.3 | Mensa |  | M | 2 |
| 4.4 | Link Event to Location |  | H | 3 |
| 5.1 | Indoor Routing | Room to room | M | 8 |

### Additional Features

| #     | Feature | Notes | Priority |
| ----- | ------- | ----- | -------- |
| 3.4 | Search for Room by Lecture |  | H |
| 3.5 | Display Search Results like Google Maps |  | L | 


### Anti-Features

- Login/Accounts
- Social media functionality (comments etc.) - the only exception is sharing a room
- User generated content (room tags, map data)
- Searching for anything that is not a location or not associated with one

### Non-Functional Requirements
- The website should load map data and respond to user interactions (e.g., panning, zooming, or searching) within 2 seconds.
- The website should be easy to use, with an intuitive interface that allows users to search, navigate maps, and find information with minimal learning required.
- The user should be able to perform key tasks (e.g., search for a location, view directions, and view events) within 3-4 clicks.
- The system should handle failures gracefully. If a third-party map API becomes unavailable, the website should show an appropriate error message and continue functioning in a reduced capacity. 
- All communication between the frontend and the backend must be encrypted by HTTPS.
- The system should be developed in a modular way, allowing individual components (e.g., the map interface, search function, data sources) to be updated or replaced independently of the rest of the system.
- The system should be designed to allow future extensions, such as adding new features, without requiring a complete system overhaul.
- The website should be compatible with the common browsers Google Chrome v129 and Mozilla Firefox v129.
- The site should be responsive, ensuring it works on standard laptops (13’’) and standard mobile devices such as iPhone 15 and Samsung Galaxy S24.
- The codebase should be sufficiently documented, following clear and consistent coding standards to facilitate understanding by all team members or future developers.


## Changelog