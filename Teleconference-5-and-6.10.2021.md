# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 5-6.10.2021
# Agenda
1. Opening and approval of agenda
1. Secretariat updates
1. Updates on specific activities
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. Schedule of FT2022-1
1. AOB

## Secretariat Updates
* Overview of notes (anna)
  * https://github.com/wmo-im/CCT/issues/58
  * https://github.com/wmo-im/GRIB2/issues/98
  * https://github.com/wmo-im/GRIB2/issues/118
  * https://github.com/wmo-im/BUFR4/issues/74

## Updates on specific activities
* Standard development for Uncrewed Aircraft Systems (UAS): new activity - Dean Lockett (WMO)
  * Dean presented on UAS: this activity comes through an approval by WMO Infrastructure Commission and limitation is use of airspace; outcome from workshop in 2019 was to work towards a demonstration of the systems and their potential contribution to meteorology and to develop the terms of reference for this campaign; the demo will start in 2023; https://community.wmo.int/uas-demonstration; they are working on developing UAS data representation with CF-NetCDF format initially and then translate to BUFR representation from NetCDF. (Jitsuko) Is there an expert team on the demo team? (Dean) there is an ad-hoc sub-group under the JET-ABO to develop the standard formats and there is a WMO committee for organizing the campaign. (Jitsuko) Mariana and Simon can propose these formats to the ET-Data Task Teams, probably next year. (Simon) the approach could be similar to the CF-NetCDF profile for weather radar data (for the NetCDF data format); (Dean) the campaign doesn't require fully adopted data formats to move forward.     
* DAYCLI BUFR sequence: status update 
  * (Jitsuko) Sergio provided some sample data, doing final checking of the time period approach to make sure that the proposed sequence can represent all of the existing practices and hopefully this can be approved during FT2022-1. (Sergio) testing with software and also asking for extra samples for the check. (Jitsuko) The branch needs to be updated as soon as possible to reflect latest decisions for decoding.

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.
|     No.    |     GRIB2       |     Issue                                                                            |     Assignee                  |     Status                                                                     |
|------------|-----------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |    [Issue 89](https://github.com/wmo-im/GRIB2/issues/89)    |     Surface adjusted wind (UK)   |      Richard   |   pending  | 
|     2.     |     [Issue 106](https://github.com/wmo-im/GRIB2/issues/106)|    Code table 4.2: new hydrological parameters, part 2  |   Sébastien   |   Reviewed by hydrological experts  | 
|     3.     |     [Issue 108](https://github.com/wmo-im/GRIB2/issues/108)    |     Convective lightning potential index   |     Sibylle   |   Checking status   | 
|   4.  |    [Issue 109](https://github.com/wmo-im/GRIB2/issues/109)    |  Code table 4.2 height (agl) and altitude (amsl) disambiguation     |    Mark     |    | 
|  5.  |     [Issue 110](https://github.com/wmo-im/GRIB2/issues/110)    |  Code Table 4.201: changing entry 0 "reserved" to "no precipitation/none"   |    Sébastien                 |  branch to be created  |
|  6.  |     [Issue 118](https://github.com/wmo-im/GRIB2/issues/118)    |  Normalize template notes questions  |    Anna, to be added                |    |
|  7.  |     [Issue 119](https://github.com/wmo-im/GRIB2/issues/119)    |  Code table 4.2: New parameters for thermal discomfort indexes  |    Sébastien                |  To be consulted with experts  |
|  8.  |     [Issue 121](https://github.com/wmo-im/GRIB2/issues/121)    |  Add new wave parameters to code table 4.2  |    Sébastien                |   branch to be created |
|    E 1.     |    [Issue 113](https://github.com/wmo-im/GRIB2/issues/113)    |     Fix Typo in PDT 4.53 and 4.54  |     Anna      |      Only CSV?,  branch will be created    |
|    E 2.    |    [Issue 115](https://github.com/wmo-im/GRIB2/issues/115)    |     Fix typo in Code Table 4.246  |     Anna   |  Only CSV, branch will be created |
|  E 3.     |     [Issue 116](https://github.com/wmo-im/GRIB2/issues/116)    |     Unit of vorticity in code table 3.15 |       Anna   | Both PDF and CSV, branch will be created    |           
|  E. 4    |   [Issue 117](https://github.com/wmo-im/GRIB2/issues/117)    |     Fix code table 4.248 formatting  |     Anna   |   Only CSV, branch will be created   |  
|  E. 5  |     [Issue 120](https://github.com/wmo-im/GRIB2/issues/120)    |  Code Table 4.240/Att.III - Error in function  |   Anna               |    |


### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.
|     No.    |     BUFR4       |     Issue                                                                                                                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |   [Issue 51](https://github.com/wmo-im/BUFR4/issues/51)    |   BUFR sequence for DAYCLI |        Sergio      |  Branch to be rebased and updated, checking format using sample data.  | 
|     2.     |   [Issue 78](https://github.com/wmo-im/BUFR4/issues/78)|  Proposal for BUFRCREX_CodeFlag_en_40.csv |     Daniel      |  To be discussed at the CGMS group  | 
|     3.     |   [Issue 83](https://github.com/wmo-im/BUFR4/issues/83)    |  New entries of Code Table 0 01 036 (UK) |        Anna      |  Branch to be created  | 
|     4.     |   [Issue 85](https://github.com/wmo-im/BUFR4/issues/85)    |  New BUFR template for the GIIRS (Geostationary Interferometric Infrared Sounder) observations |    Marijana      |  To be consulted with interested parties  | 
|     5.     |   [Issue 88](https://github.com/wmo-im/BUFR4/issues/88)    |  Table B 0 08 045 is missing |    Anna   | Not sure if this is editorial   | 
|     6.     |   [Issue 89](https://github.com/wmo-im/BUFR4/issues/89)    |  Proposal for BUFRCREX_TableB_en_15.csv, change reference value for 0 08 083 |   Sybille   |    | 
|     7.     |   [Issue 90](https://github.com/wmo-im/BUFR4/issues/90)    |  New BUFR template for cloud radar observations and new descriptors table B class 21 |   Marijana   |    | 
|     8.     |   [Issue 91](https://github.com/wmo-im/BUFR4/issues/91)    |  New BUFR template for cloud and aerosol observations from satellite lidar |   Marijana   |    | 
|     9.     |   [Issue 92](https://github.com/wmo-im/BUFR4/issues/92)    |  Proposal for Code Table 0-02-020, Satellite classification |  Simon   |    | 
|     E 1.     |     [Issue 80](https://github.com/wmo-im/BUFR4/issues/80)    |     CodeFlag 031031 is missing EntryName value  |   Anna       |   |


### [Common Code Tables](https://github.com/wmo-im/CCT/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.
|     No.    |     CCT       |     Issue                                                                                                                                                 |     Assignee                  |     Status                                                                     |
|------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|    1.     |     [Issue 63](https://github.com/wmo-im/CCT/issues/63)   |     Add new entries to C-5 to identify HY-2D, FY-3E and FY-4B satellites of China  |        Fang      | branch to be created   |
|    2.     |     [Issue 64](https://github.com/wmo-im/CCT/issues/64)   |     Add a new entry to C-2 for radiosonde of China  |        Fang      |  branch to be created  |
|    3.     |     [Issue 65](https://github.com/wmo-im/CCT/issues/65)   |     Add new entries in C-14 for Tellurium 131 and Neodymium 137  |       Sybille      |    |
|    4.     |     [Issue 66](https://github.com/wmo-im/CCT/issues/66)   |     Add new Centre in C-11  |        Sebastien     |  branch to be created  |
|    5.     |     [Issue 67](https://github.com/wmo-im/CCT/issues/67)   |     Add new entry to Common Code Table C-8 for SWIM instrument on CFOSAT |       Simon      | branch to be created   |
|    6.     |     [Issue 68](https://github.com/wmo-im/CCT/issues/68)   |     New entries needed in Common Code Table C-5 for EUMETSAT satellites |       Simon      | branch to be created   |
|    7.     |     [Issue 69](https://github.com/wmo-im/CCT/issues/69)   |     Add new entry to Common Code Table C-8 for Meteosat Third Generation (MTG) instruments |      Simon      | branch to be created   |
|    7.     |     [Issue 70](https://github.com/wmo-im/CCT/issues/70)   |     Add new entry to Common Code Table C-8 for Metop Second Generation (Metop-SG) instruments |      Simon      | branch to be created   |
|    E 1.     |     [Issue 61](https://github.com/wmo-im/CCT/issues/61)   |     Correction of spelling: milimetre in C08.csv  |        Anna      |  Correction will be made both in PDF and CSV, branch will be created  |

## Recommended practice of Github issue management
* When a new proposal (issue) is created, the issue is generally assigned to the person who makes the proposal and put in "submitted" status.
* Once the team agrees to the general approach and decides to go to validation status, chair moves the issue to "in validation" status and the Secretariat creates a branch. If further discussion is necessary, the issue is moved to "in discussion" status.
* Once the team agrees to the final proposal, asignee consolidates the finalized the proposal in the original post, updates the branch, and post a comment saying "branch updated" with mention to Chair and the Secretariat. (Please do not change issue status.)
* Chair confirms that the proposal is finalized and the associated branch is updated, and moved the issue to the "validated" status.

## Schedule for FT2022-1
* One 2-hour meeting to confirm schedule: September 13
* Deadline for submission of proposals: September 30
* Two 2-hour meetings to review new proposals: October 5-6
* Two 2-hour meetings to conclude the proposals: November 9-10
* Deadline for validation (if not completed by the meeting above): December 11
* One additional meeting to finalize remaining issues if necessary: December 14
* National Focal Point review: mid-January 2022
* WMO adoption process: mid-March 2022
* Codes are officially operational: mid-May 2022

## AOB
* xxx

# List of participants
|No.   |  Name |  Agency | Oct. 5 | Oct. 6 |
|---|---|---|---|---|
| 1 | Jitsuko HASEGAWA  |  JMA | X  | X | 
| 2 | Enrico FUCILE  | WMO Secretariat  |   |  | 
| 3 | Abderrazak LEMKHENTER| Météo Maroc  | X |  |
| 4 | Fang ZHAO | CMA  | X | X | 
| 5 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  | X | X |
| 6 | Tom KRALIDIS |  Environment and Climate Change Canada | X | X |
| 7 | Jeffrey ATOR  | NOAA  | X |  X | 
| 8 | Sibylle KREBBER  |  DWD |   |   |
| 9 | Richard WEEDON  | Met office  | X | X |
| 10 | Sébastien VILLAUME |  ECMWF | X | X |
| 11 | Marijana CREPULJA  | ECMWF  | X | X | 
| 12 | Simon Stuart ELLIOTT   |  EUMETSAT | X |  X | 
| 13 | Marian MAJAN   | HMEI |  | X |
| 14 | Anna MILAN  | WMO Secretariat  | X | X |
| 15 | David BERRY  | WMO Secretariat  |  | X | 
| 16 | Xiaoxia CHEN  | WMO Secretariat | X | X |
| 17 | Dean LOCKETT  | WMO Secretariat | X |   |
