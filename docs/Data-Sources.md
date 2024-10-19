We need to clearly define what data we are gonna use and how we are gonna get it. What data exactly are we getting from the Geo server ? Just map data or does it also have room data (what can be seen when clicking on it) What additional data are we gonna use ? Things like Personal Information of professors from tiss, maybe events and locations of HTU events

# Data Sources
## HTU Events
**API**: `https://events.htu.at/api`

**Returns**: JSON objects

Sample request body in order to get array of events:
```json
{"operationName":"SearchEventsAndGroups","variables":{"radius":null,"eventPage":1,"groupPage":1,"limit":12,"category":null},"query":"query SearchEventsAndGroups($location: String, $radius: Float, $tags: String, $term: String, $type: EventType, $category: String, $beginsOn: DateTime, $endsOn: DateTime, $eventPage: Int, $groupPage: Int, $limit: Int) {\n  searchEvents(\n    location: $location\n    radius: $radius\n    tags: $tags\n    term: $term\n    type: $type\n    category: $category\n    beginsOn: $beginsOn\n    endsOn: $endsOn\n    page: $eventPage\n    limit: $limit\n  ) {\n    total\n    elements {\n      id\n      title\n      uuid\n      beginsOn\n      picture {\n        id\n        url\n        __typename\n      }\n      status\n      tags {\n        ...TagFragment\n        __typename\n      }\n      physicalAddress {\n        ...AdressFragment\n        __typename\n      }\n      organizerActor {\n        ...ActorFragment\n        __typename\n      }\n      attributedTo {\n        ...ActorFragment\n        __typename\n      }\n      category\n      options {\n        ...EventOptions\n        __typename\n      }\n      __typename\n    }\n    __typename\n  }\n  searchGroups(\n    term: $term\n    location: $location\n    radius: $radius\n    page: $groupPage\n    limit: $limit\n  ) {\n    total\n    elements {\n      ...ActorFragment\n      banner {\n        id\n        url\n        __typename\n      }\n      members(roles: \"member,moderator,administrator,creator\") {\n        total\n        __typename\n      }\n      followers(approved: true) {\n        total\n        __typename\n      }\n      physicalAddress {\n        ...AdressFragment\n        __typename\n      }\n      __typename\n    }\n    __typename\n  }\n}\n\nfragment EventOptions on EventOptions {\n  maximumAttendeeCapacity\n  remainingAttendeeCapacity\n  showRemainingAttendeeCapacity\n  anonymousParticipation\n  showStartTime\n  showEndTime\n  timezone\n  offers {\n    price\n    priceCurrency\n    url\n    __typename\n  }\n  participationConditions {\n    title\n    content\n    url\n    __typename\n  }\n  attendees\n  program\n  commentModeration\n  showParticipationPrice\n  hideOrganizerWhenGroupEvent\n  isOnline\n  __typename\n}\n\nfragment TagFragment on Tag {\n  id\n  slug\n  title\n  __typename\n}\n\nfragment AdressFragment on Address {\n  id\n  description\n  geom\n  street\n  locality\n  postalCode\n  region\n  country\n  type\n  url\n  originId\n  timezone\n  __typename\n}\n\nfragment ActorFragment on Actor {\n  id\n  avatar {\n    id\n    url\n    __typename\n  }\n  type\n  preferredUsername\n  name\n  domain\n  summary\n  url\n  __typename\n}"}
```
Sample request body to get detailed info about a particular event:
```json
{"operationName":"FetchEvent","variables":{"uuid":"5c5601be-47c3-47f3-ab57-92072b6a53aa"},"query":"query FetchEvent($uuid: UUID!) {\n  event(uuid: $uuid) {\n    ...FullEvent\n    __typename\n  }\n}\n\nfragment FullEvent on Event {\n  id\n  uuid\n  url\n  local\n  title\n  description\n  beginsOn\n  endsOn\n  status\n  visibility\n  joinOptions\n  externalParticipationUrl\n  draft\n  language\n  category\n  picture {\n    id\n    url\n    name\n    metadata {\n      width\n      height\n      blurhash\n      __typename\n    }\n    __typename\n  }\n  publishAt\n  onlineAddress\n  phoneAddress\n  physicalAddress {\n    ...AdressFragment\n    __typename\n  }\n  organizerActor {\n    ...ActorFragment\n    __typename\n  }\n  contacts {\n    ...ActorFragment\n    __typename\n  }\n  attributedTo {\n    ...ActorFragment\n    __typename\n  }\n  participantStats {\n    going\n    notApproved\n    participant\n    __typename\n  }\n  tags {\n    ...TagFragment\n    __typename\n  }\n  relatedEvents {\n    id\n    uuid\n    title\n    beginsOn\n    status\n    language\n    picture {\n      id\n      url\n      name\n      metadata {\n        width\n        height\n        blurhash\n        __typename\n      }\n      __typename\n    }\n    physicalAddress {\n      ...AdressFragment\n      __typename\n    }\n    organizerActor {\n      ...ActorFragment\n      __typename\n    }\n    attributedTo {\n      ...ActorFragment\n      __typename\n    }\n    options {\n      ...EventOptions\n      __typename\n    }\n    tags {\n      ...TagFragment\n      __typename\n    }\n    __typename\n  }\n  options {\n    ...EventOptions\n    __typename\n  }\n  metadata {\n    key\n    title\n    value\n    type\n    __typename\n  }\n  __typename\n}\n\nfragment AdressFragment on Address {\n  id\n  description\n  geom\n  street\n  locality\n  postalCode\n  region\n  country\n  type\n  url\n  originId\n  timezone\n  __typename\n}\n\nfragment TagFragment on Tag {\n  id\n  slug\n  title\n  __typename\n}\n\nfragment EventOptions on EventOptions {\n  maximumAttendeeCapacity\n  remainingAttendeeCapacity\n  showRemainingAttendeeCapacity\n  anonymousParticipation\n  showStartTime\n  showEndTime\n  timezone\n  offers {\n    price\n    priceCurrency\n    url\n    __typename\n  }\n  participationConditions {\n    title\n    content\n    url\n    __typename\n  }\n  attendees\n  program\n  commentModeration\n  showParticipationPrice\n  hideOrganizerWhenGroupEvent\n  isOnline\n  __typename\n}\n\nfragment ActorFragment on Actor {\n  id\n  avatar {\n    id\n    url\n    __typename\n  }\n  type\n  preferredUsername\n  name\n  domain\n  summary\n  url\n  __typename\n}"}
```

**Useful information we can get**:
* name of event
* description of event (only in german afaik)
* URL to HTU page of event
* URL to avatar picture of event
* Begin date and time of event
* address and geo coordinates of events

Basically all information we need for our page we can get from their api.

**Other:** Also possible to get `.ics` file of events.


## Mensa Menu
**No API**: needs to be scraped

**Page URL**: `https://www.mensen.at/`

How to scrape:
* set cookie as follows: `mensenExtLocation=52; Path=/; Domain=www.mensen.at; Expires=Wed, 16 Apr 2025 19:32:06 GMT;`
    * where `mensenExtLocation` is the mensa.
* Then make request to `https://www.mensen.at/`
* Get fields of interest using css-path or xpath.

**Other**: Information only in german.

## TISS
### 1. Information of staff members

**API**: `https://tiss.tuwien.ac.at/api/`

**API documentation**: `https://tiss.tuwien.ac.at/api/dokumentation`

#### Search by TISS id
**Get user information by tiss id**: `https://tiss.tuwien.ac.at/api/person/v22/id/{:tiss_id}`

Returns all information that can be found in the Business Card section of a specific person on TISS.

Example for tiss id: `215561`

#### Search by Name
**Search by name**: `https://tiss.tuwien.ac.at/api/person/v22/psuche?q=weinhofer%20gerhard&max_treffer=50`

Gets all information about the persons found.

Returns the same information for the single persons as if they where searched by tiss id.


### 2. Personal Calendar
* Using iCal token
* Must be manually added by user

Sample of information contained for an entry:
```yaml
END:VEVENT
BEGIN:VEVENT
DTSTAMP:20241018T202446Z
DTSTART;TZID=Europe/Vienna:20241002T130000
DTEND;TZID=Europe/Vienna:20241002T150000
SUMMARY:185.291 VU Formal Methods in Computer Science
LOCATION:EI 5 Hochenegg HS
CATEGORIES:COURSE
DESCRIPTION:Lecture
UID:20241106T210414Z-5042628@tiss.tuwien.ac.at
END:VEVENT
BEGIN:VEVENT
```
### 3. Lecture information (if needed)
**API**: https://tiss.tuwien.ac.at/api/course/{:courseNumber-Semester}

**example**: https://tiss.tuwien.ac.at/api/course/259605-2024W

**returns**: XML containing all information about lecture (in german and english).

**Not contained**: Lecture dates and time


### 3. Room information

**No API**: needst to be scraped

**Page URL**: `https://tiss.tuwien.ac.at/events/selectRoom.xhtml`

## Geo Server

TODO:

`https://maps.tuwien.ac.at/geoserver/web/?9`

