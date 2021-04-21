# Task Team on Table Driven Code Forms (TT-TDCF)

## Teleconference 16.3.2021
# Agenda
1. Opening and approval of agenda
1. Schedule for FT2021-2
1. Status report on the development of updated DAYCLI sequence 
1. Discuss options for removing the 'status' column in the tables
1. Validation of machine-readable codes release candidates
1. Review of Github issues
1. Community website updates
1. AOB

# Minutes (DRAFT)
## Schedule for FT2021-2
* One 1.5 hour meeting to confirm schedule: March 16
* Deadline for submission of proposals: April 2 (this will give Jitsuko time to review proposals before next meeting)
* Two 2-hour meetings to review new proposals: April 20-21
* Two 2-hour meetings to conclude the proposals: May 18-19
* Deadline for validation (if not completed by the meeting above): June 18
* One additional meeting to finalize remaining issues if necessary: June 22

## Status report on the development of updated DAYCLI sequence ([Issue 51](https://github.com/wmo-im/BUFR4/issues/51))
* A small group meeting is scheduled on March 23 at 12 UTC.
* Denis Stauber presented on the development of DAYCLI so far and the feedback received from the broader community. Marijana Crepulja presented a BUFR template structure. Remaining issues to address: time period and quality. 

## Discuss options for removing the 'status' column in the tables
   * https://github.com/wmo-im/CCT/issues/49
   * https://github.com/wmo-im/GRIB2/issues/80
   * https://github.com/wmo-im/BUFR4/issues/62
- for GRIB, everything that is marked deprecated were operational at one point and we need to keep track of them. the terms with experimental were probably just legacy. 
- historically, deprecated terms are still valid for older data, but will not be carried over to a new major version. the experimental terms, (at least for Hov..) were never validated in GRIB2, but they were operational in GRIB1. They were carried over to enable backwards compatibility. The intent was to have users inform the group if used in GRIB2. 
- Regarding carry over to GRIB3, we should only migrate a minimum set and then add as needed. regarding the notes, they should also be machine-readable, but it's a big job. Maybe we only need a column to indicate deprecation (y/n) and operational is redundant. (EF)
- **ACTION**: let us know if your centres are using 'experimental' or if you have ideas about status management. 

## Validation of machine-readable codes release candidates
- the goal is to make these available as soon as the President of WMO endorses the FT2021-1 amendments (before June)
   * https://github.com/wmo-im/BUFR4/issues/61 - Sybille will also test
   * https://github.com/wmo-im/GRIB2/issues/75 - Sebastien tested the txt files, Daniel tested the XML files
   * https://github.com/wmo-im/CCT/issues/48 - Marijana C. and ask Eumetsat
     - decoders are not using C06 for units. Only some of the CCT tables are used, but there are not templates for these files and you have to handle each CCT in a different way. Marijana is only using the CSV files, not the XML files. 

## Review of Github issues
The team will review following issues.

**ACTION**: all confirm the status of these issues and be ready to discuss at the next meeting as needed.
 
### GRIB issues
|     Issue No.    |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     Issue 79    |  Discipline 4, category 2 table: code entry 8     |     https://github.com/wmo-im/GRIB2/issues/79    |  Abde                   |  Include correction in FT2021-2   |
|     Issue 77    |  Add discipline information to CodeFlag.xml     |     https://github.com/wmo-im/GRIB2/issues/77    |                     |  ?   |
|     Issue 63    |  Question: use of Product Definition Templates and Code Table 4.2 for Aerosols vs chemical constituents.    |     https://github.com/wmo-im/GRIB2/issues/63    |   Sebastien                   |  ?   |
|     Issue 62    |  Question: GRIB2 Lightning parameters should they mapped in a similar way to precip accumulation?    |     https://github.com/wmo-im/GRIB2/issues/62    |   Richard                   |  Solved?   ​|
|     Issue 55    |  Question: re latitudes and scanning mode in Lambert grids   |     https://github.com/wmo-im/GRIB2/issues/55    |   Abde                   |  ?   ​|
|     Issue 33    |  GRIB Mercator grid types   |     https://github.com/wmo-im/GRIB2/issues/33    |   Abde                   |  Include correction in FT2021-2   ​|
|     Issue 31    |  add description column in the tables   |     https://github.com/wmo-im/GRIB2/issues/31    |   Enrico and Anna      |  Solved? c.f. status column   ​|

### BUFR issues
|     Issue No.    |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     Issue 56    |  apparent paradox in BNF attachment for FM-94 BUFR in WMO 306 manual     |     https://github.com/wmo-im/BUFR4/issues/56    |  Jeff                   |  ?   |
|     Issue 55    |  non-CCITTIA5 characters in GitHub .csv file     |     https://github.com/wmo-im/BUFR4/issues/55    |  Jeff                   | ?    |
|     Issue 54    |   disconnect between EUMETSAT ROMSAF documentation and WMO documentation re: 0-33-039 flag table                                                       |     https://github.com/wmo-im/BUFR4/issues/54    |       Simon           |   Include necessary amendment in FT2021-2  | 
|     Issue 50    |   Regulate the use of WIGOS Station Identifiers        |     https://github.com/wmo-im/BUFR4/issues/50    |       Jitsuko          |   See TT-WSI discussion  | 
|     Issue 28    |  Request of clarification regarding recent weather in SYNOP        |     https://github.com/wmo-im/BUFR4/issues/28    |       Jitsuko          |   ?  | 

### CCT issues
|     Issue No.    |     Issue   |     Link                                           |     Assignee                  |     Status                                                                     |
|----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|    Issue 29  |    Revise Publication to "Latest Version" Page on Community   |     https://github.com/wmo-im/CCT/issues/29    |    Anna                 |  Solved?   |
|    Issue 27    |       Changes to Manual on Codes Introduction and General Provisions     |     https://github.com/wmo-im/CCT/issues/27    |         Enrico         |  Not ready yet, scheduled in xxx   | 
|    Issue 23    |       Use of GRIB and BUFR registers in codes.wmo.int     |     https://github.com/wmo-im/CCT/issues/23    |        Jitsuko         |  Met Office experts and the Secretariat are working on IWXXM and will work on TDCF tables, especially table version control   | 

## Secretariat Updates
* FT-2021-1
   * focal point review is complete, email sent for WMO endorsement
* Normalisation of notes in manual and Github
* Update on PDF of the whole manual with recent changes identified, but pending library publication
* Community website updates - did not have time to discuss
   * New information on: https://community.wmo.int/amendment-processes-wis-manuals-and-guides
   * consolidating all relevant information at: https://community.wmo.int/volume-i2
* Pages to review for relevance
   * MTDCF homepage: https://community.wmo.int/activity-areas/wmo-codes/mtdcf
   * TDCF Guidance: https://community.wmo.int/activity-areas/wmo-codes/guidance
   * ...
## AOB
- next meeting April 20 and 21

# List of participants
|No.   |  Name |  Agency | Mar. 16 |
|---|---|---|---|
| 1 | Jitsuko HASEGAWA  |  JMA | X | 
| 2 | Enrico FUCILE  | WMO Secretariat  | X | 
| 3 | Abderrazak LEMKHENTER| Météo Maroc  | X | 
| 4 | Fang ZHAO | CMA  | X |
| 5 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  | X |
| 6 | Tom KRALIDIS |  Environment and Climate Change Canada | X |
| 7 | Jeffrey ATOR  | NOAA  | X |
| 8 | Sibylle KREBBER  |  DWD | X |
| 9 | Richard WEEDON  | Met office  | X |
| 10 | Sébastien VILLAUME |  ECMWF | X |
| 11 | Marijana CREPULJA  | ECMWF  | X |
| 12 | Simon Stuart ELLIOTT   |  EUMETSAT | X |
| 13 | Daniel LEE   |  EUMETSAT |  |
| 14 | Marian MAJAN   | HMEI | X |
| 15 | David Berry | NOC  | X |
| 16 | B. L. CHOY | HKO  |  |
| 17 | Denis STUBER | France, ET-DRC  | X |
| 18 | Anna MILAN  | WMO Secretariat  | X |
| 19 | Xiaoxia CHEN  | WMO Secretariat  |  |
