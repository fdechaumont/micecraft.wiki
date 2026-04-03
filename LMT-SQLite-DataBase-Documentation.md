# LMT SQLite Database Documentation

This document is focused on the SQLite database created by an LMT experiment. It includes table purposes, field descriptions, data types, and relationships.

---

## Table of Contents

- [Database tables](#database-tables)
  - [ANIMAL](#animal)
  - [DETECTION](#detection)
  - [EVENT](#event)
  - [FRAME](#frame)
  - [LOG](#log)
  - [RFIDEVENT](#rfidevent)
  - [sqlite\_sequence](#sqlite_sequence)
- [Relationships Summary](#relationships-summary)
- [Supplementary informations](#supplementary-informations)
  - [Distinct EVENT NAME of example dataset](#distinct-event-name-of-example-dataset)

---

## Database tables

The database consists of seven main tables:
- **ANIMAL**: stores information about animals
- **DETECTION**: contains frame-by-frame detection data for each animal
- **EVENT**: represents events involving one or more animals over frame ranges
- **FRAME**: stores metadata for individual frames
- **LOG**: tracks processing logs
- **RFIDEVENT**: not currently used by LMT
- **sqlite_sequence**: automatically created for any SQLite database

### ANIMAL

This table stores the global information for each animals like database identification (ID), RFID number, genotype and name. ID is used in DETECTION and EVENT tables to reference specific animals.

**Table: ANIMAL table structure**

| Column | Type | Description |
|--------|------|-------------|
| ID | INTEGER | primary key, autoincrement |
| RFID | TEXT | RFID number of the animal |
| GENOTYPE | TEXT | genotype of the animal |
| NAME | TEXT | name or label of the animal |

### DETECTION

This table stores detection data for each animal and for each frame. It includes 3D position of mass center (MASS), of the head (FRONT), and of the tail (BACK). The BACK fields do not indicate precise position of a specific tail parts, the detection is not sufficient for a specific tail part consistent detection. REARING, LOOK_UP and LOOK_DOWN indicate the behaviour of the animal but it is preferable to use information from EVENT table than this one. DATA field store those informations with additional ones that are encoded in xml format.

> **TODO** — explanation of xml format reading

**Table: DETECTION table structure**

| Column | Type | Description |
|--------|------|-------------|
| ID | INTEGER | primary key, autoincrement |
| FRAMENUMBER | INTEGER | frame ID |
| ANIMALID | INTEGER | detected animal ID |
| MASS_X / Y / Z | REAL | mass-center coordinates |
| FRONT_X / Y / Z | REAL | animal's head coordinates |
| BACK_X / Y / Z | REAL | animal's tail coordinates |
| REARING | INTEGER | boolean flag for rearing |
| LOOK_UP | INTEGER | boolean flag for looking up |
| LOOK_DOWN | INTEGER | boolean flag for looking down |
| DATA | TEXT | additional xml encoded data |

### EVENT

The main tables of the LMT system. It stores all the events involving one or multiple animals (e.g. interactions, behaviours, RFID reading). IDANIMALA is the main animal of this event. If it is a single event, only this column is filled, the other 3 (B, C and D) are set to None. If it is a 3 animals event, the column IDANIMALA, B and C will have an animal ID (all different obviously). As an example: if an animal is breaking a group of 3. The ID of the animal that breaks the group is in IDANIMALA. The other two that are still together as a group are in IDANIMALB and IDANIMALC. In addition, those ID are in the order of the event name. If you have contact oral genital it means it is the oral of IDANIMALA and the genital of IDANIMALB, same for follow and other similar events.

**Table: EVENT table structure**

| Column | Type | Description |
|--------|------|-------------|
| ID | INTEGER | primary key, autoincrement |
| NAME | TEXT | event name |
| DESCRIPTION | TEXT | detailed description |
| STARTFRAME | INTEGER | first frame ID of the event |
| ENDFRAME | INTEGER | last frame ID of the event |
| IDANIMALA | INTEGER | ID of main animal |
| IDANIMALB | INTEGER | ID of next animal involved (if any) |
| IDANIMALC | INTEGER | ID of next animal involved (if any) |
| IDANIMALD | INTEGER | ID of next animal involved (if any) |
| METADATA | TEXT | additional metadata |

### FRAME

This table stores time and the number of detected animals for each frame. There are 30 frames per second (30 fps). PAUSED indicate if the system was paused by the user at this frame.

**Table: FRAME table structure**

| Column | Type | Description |
|--------|------|-------------|
| ID | INTEGER | primary key, autoincrement |
| FRAMENUMBER | INTEGER | frame ID |
| TIMESTAMP | INTEGER | timestamp (in Epoch) associated with the frame |
| NUMPARTICLE | INTEGER | number of animals detected |
| PAUSED | INTEGER | boolean flag for paused/active state (user action on system) |

### LOG

Contains logs of system processing runs.

**Table: LOG table structure**

| Column | Type | Description |
|--------|------|-------------|
| ID | INTEGER | primary key, autoincrement |
| PROCESS | TEXT | name of the process executed |
| VERSION | TEXT | LMT version when log was recorded |
| DATE | TEXT | ISO 8601 date-time format (YYYY-MM-DD HH:MM:SS) |
| TMIN | INTEGER | Frame number if relevant |
| TMAX | INTEGER | Frame number if relevant |

### RFIDEVENT

This tables is currently not used by LMT.

**Table: RFIDEVENT table structure**

| Column | Type | Description |
|--------|------|-------------|
| ID | INTEGER | primary key, autoincrement |
| RFID | - | not used |
| TIME | - | not used |
| X | - | not used |
| Y | - | not used |

### sqlite_sequence

This table is automatically created by SQLite to keep track of the largest ROWID for tables with AUTOINCREMENT primary keys. It is not directly manipulated by LMT.

**Table: sqlite_sequence table structure**

| Column | Type | Description |
|--------|------|-------------|
| name | TEXT | name of the table |
| seq | INTEGER | largest ROWID used in that table |

---

## Relationships Summary

- `DETECTION.ANIMALID` → `ANIMAL.ID`
- `DETECTION.FRAMENUMBER` → `FRAME.FRAMENUMBER` (many detections per frame)
- `EVENT.STARTFRAME/ENDFRAME` → `FRAME.FRAMENUMBER` (events span multiple frames)
- `EVENT.IDANIMALA/B/C/D` → `ANIMAL.ID` (events can involve multiple animals)

---

## References

[^lmt-nature]: De Chaumont, F. et al. (2019). *Real-time analysis of the behaviour of groups of mice via a depth-sensing camera and machine learning*. Nature Biomedical Engineering, 3(11), 930–942.
[^lmt-website]: De Chaumont, F. LMT Website. https://micecraft.org/lmt
[^lmt-analysis-github]: De Chaumont, F. LMT Analysis GitHub Repository. https://github.com/fdechaumont/lmt-analysis
[^lmt-presentation]: De Chaumont, F. LMT Presentation. https://docs.google.com/presentation/d/1wR7JM2vq5ZjugrwDe4YuuKJm0MWIvkHAvrOH7mQNOEk/edit

---

## Supplementary informations

### Distinct EVENT NAME of example dataset

You can get the list of event names stored in the EVENT table by executing the following SQL query:

```sql
SELECT DISTINCT NAME FROM EVENT ORDER BY NAME;
```

**Table: NAME of all EVENT in example dataset**

| | | | |
|---|---|---|---|
| Approach | Approach contact | Approach rear | Behind |
| Break contact | Center Zone | Contact | Detection |
| Escape | Follow | FollowZone | Get away |
| Group 3 break | Group 3 make | Group 4 break | Group 4 make |
| Group2 | Group3 | Group4 | Head detected |
| Look down | MACHINE LEARNING ASSOCIATION | Move in contact | Move isolated |
| Nest3_ | Nest4_ | Oral-genital Contact | Oral-oral Contact |
| Periphery Zone | RFID ASSIGN ANONYMOUS TRACK | RFID MATCH | RFID MISMATCH |
| Rear at periphery | Rear in centerWindow | Rear in contact | Rear isolated |
| Rearing | SAP | Side by side Contact | Side by side Contact, opposite way |
| Social approach | Social escape | Stop | Stop in contact |
| Stop isolated | Train2 | WallJump | Water Stop |
| Water Zone | badIdentity | badOrientation | badSegmentation |
| coucou | event | manualContact | manualOralGenital |
| manualOralOralContact | manualSideSideOpposite | manualSideSideSame | seq oral geni - oral oral |
| seq oral oral - oral genital | | | |
