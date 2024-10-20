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

**Sample data returned by API**:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><tuvienna xmlns="https://tiss.tuwien.ac.at/api/schemas/course/v10"xmlns:ns2="https://tiss.tuwien.ac.at/api/schemas/i18n/v10"xmlns:ns3="https://tiss.tuwien.ac.at/api/schemas/course/v11"xmlns:ns4="https://tiss.tuwien.ac.at/api/schemas/hasCourse/v10" version="1.0"><course><courseNumber>259605</courseNumber><semesterCode>2024W</semesterCode><courseType>VU</courseType><title><ns2:de>Digitale Darstellungsmethoden 2</ns2:de><ns2:en>Digitale Darstellungsmethoden 2</ns2:en></title><objective><ns2:de></ns2:de><ns2:en></ns2:en></objective><teachingContent><ns2:de>&lt;p&gt;Aufbauend auf die vermittelten Techniken des ersten Teils des Moduls erfolgen im Bereich VUDigitale Darstellungsmethoden 2 die weiterführende Anwendung objektorientierter CAAD-Software sowie dasErlernen und Anwenden von 3DDarstellungsmethoden in Kombination mit 2D-Techniken zur bildsynthetischenVisualisierung der Modelldaten.&lt;br&gt;Die Vertiefung der konstruktiven Modellierungstechniken,Grundkenntnisse der Computergrafik, Raster- und Vektordarstellungen in 2D und 3D, Grundprinzipienverschiedener Animationstechniken sowie interaktive Darstellungsmethoden und Grundlagen der Farbenlehrewerden vermittelt.&lt;/p&gt;&#13;&lt;p&gt;&lt;strong&gt;Die Studierenden, die die Voraussetzungsketten erfüllen, werden vom SS 2024 inihre Gruppen übernommen.&lt;br&gt;Wiederholer bzw. Studierende, denen DDM2 fehlt,&amp;nbsp;&lt;strong&gt;nehmen&amp;nbsp;&lt;strong&gt;27.09.2024um 10:00 am ZOOM - MEETING mit Fr. DI Swoboda teil:&lt;br&gt;&lt;/strong&gt;&lt;/strong&gt;&lt;ahref="https://tuwien.zoom.us/j/61547186669?pwd=rqy9CaY6Ijb69jrvQ6N6jmg0729cbu.1" rel="nofollow"&gt;zoom-Meeting27.09.2024 - 10:00h&lt;/a&gt;&lt;/strong&gt;&lt;/p&gt;&#13;&lt;p&gt;&lt;strong&gt;&lt;ahref="https://www.dropbox.com/scl/fi/wsvcmjz0o04d96ebs0xmm/WS24_Stundenplan_3-Semester.pdf?rlkey=p5m31wb8jppddzmrk8us4ywnq&amp;amp;dl=0"rel="nofollow"&gt;Stundenplan für die Lehrveranstaltungen Digitale Darstellungsmethoden 2,Dreidimensionales Gestalten und Raumgestaltung&lt;/a&gt;&lt;br&gt;&lt;/strong&gt;&lt;/p&gt;</ns2:de><ns2:en>&lt;p&gt;&lt;span&gt;Aufbauend auf die vermittelten Techniken des ersten Teils des Moduls erfolgenim Bereich VU Digitale Darstellungsmethoden 2 die weiterführende Anwendung objektorientierterCAAD-Software sowie das Erlernen und Anwenden von 3DDarstellungsmethoden in Kombination mit 2D-Technikenzur bildsynthetischen Visualisierung der Modelldaten.&lt;/span&gt;&lt;/p&gt;&#13;&lt;p&gt;Die Vertiefung der konstruktiven Modellierungstechniken, Grundkenntnisse der Computergrafik,Raster- und Vektordarstellungen in 2D und 3D, Grundprinzipien verschiedener Animationstechniken sowieinteraktive Darstellungsmethoden und Grundlagen der Farbenlehre werden vermittelt.&lt;/p&gt;&#13;&lt;p&gt;&lt;strong&gt;Die Studierenden, die die Voraussetzungsketten erfüllen, werden vom SS 2024 inihre Gruppen übernommen.&lt;br&gt;Wiederholer bzw. Studierende, denen DDM2 fehlt, nehmen&amp;nbsp;&lt;strong&gt;27.09.2024um 10:00 am ZOOM - MEETING mit Fr. DI Swoboda teil:&lt;br&gt;&lt;strong&gt;&lt;ahref="https://tuwien.zoom.us/j/61547186669?pwd=rqy9CaY6Ijb69jrvQ6N6jmg0729cbu.1" rel="nofollow"&gt;zoom-Meeting27.09.2024 - 10:00h&lt;/a&gt;&lt;/strong&gt;&lt;br&gt;&lt;/strong&gt;&lt;/strong&gt;&lt;/p&gt;&#13;&lt;p&gt;&lt;ahref="https://www.dropbox.com/scl/fi/wsvcmjz0o04d96ebs0xmm/SS24_Stundenplan_3-Semester.pdf?rlkey=p5m31wb8jppddzmrk8us4ywnq&amp;amp;dl=0"rel="nofollow"&gt;&lt;strong&gt;Stundenplan für die Lehrveranstaltungen Digitale Darstellungsmethoden 2,Dreidimensionales Gestalten und Raumgestaltung&lt;/strong&gt;&lt;/a&gt;&lt;/p&gt;</ns2:en></teachingContent><additionalInformation><ns2:de>&lt;p&gt;Studierende (Gruppen A01-E20, SS2023), die die Lehrveranstaltungen &lt;br&gt;&lt;br&gt;&lt;strong&gt;259.604VU Digitale Darstellungsmethoden 1 (verpflichtend)&lt;/strong&gt;&lt;/p&gt;&#13;&lt;p&gt;&lt;strong&gt;253.G63 VO Hochbau 1&lt;/strong&gt;&amp;nbsp;&lt;br&gt;&lt;br&gt;der imStudienplan vorgeschriebenen Voraussetzungskette im Sommersemester 2023 &lt;strong&gt;positiv&lt;/strong&gt;absolviert haben, werden ab August.2023 direkt in die Gruppen (Gruppen A01-E20) übernommen, die sie imSS23 besucht haben.&lt;br&gt;Studierende, die die Voraussetzung 259.604 DDM1 nicht positiv absolvierthaben, werden nicht übernommen und können Digitale Darstellungsmethoden 2 erst&amp;nbsp; nach positiverAbsolviertúng von Digitale Darstellungsmethoden 1&amp;nbsp; besuchen.&lt;/p&gt;&#13;&lt;p&gt;Des Weiteren werden alle, die die Voraussetzung STEOP im WS22/23 absolviert haben und somitauch am an den VU´s im SS23 teilnehmen konnten, in die LVA 253.G65 Raumgestaltung VU sowie 264.218Dreidimensionales Gestalten VU&amp;nbsp;übernommen um Terminüberschneidungen in Ihrem Stundenplan zuvermeiden.&lt;br&gt;&lt;br&gt;&lt;br&gt;Wiederholer bzw. Studierende, die in den letzten SommersemesternTeile der oben angeführten VU´s besucht haben und erst jetzt alle vorausgesetzten Lehrveranstaltungenpositiv absolviert haben, wenden sich an die einzelnen Abteilungen (Infos dazu finden Sie auf denTISS-Seiten der einzelnen Lehrveranstaltungen - Fragen zu Raumgestaltungf bitte an den FOBRaumgestaltung, Fragen zu 3DG an den FOB Dreidimensionales Gestalten) - für DDM 2 nehmen am&lt;strong&gt;&lt;br&gt;&lt;br&gt;27.09.2024 um 10:00 am ZOOM - MEETING mit Fr. DI Swoboda teil:&lt;br&gt;&lt;strong&gt;&lt;ahref="https://tuwien.zoom.us/j/61547186669?pwd=rqy9CaY6Ijb69jrvQ6N6jmg0729cbu.1" rel="nofollow"&gt;zoom-Meeting27.09.2024 - 10:00h&lt;/a&gt;&lt;/strong&gt;&lt;br&gt;&lt;/strong&gt;&lt;strong&gt;&lt;br&gt;&lt;/strong&gt;&lt;ahref="https://www.dropbox.com/scl/fi/wsvcmjz0o04d96ebs0xmm/WS24_Stundenplan_3-Semester.pdf?rlkey=p5m31wb8jppddzmrk8us4ywnq&amp;amp;dl=0"rel="nofollow"&gt;Stundenplan für die Lehrveranstaltungen Digitale Darstellungsmethoden 2,Dreidimensionales Gestalten und Raumgestaltung&lt;/a&gt;&lt;/p&gt;</ns2:de><ns2:en>&lt;p&gt;Studierende (Gruppen A01-E20, SS2023), die die Lehrveranstaltungen&lt;br&gt;&lt;br&gt;&lt;strong&gt;259.604VU Digitale Darstellungsmethoden 1 (verpflichtend)&lt;/strong&gt;&lt;/p&gt;&#13;&lt;p&gt;&lt;strong&gt;253.G63 VO Hochbau 1&lt;/strong&gt;&amp;nbsp;&lt;br&gt;&lt;br&gt;der imStudienplan vorgeschriebenen Voraussetzungskette im Sommersemester 2023&amp;nbsp;&lt;strong&gt;positiv&lt;/strong&gt;&amp;nbsp;absolvierthaben, werden ab August.2023 direkt in die Gruppen (Gruppen A01-E20) übernommen, die sie im SS23 besuchthaben.&lt;br&gt;Studierende, die die Voraussetzung 259.604 DDM1 nicht positiv absolviert haben, werdennicht übernommen und können Digitale Darstellungsmethoden 2 erst&amp;nbsp; nach positiver Absolviertúngvon Digitale Darstellungsmethoden 1&amp;nbsp; besuchen.&lt;/p&gt;&#13;&lt;p&gt;Des Weiteren werden alle, die die Voraussetzung STEOP im WS22/23 absolviert haben und somitauch am an den VU´s im SS23 teilnehmen konnten, in die LVA 253.G65 Raumgestaltung VU sowie 264.218Dreidimensionales Gestalten VU&amp;nbsp;übernommen um Terminüberschneidungen in Ihrem Stundenplan zuvermeiden.&lt;/p&gt;&#13;&lt;p&gt;Wiederholer bzw. Studierende, die in den letzten Sommersemestern Teile der oben angeführtenVU´s besucht haben und erst jetzt alle vorausgesetzten Lehrveranstaltungen positiv absolviert haben,wenden sich an die einzelnen Abteilungen (Infos dazu finden Sie auf den TISS-Seiten der einzelnenLehrveranstaltungen - Fragen zu Raumgestaltungf bitte an den FOB Raumgestaltung, Fragen zu 3DG an denFOB Dreidimensionales Gestalten) - für DDM 2 nehmen am&lt;strong&gt;&lt;br&gt;&lt;br&gt;27.09.2024 um10:00 am ZOOM - MEETING mit Fr. DI Swoboda teil:&lt;br&gt;&lt;strong&gt;&lt;ahref="https://tuwien.zoom.us/j/61547186669?pwd=rqy9CaY6Ijb69jrvQ6N6jmg0729cbu.1" rel="nofollow"&gt;zoom-Meeting27.09.2024 - 10:00h&lt;/a&gt;&lt;/strong&gt;&lt;br&gt;&lt;/strong&gt;&lt;strong&gt;&lt;br&gt;&lt;/strong&gt;&lt;ahref="https://www.dropbox.com/scl/fi/wsvcmjz0o04d96ebs0xmm/WS24_Stundenplan_3-Semester.pdf?rlkey=p5m31wb8jppddzmrk8us4ywnq&amp;amp;dl=0"rel="nofollow"&gt;Stundenplan für die Lehrveranstaltungen Digitale Darstellungsmethoden 2,Dreidimensionales Gestalten und Raumgestaltung&lt;/a&gt;&lt;/p&gt;</ns2:en></additionalInformation><lectureNotes><ns2:de></ns2:de><ns2:en></ns2:en></lectureNotes><examinationModalities><ns2:de>&lt;p&gt;Prüfung schriftlich voraussichtlich 24. Januar 2025&lt;br&gt;Prüfungsstoff: Theorieteil ausder Vorlesung, praktischer Teil am PC&lt;br&gt;Prüfungszulassung erfolgt wie im SS über Ergebnisse derZwischentests und verpflichtenden Hausübungen.&lt;/p&gt;&#13;&lt;p&gt;Wir möchten Sie hiermit auf eine sehr wichtige Änderung in den Studienrechtlichen Bestimmungder TU aufmerksam machen die seit dem 05.02.2014 gelten:&lt;/p&gt;&#13;&lt;h2&gt;&lt;strong&gt;Abmeldung von Prüfungen&lt;/strong&gt;&lt;/h2&gt;&#13;&lt;p&gt;§ 18a. (1) Die Studierenden sind berechtigt, sich bis spätestens zwei Arbeitstage vor demPrüfungstag mündlich, schriftlich oder elektronisch bei der Prüferin/beim Prüfer oder bei derStudiendekanin/beim Studiendekan von der Prüfung abzumelden.&lt;/p&gt;&#13;&lt;p&gt;(2)&amp;nbsp;&lt;strong&gt;Erscheinen Studierende nicht zu einer Prüfung, ohne sich gemäß Abs.1 abgemeldet zu haben, so ist die Studiendekanin/der Studiendekan auf Vorschlag der Prüferin/des Prüfersberechtigt, diese Studierenden für einen Zeitraum von acht Wochen von der Anmeldung zu dieser Prüfungauszuschließen.&lt;/strong&gt;&amp;nbsp;Diese ordnungsrechtliche Frist beginnt mit dem Prüfungstag, andem die/der Studierende trotz aufrechter Anmeldung ohne vorherige Abmeldung nicht erschienen ist. Diebetroffenen Studierenden sind von der Sperre auf geeignete Weise zu informieren.&lt;/p&gt;&#13;&lt;p&gt;(3) Kann die/der Studierende nachweisen, dass sie/er durch einen triftigen Grund (zB. Unfall)oder einen anderen besonders berücksichtigungswürdigen Grund an einer rechtzeitigen Abmeldung gemäß Abs.1 gehindert gewesen ist, ist die Sperre aufzuheben.&lt;/p&gt;</ns2:de><ns2:en>&lt;p&gt;Prüfung schriftlich voraussichtlich 24. Januar 2025&lt;br&gt;Prüfungsstoff: Theorieteil ausder Vorlesung, praktischer Teil am PC&lt;br&gt;Prüfungszulassung erfolgt wie im SS über Ergebnisse derZwischentests und verpflichtenden Hausübungen.&lt;/p&gt;&#13;&lt;p&gt;Wir möchten Sie hiermit auf eine sehr wichtige Änderung in den Studienrechtlichen Bestimmungder TU aufmerksam machen die seit dem 05.02.2014 gelten:&lt;/p&gt;&#13;&lt;h2&gt;&lt;strong&gt;Abmeldung von Prüfungen&lt;/strong&gt;&lt;/h2&gt;&#13;&lt;p&gt;§ 18a. (1) Die Studierenden sind berechtigt, sich bis spätestens zwei Arbeitstage vor demPrüfungstag mündlich, schriftlich oder elektronisch bei der Prüferin/beim Prüfer oder bei derStudiendekanin/beim Studiendekan von der Prüfung abzumelden.&lt;/p&gt;&#13;&lt;p&gt;(2)&amp;nbsp;&lt;strong&gt;Erscheinen Studierende nicht zu einer Prüfung, ohne sich gemäß Abs.1 abgemeldet zu haben, so ist die Studiendekanin/der Studiendekan auf Vorschlag der Prüferin/des Prüfersberechtigt, diese Studierenden für einen Zeitraum von acht Wochen von der Anmeldung zu dieser Prüfungauszuschließen.&lt;/strong&gt;&amp;nbsp;Diese ordnungsrechtliche Frist beginnt mit dem Prüfungstag, andem die/der Studierende trotz aufrechter Anmeldung ohne vorherige Abmeldung nicht erschienen ist. Diebetroffenen Studierenden sind von der Sperre auf geeignete Weise zu informieren.&lt;/p&gt;&#13;&lt;p&gt;(3) Kann die/der Studierende nachweisen, dass sie/er durch einen triftigen Grund (zB. Unfall)oder einen anderen besonders berücksichtigungswürdigen Grund an einer rechtzeitigen Abmeldung gemäß Abs.1 gehindert gewesen ist, ist die Sperre aufzuheben.&lt;/p&gt;</ns2:en></examinationModalities><related><recommendation><ns2:de>&lt;p&gt;VU Darstellende Geometrie&lt;br&gt;&lt;strong&gt;Verpflichtende Voraussetzungen:&lt;/strong&gt;&lt;br&gt;STEOP,&amp;nbsp; VU Digitale Darstellungsmethoden 1,&amp;nbsp;VO Hochbau&amp;nbsp;&lt;/p&gt;</ns2:de><ns2:en>&lt;p&gt;VU Darstellende Geometrie&lt;br&gt;&lt;strong&gt;Verpflichtende Voraussetzungen:&lt;/strong&gt;&lt;br&gt;STEOP,&amp;nbsp; VU Digitale Darstellungsmethoden 1,&amp;nbsp;VO Hochbau&amp;nbsp;&lt;/p&gt;</ns2:en></recommendation><precedingCourses><course>259604</course></precedingCourses></related><weeklyHours>2.5</weeklyHours><lecturers><oid>2676393</oid><oid>2706365</oid><oid>2594285</oid><oid>3140949</oid><oid>10710729</oid><oid>11864573</oid><oid>5655685</oid><oid>21186837</oid></lecturers><tutors><oid>15686705</oid><oid>20192685</oid><oid>19829617</oid><oid>12032069</oid></tutors><instituteCode>E259</instituteCode><instituteName><ns2:de>Institut für Architekturwissenschaften</ns2:de><ns2:en>Institute of Architectural Sciences</ns2:en></instituteName><url>https://tiss.tuwien.ac.at/course/courseDetails.xhtml?courseNr=259605&amp;semester=2024W</url><uses54EctsRule>false</uses54EctsRule><registration>TISS</registration><eLearning>https://tuwel.tuwien.ac.at/course/view.php?id=66011</eLearning><language><ns2:de>Deutsch</ns2:de><ns2:en>German</ns2:en></language></course></tuvienna>
```

### 4. Room information

**No API**: needs to be scraped

**Page URL**: `https://tiss.tuwien.ac.at/events/selectRoom.xhtml`

## Geo Server

**API**: `https://maps.tuwien.ac.at/geoserver/wms`

**Documentation**: `https://maps.tuwien.ac.at/geoserver/web/`

### 1. Get information about clicked point on map

**Sample request**: `https://maps.tuwien.ac.at/geoserver/wms?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetFeatureInfo&FORMAT=image%2Fpng&TRANSPARENT=true&QUERY_LAYERS=indrz%3Afloor_0_0&LAYERS=indrz%3Afloor_0_0&TILED=true&INFO_FORMAT=application%2Fjson&FEATURE_COUNT=50&I=50&J=50&CRS=EPSG%3A3857&STYLES=&WIDTH=101&HEIGHT=101&BBOX=1822259.5138954353%2C6139531.979749329%2C1822262.895585875%2C6139535.361439768`

**Sample response**
```json
{"type":"FeatureCollection","features":[{"type":"Feature","id":"spaces_0_0.fid-16dac256_192a8f278e0_8d4","geometry":{"type":"MultiPolygon","coordinates":[[[[1822274.15,6139526.67],[1822262.07,6139520.29],[1822259.15,6139524.62],[1822253.44,6139535.48],[1822251.61,6139540.21],[1822263.69,6139546.59],[1822264.14,6139545.73],[1822264.98,6139546.17],[1822265.81,6139544.57],[1822264.98,6139544.13],[1822265.15,6139543.8],[1822266.16,6139544.33],[1822266.24,6139544.17],[1822266.31,6139544.21],[1822267.47,6139541.99],[1822267.41,6139541.95],[1822267.49,6139541.81],[1822266.48,6139541.28],[1822272.63,6139529.56],[1822272.83,6139529.67],[1822273.46,6139528.47],[1822273.26,6139528.37],[1822274.15,6139526.67],[1822274.15,6139526.67]]]]},"geometry_name":"geom","properties":{"id":1083482,"short_name":"EI 8 Pötzl HS","long_name":"allgemeine Funktionen und Räume","room_code":"CDEG08","wing":"CD","room_description":"EI 8 Pötzl HS","space_type_id":6,"capacity":137,"category_de":"allgemeine Funktionen und Räume","category_en":"allgemeine Funktionen und Räume","floor_num":0,"floor_name":"EG"},"bbox":[1822251.61,6139520.29,1822274.15,6139546.59]},{"type":"Feature","id":"cartolines_0_0.fid-16dac256_192a8f278e0_8d6","geometry":{"type":"MultiLineString","coordinates":[[[1822266.31,6139537.05],[1822257.46,6139532.37],[1822257.72,6139531.87],[1822266.57,6139536.55],[1822266.31,6139537.05]]]},"geometry_name":"geom","properties":{"id":66723494,"short_name":null},"bbox":[1822257.46,6139531.87,1822266.57,6139537.05]},{"type":"Feature","id":"cartolines_0_0.fid-16dac256_192a8f278e0_8e1","geometry":{"type":"MultiLineString","coordinates":[[[1822261.44,6139533.69],[1822260.79,6139533.35],[1822261.13,6139532.7],[1822261.78,6139533.04],[1822261.44,6139533.69]]]},"geometry_name":"geom","properties":{"id":66723470,"short_name":null},"bbox":[1822260.79,6139532.7,1822261.78,6139533.69]}],"totalFeatures":"unknown","numberReturned":3,"timeStamp":"2024-10-20T08:02:16.521Z","crs":{"type":"name","properties":{"name":"urn:ogc:def:crs:EPSG::3857"}},"bbox":[1822251.61,6139520.29,1822274.15,6139546.59]}
```
The response contains:
* coordinates of MultiPolygon (the shape of the room)
* properties about the room
    * name of room
    * room code
    * capacity
    * floor_num
    * floor_name
* bbox




