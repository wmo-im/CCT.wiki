# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 8.6.2022
# Agenda
1. Opening and approval of agenda
1. Secretariat updates
1. Daycli announcement (Denis)
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. Schedule of FT2022-2
1. AOB

## Secretariat Updates
* Example of best practices when updating a branch: https://github.com/wmo-im/GRIB2/issues/153
## DAYCLI (Denis)
* Denis submitted an abstract on the DAYCLI message that will be presented at the [2nd Climate Observation Conference](https://www.eventsforce.net/eumetsat/frontend/reg/thome.csp?pageID=14409&ef_sel_menu=226&eventID=34) in October 2022. He is inviting members of this team to review the abstract by 14 of June and a draft of the presentation in September.

## Fast-track 2022-2 proposals
The team discussed the following proposals. All notes are in the comment section of each issue. 

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.

|     No.    |     GRIB2       |     Issue                                                                            |     Assignee                  |     Status                                                                     |
|------------|-----------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |    [Issue 147](https://github.com/wmo-im/GRIB2/issues/147)    |     New parameters and table for vegetation/irrigation/wetland (code Table 4.2 and new Code table 4.239 )    |   Sebastien      |   |
|     2.     |    [Issue 146](https://github.com/wmo-im/GRIB2/issues/146)    |  New category "Urban area" within discipline 2 "Land Surface Products"    |   Sebastien      | |
|     3.     |    [Issue 150](https://github.com/wmo-im/GRIB2/issues/150)    | Code Table 4.2: parameters related to energy/water budgets |   Sebastien      |   |
|     4.     |    [Issue 149](https://github.com/wmo-im/GRIB2/issues/149)    | Code table 4.2 - New parameters for ocean modelling (part 2) |   Sebastien      |branch updated, finalized |
|     5.     |    [Issue 151](https://github.com/wmo-im/GRIB2/issues/151)    | Code Table 4.2 - add pH in discipline 0 category 20 |   Sebastien      |  branch updated, finalized |
|  E. 1  |     [Issue 120](https://github.com/wmo-im/GRIB2/issues/120)    |  Code Table 4.240/Att.III - Error in function  |   Anna, Sibylle              | Edit PDF only  |
|  E. 2  |     [Issue 145](https://github.com/wmo-im/GRIB2/issues/145)    | Correct units in Code table 4.2 discipline 4 category 4   |   Anna              |  branch updated, finalized |
|  E. 3 |     [Issue 144](https://github.com/wmo-im/GRIB2/issues/144)    |   Mistake in Flag table 3.4 - scanning mode |   Anna                |branch updated, finalized |

### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
The list of issues under consideration, divided into substantial ones and those with editorial nature.

|     No.    |     BUFR4       |     Issue                                                                                                                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|  
|     1.     |   [Issue 108](https://github.com/wmo-im/BUFR4/issues/108)    | New code for occultation sounding |    Marijana      | branch updated, finalized  | 
|     2.     |   [Issue 111](https://github.com/wmo-im/BUFR4/issues/111)    | New BUFR codes for Retrieval identifier |    Marijana      |  The data providers proposed a new name for the entry. Disscuss at the meeting. Branch updated     | 
|     3.     |   [Issue 115](https://github.com/wmo-im/BUFR4/issues/115)    | New BUFR template for CCI snow cover fraction |    Marijana      | Sybille validated sample data. Branch updated, finalised.| 
|     4.     |   [Issue 112](https://github.com/wmo-im/BUFR4/issues/112)    | New code for TROPICS in Satellite classification |    Marijana      |  branch updated, finalized| 
|     5.     |   [Issue 109](https://github.com/wmo-im/BUFR4/issues/109)    | New BUFR descriptor for light source |    Marijana      | branch updated, finalized |
|     6.     |   [Issue 114](https://github.com/wmo-im/BUFR4/issues/114)    |Code table 0 20 009 - General weather indicator (TAF/METAR): new entry NCD  |      Sybille   | branch updated, finalized  |
|     7.     |   [Issue 113](https://github.com/wmo-im/BUFR4/issues/113)    |Code table 0 08 092 - Measurement uncertainty expression: New entry   |      Sybille   | branch updated, finalized |
|     8.     |   [Issue 117](https://github.com/wmo-im/BUFR4/issues/117)    | New BUFR template for TROPICS |    Marijana      |  Consultation with CGMS in progress, until mid June.|
|     9.     |   [Issue 106](https://github.com/wmo-im/BUFR4/issues/106)    | Create new 3-15-023 sequence, to allow for use of correct range of WMO identifiers which cannot be stored using 3-15-013  |    Jeff       | Sybille, David, Sergio validated sample data; branch updated, finalized |
|     10.     |   [Issue 118](https://github.com/wmo-im/BUFR4/issues/118)    | New Table B descriptor for "Satellite sub-identifier"  |    Jeff       | branch updated, finalized |

The list of issues under consideration, divided into substantial ones and those with editorial nature.

|     No.    |     CCT       |     Issue                                                                                                                                                 |     Assignee                  |     Status                                                                     |
|------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|    1.     |     [Issue 84](https://github.com/wmo-im/CCT/issues/84)   |  Add a new entry to C-8 to identify GNOS-2 and MWTS-3 on FY-3E  |  XUE Lei         | branch updated, finalized  |
|    2.     |     [Issue 85](https://github.com/wmo-im/CCT/issues/85)   |     Add a new entry to C-2 Korean equipment code for WeatheX WxR-301D  |        Marijana    | branch updated, finalized  |
|    3.     |     [Issue 86](https://github.com/wmo-im/CCT/issues/86)   |     Add a new entry to C-8 to identify rescued satellite instruments, ALTIUS and TMS  |        Marijana    |   branch updated, finalized |
|    4.     |     [Issue 88](https://github.com/wmo-im/CCT/issues/88)   |     Add new entry to C-5 to identify ALTIUS, EarthCARE and TROPICS  |        Marijana    |  There is inconsistency with the numbers for TROPICS on WMO OSCAR and the numbers approved by CGMS.   |
|    5.     |     [Issue 82](https://github.com/wmo-im/CCT/issues/82)   | New entry in Common Code Table C12 for DBNet station of Cayenne (French Guiana)     |        Yann |  branch updated, finalized |
|    6.     |     [Issue 91](https://github.com/wmo-im/CCT/issues/91)   | New entry in CCT C-14     |        Jeff | branch updated, finalized  |
|    7.     |     [Issue 92](https://github.com/wmo-im/CCT/issues/92)   | New H2O entries in C-14    |        Sebastien |  In progress, Sebastien to add code numbers for new entries.  |
|    8.     |     [Issue 103](https://github.com/wmo-im/CCT/issues/103)   |  Add new entry to C-5 for SMAP   |        Simon | branch updated  |   |
|    9.     |     [Issue 104](https://github.com/wmo-im/CCT/issues/104)   | Add new entries to C-8 to identify SMAP instrument on SMAP spacecraft  |        Simon |  branch updated, finalized    |
|    E 1.     |     [Issue 89](https://github.com/wmo-im/CCT/issues/89)   |    Fix typo in Common Code table C-14   |        Sebastien     | branch updated, finalized |



## Recommended practice of Github issue management
* When a new proposal (issue) is created, the issue is generally assigned to the person who makes the proposal and put in "submitted" status.
* Once the team agrees to the general approach and decides to go to validation status, chair moves the issue to "in validation" status and the Secretariat creates a branch. If further discussion is necessary, the issue is moved to "in discussion" status.
* Once the team agrees to the final proposal, asignee consolidates the finalized the proposal in the original post, updates the branch, and post a comment saying "branch updated" with mention to Chair and the Secretariat. (Please do not change issue status.)
* Chair confirms that the proposal is finalized and the associated branch is updated, and moved the issue to the "validated" status.

## Schedule for FT2022-2
* One 2-hour meeting to confirm schedule: March 16
* Deadline for submission of proposals: March 31
* Two 2-hour meetings to review new proposals: April 26 & 28
* Two 2-hour meetings to conclude the proposals: May 18-19
* Deadline for validation (if not completed by the meeting above): June 3
* One additional meeting to finalize remaining issues if necessary: June 8
* National Focal Point review: mid-July 2022
* WMO adoption process: mid-September 2022
* Codes are officially operational: mid-November 2022

## AOB
* The team discussed options for an inperson meeting in 2023
* Next meeting will be sometime in September and dates will be determined by a Doodle Poll

# List of participants

|No.   |  Name |  Agency | Jun 8 |  
|---|---|---|---|
| 1| Jeffrey ATOR  | NOAA  | X |   
| 2 | Marijana CREPULJA  |  ECMWF | X |   
| 3 | Simon Stuart ELLIOTT   |  EUMETSAT | X |  
| 4 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  | X |
| 5 | Tom KRALIDIS |  Environment and Climate Change Canada | |  
| 6 | Sibylle KREBBER  |  DWD |X|
| 7 | Abderrazak LEMKHENTER| Météo Maroc  | X |
| 8 | Marian MAJAN   | HMEI | X |
| 9 | Sébastien VILLAUME |  ECMWF | X |
| 10 | Richard WEEDON  | Met office  |   |
| 11 | XUE Lei | CMA | |
| 12 | Antoine MERLE | EUMETSAT| X |
| 13 | Enrico FUCILE  | WMO Secretariat  |  | 
| 14 | Anna MILAN  | WMO Secretariat  | X | 
| 15 | David BERRY  | WMO Secretariat  |  |  
| 16 | Denis Stuber  |  | X | 
