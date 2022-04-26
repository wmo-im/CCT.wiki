# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 26 and 28.04.2022
# Agenda
1. Opening and approval of agenda
1. Secretariat updates
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. Schedule of FT2022-2
1. AOB

## Secretariat Updates
* Status of normalization of GRIB2 template notes questions (Anna)
   * outstanding questions about note normalization are in issues with the "notes" label.
   * https://github.com/wmo-im/GRIB2/issues?q=is%3Aopen+is%3Aissue+label%3Anotes
* Status of normalization of BUFR4/CCT notes - Issues are closed, no further concerns at this point. 
   * ([BUFR4 #74](https://github.com/wmo-im/BUFR4/issues/74) and [CCT #58](https://github.com/wmo-im/CCT/issues/58))

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.
|     No.    |     GRIB2       |     Issue                                                                            |     Assignee                  |     Status                                                                     |
|------------|-----------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |    [Issue 89](https://github.com/wmo-im/GRIB2/issues/89)    |     Surface adjusted wind (UK)   |      Richard   |  in discussion   | 
|     2.     |    [Issue 147](https://github.com/wmo-im/GRIB2/issues/147)    |     New parameters and table for vegetation/irrigation/wetland (code Table 4.2 and new Code table 4.239 )    |   Sebastien      |   |
|     3.     |    [Issue 146](https://github.com/wmo-im/GRIB2/issues/146)    |  New category "Urban area" within discipline 2 "Land Surface Products"    |   Sebastien      |   |
|     4.     |    [Issue 150](https://github.com/wmo-im/GRIB2/issues/150)    | Code Table 4.2: parameters related to energy/water budgets |   Sebastien      |   |
|     5.     |    [Issue 149](https://github.com/wmo-im/GRIB2/issues/149)    | Code table 4.2 - New parameters for ocean modelling (part 2) |   Sebastien      |   |
|     6.     |    [Issue 151](https://github.com/wmo-im/GRIB2/issues/151)    | Code Table 4.2 - add pH in discipline 0 category 20 |   Sebastien      |   |
|  E. 1  |     [Issue 120](https://github.com/wmo-im/GRIB2/issues/120)    |  Code Table 4.240/Att.III - Error in function  |   Anna, Sibylle              |  in discussion, Sibylle is looking for the original proposal  |
|  E. 2  |     [Issue 145](https://github.com/wmo-im/GRIB2/issues/145)    | Correct units in Code table 4.2 discipline 4 category 4   |   Anna              |   |
|  E. 3 |     [Issue 144](https://github.com/wmo-im/GRIB2/issues/144)    |   Mistake in Flag table 3.4 - scanning mode |   Anna              |   |

### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
The list of issues under consideration, divided into substantial ones and those with editorial nature.

|     No.    |     BUFR4       |     Issue                                                                                                                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |   [Issue 78](https://github.com/wmo-im/BUFR4/issues/78)    |  Proposal for BUFRCREX_CodeFlag_en_40.csv |    Simon       |   |   
|     2.     |   [Issue 108](https://github.com/wmo-im/BUFR4/issues/108)    | New code for occultation sounding |    Marijana      |   | 
|     3.     |   [Issue 111](https://github.com/wmo-im/BUFR4/issues/111)    | New BUFR codes for Retrieval identifier |    Marijana      |   | 
|     4.     |   [Issue 115](https://github.com/wmo-im/BUFR4/issues/115)    | New BUFR template for CCI snow cover fraction |    Marijana      |   | 
|     5.     |   [Issue 112](https://github.com/wmo-im/BUFR4/issues/112)    | New code for TROPICS in Satellite classification |    Marijana      |   | 
|     6.     |   [Issue 109](https://github.com/wmo-im/BUFR4/issues/109)    | New BUFR descriptor for light source |    Marijana      |   |
|     7.     |   [Issue 114](https://github.com/wmo-im/BUFR4/issues/114)    |Code table 0 20 009 - General weather indicator (TAF/METAR): new entry NCD  |      Sybille   |   |
|     8.     |   [Issue 113](https://github.com/wmo-im/BUFR4/issues/113)    |Code table 0 08 092 - Measurement uncertainty expression: New entry   |      Sybille   |   |
|     9.     |   [Issue 117](https://github.com/wmo-im/BUFR4/issues/117)    | New BUFR template for TROPICS |    Marijana      |   |
|     10.     |   [Issue 106](https://github.com/wmo-im/BUFR4/issues/106)    | Create new 3-15-023 sequence, to allow for use of correct range of WMO identifiers which cannot be stored using 3-15-013  |    Jeff       |   |
|     11.     |   [Issue 5](https://github.com/wmo-im/BUFR4/issues/5)    | Additional bio-geochemical sequences for data from Argo profiling floats  |    David    |   |

### [Common Code Tables](https://github.com/wmo-im/CCT/projects/2)
The list of issues under consideration, divided into substantial ones and those with editorial nature.

|     No.    |     CCT       |     Issue                                                                                                                                                 |     Assignee                  |     Status                                                                     |
|------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|    1.     |     [Issue 84](https://github.com/wmo-im/CCT/issues/84)   |  Add a new entry to C-8 to identify GNOS-2 and MWTS-3 on FY-3E  |        Fang      |   |
|    2.     |     [Issue 85](https://github.com/wmo-im/CCT/issues/85)   |     Add a new entry to C-2 Korean equipment code for WeatheX WxR-301D  |        Marijana    |    |
|    3.     |     [Issue 86](https://github.com/wmo-im/CCT/issues/86)   |     Add a new entry to C-8 to dentify rescued satellite instruments, ALTIUS and TMS  |        Marijana    |    |
|    4.     |     [Issue 88](https://github.com/wmo-im/CCT/issues/88)   |     Add new entry to C-5 to identify ALTIUS, EarthCARE and TROPICS  |        Marijana    |    |
|    5.     |     [Issue 82](https://github.com/wmo-im/CCT/issues/82)   | New entry in Common Code Table C12 for DBNet station of Cayenne (French Guiana)     |        Yann |    |
|    6.     |     [Issue 91](https://github.com/wmo-im/CCT/issues/91)   | New entry in CCT C-14     |        Jeff |    |
|    7.     |     [Issue 92](https://github.com/wmo-im/CCT/issues/92)   | New H2O entries in C-14    |        Sebastien |    |
|    E 1.     |     [Issue 89](https://github.com/wmo-im/CCT/issues/89)   |    Fix typo in Common Code table C-14   |        Sebastien     |    | |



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
* Development of standardized reporting practices for hourly reporting from GBON stations (Issue 107)

# List of participants
|No.   |  Name |  Agency | Apr. 26 | Apr. 28 |
|---|---|---|---|---|
| 1| Jeffrey ATOR  | NOAA  |  |  | 
| 2 | Marijana CREPULJA  |  ECMWF |  |  | 
| 3 | Simon Stuart ELLIOTT   |  EUMETSAT |  |   | 
| 4 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  |  |  |
| 5 | Tom KRALIDIS |  Environment and Climate Change Canada ||   |
| 6 | Sibylle KREBBER  |  DWD |   |  |
| 7 | Abderrazak LEMKHENTER| Météo Maroc  |  |  |
| 8 | Marian MAJAN   | HMEI | |  |
| 9 | Sébastien VILLAUME |  ECMWF |  |   |
| 10 | Richard WEEDON  | Met office  |  |   |
| 11 | Enrico FUCILE  | WMO Secretariat  |   |  | 
| 12 | Anna MILAN  | WMO Secretariat  | |   |
| 13 | David BERRY  | WMO Secretariat  | |   | 
| 14 | Xiaoxia CHEN  | WMO Secretariat |  |    |