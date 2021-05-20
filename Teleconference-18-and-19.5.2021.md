# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 18-19.5.2021
# Agenda
1. Opening and approval of agenda
2. Secretariat updates
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. Schedule of FT2021-2
1. AOB

# Notes
## Secretariat Updates
* The library will publish a new version of the MoC vI.2 by mid-June with all of the amendments from FT2020-2 and FT2021-1. 
* FT-2021-2
   * The amendment documents will still be a subset of the entire manual, but I will have an almost complete document to use as a reference until they are published. 
* Normalisation of notes in manual and Github
   * All GRIB2 notes from the PDF manual and the Github project for GRIB2 templates live in one document and the template CSVs have new columns to reference note identifiers, code tables, and flag tables were updated.
   * e.g. [notes/templateNotes.csv](https://github.com/wmo-im/GRIB2/blob/ft21-2/notes/templateNotes.csv) and [product definition template 
4.40](https://github.com/wmo-im/GRIB2/blob/ft21-2/GRIB2_Template_4_40_ProductDefinitionTemplate_en.csv). 
   * Issues for tracking discussions and status
     * GRIB: https://github.com/wmo-im/GRIB2/issues/97
     * BUFR: https://github.com/wmo-im/BUFR4/issues/74
     * CCT: https://github.com/wmo-im/CCT/issues/58 
* Community website updates
   * New information on: https://community.wmo.int/amendment-processes-wis-manuals-and-guides
   * Working on consolidating all relevant information at: https://community.wmo.int/volume-i2
* I need volunteers to help review the following pages for relevance and determination of status - The team members suggested getting perspectives from regional reps. 
   * MTDCF homepage: https://community.wmo.int/activity-areas/wmo-codes/mtdcf
   * TDCF Guidance: https://community.wmo.int/activity-areas/wmo-codes/guidance
* Discuss options for removing the 'status' column in the tables
   * last meeting ==> ACTION: let us know if your centres are using 'experimental' or if you have ideas about status management.
   * options: A) remove status column and keep information in notes; B) change status to indicate deprecation only; or C) Do nothing - The team prefers **option B** and it is noted that there will need to be a review of the validity the status with values of deprecated. 
   * issues for tracking status/discussion 
     * https://github.com/wmo-im/CCT/issues/49
     * https://github.com/wmo-im/GRIB2/issues/80
     * https://github.com/wmo-im/BUFR4/issues/62

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
Team reviewed following proposals.
|     No.    |     GRIB2       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
| 1. |     Issue 79    |  Discipline 4, category 2 table: code entry 8     |     https://github.com/wmo-im/GRIB2/issues/79    |  Abde                   |  Contents validated, branch updated, moved to validated status  | 
| 2. |     Issue 33    |  GRIB Mercator grid types   |     https://github.com/wmo-im/GRIB2/issues/33    |   Abde                   |  Contents validated, branch updated, moved to validated status  |
|     3.     |     Issue 81    |     Add code table entry for character of precipitation  |     https://github.com/wmo-im/GRIB2/issues/81    |     Tom       |       Contents validated, branch updated, moved to validated status     |
|     4.     |     Issue 82    |     Add new codes for thermal stress indicators  |     https://github.com/wmo-im/GRIB2/issues/82    |     Tom     |  Note added only in PDF, branch is being updated      |
|     5.     |     Issue 84    |     Extend local time template to ensembles, postprocessed forecasts and average, accumulated or other statistically processed values   |     https://github.com/wmo-im/GRIB2/issues/84    |     Sébastien   | Sample and dump files are provided, branch will be updated, in validation status  |
|     6.     |     Issue 85    |     New GRIB2 code Table 4.2 entries requested by Norway  |     https://github.com/wmo-im/GRIB2/issues/85    |     Sébastien   |  Contents validated, branch updated, moved to validated status    |           
|     7.     |     Issue 86    |     New hydrological parameters in Code Table 4.2   |     https://github.com/wmo-im/GRIB2/issues/86    |     Sébastien   |   Two parameters (Snow melt rate, Water runoff and drainage rate) are validated, branch updated, moved to validated status. The other three parameters are moved to a new issue to consult with hydrology community.   |  
|     8.     |     Issue 95    |     new parameter "Solar induced chlorophyll fluorescence" for atmospheric composition modelling  |     https://github.com/wmo-im/GRIB2/issues/95    |     Sébastien   |   Contents validated, branch updated, moved to validated status   | 
|     9.     |     Issue 96    |     additional ocean parameters and levels  |     https://github.com/wmo-im/GRIB2/issues/96    |     Sébastien   |    Contents validated, branch updated, moved to validated status   | 
|     10.     |     Issue 92    |     code table 4.10: Most severe and most frequent precipitation type over a time period   |     https://github.com/wmo-im/GRIB2/issues/92    |     Sébastien   |   Proposal updated, issue title updated, contents validated, branch updated, moved to validated status  |  
|     11.     |     Issue 83    |     Validate Product definition template 4.10 |     https://github.com/wmo-im/GRIB2/issues/83    |     Richard    |   Branch will be updated, sample will be provided and validated by ECMWF, in validation status |
|     12.     |     Issue 87    |     Wet Bulb Potential Temperature (UK)   |     https://github.com/wmo-im/GRIB2/issues/87    |     Richard   |   Contents validated, branch will be updated, in validation status    |  
|     13.     |     Issue 88    |     cloud water mixing ratio (UK)   |     https://github.com/wmo-im/GRIB2/issues/88    |     Richard   |   Contents validated, branch will be updated, in validation status   |  
|     14.     |     Issue 89    |     surface adjusted wind (UK)   |     https://github.com/wmo-im/GRIB2/issues/89    |     Richard   |   pending    | 
|     15.     |     Issue 90    |     upward UV radiation (UK)  |     https://github.com/wmo-im/GRIB2/issues/90    |     Richard   |   Contents validated, branch will be updated, in validation status  | 
|     16.     |     Issue 91   |     convective cloud level (UK)  |     https://github.com/wmo-im/GRIB2/issues/91    |     Richard   |   Contents validated, branch will be created, in validation status | 
|     17.     |     Issue 93    |     publish codes for 4.2, product discipline 20 to manual  |     https://github.com/wmo-im/GRIB2/issues/93    |     Anna   |    Contents validated, will be reflected in the next PDF publication (no change in CSVs), moved to validated status   | 

### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
Team reviewed following proposals.
|     No.    |     BUFR4       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |   Issue 51    |   BUFR sequence for DAYCLI |     https://github.com/wmo-im/BUFR4/issues/51    |     Sergio      |   Code table of quality information was reviewed and recommended to have 8 bits. Once confirmed by ET-DRC, a new sample will be provided and validated by IBL and Met Office   | 
|     2.     |   Issue 54    |   disconnect between EUMETSAT ROMSAF documentation and WMO documentation re: 0-33-039 flag table |     https://github.com/wmo-im/BUFR4/issues/54    |       Simon           |   Contents validated, branch updated, moved to validated status  | 
|     3.     |     Issue 63    |     Proposal for new BUFR descriptor extended integrated mass density  |     https://github.com/wmo-im/BUFR4/issues/63  |     Marijana            |  Proposal updated, contents validated, branch updated, moved to validated status  |
|     4.     |     Issue 64   |     New code for Volcanic sulphur dioxide  |     https://github.com/wmo-im/BUFR4/issues/64    |     Marijana        |  Contents validated, branch updated, moved to validated status  |
|     5.     |     Issue 65    |     BUFR template for representation of ground based lidar observations  |     https://github.com/wmo-im/BUFR4/issues/65    |     Marijana       |  Proposal updated to be aligned with the existing sequence for single wavelength ground based lidar observations (3 09 026), contents validated, branch updated?, sample will be provided and validated by Met Office, in validation status |
|     6.     |     Issue 66   |     New BUFR descriptor and code table for Retrieval identifier  |     https://github.com/wmo-im/BUFR4/issues/66  |     Marijana            |  Proposal updated to 8 bits and to include only one entry at this moment, contents validated, branch updated, moved to validated status |
|     7.     |     Issue 16   |     New Table D sequence for reporting observations from ocean gliders  |     https://github.com/wmo-im/BUFR4/issues/16  |     Dave            |  Validation will be completed shortly, rebased branch will be updated, in validation status  |
|     8.     |     Issue 55   |    non-CCITTIA5 characters in GitHub .csv file  |     https://github.com/wmo-im/BUFR4/issues/55  |     Jeff     |  For diacritic characters, one column will be added to CSVs to keep original and alternate printable CCITTIA5 version (chosen case-by-case), branch updates in progress and will be completed by June, moved to in validation status, guidance document is required for future proposals |
|     9.     |     Issue 56   |     apparent paradox in BNF attachment for FM-94 BUFR in WMO 306 manual  |     https://github.com/wmo-im/BUFR4/issues/56  |     Jeff           |  Remove entire chapter 3, will be reflected in the next PDF publication (no change in CSVs), moved to validated status  |

### [Common Code Tables](https://github.com/wmo-im/CCT/projects/2)
Team reviewed following proposals.
|     No.    |     CCT       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 52    |     Add new entry in Common Code Table C12 to identify Saint-Denis (Réunion) as a sub-centre for Lannion (France)  |     https://github.com/wmo-im/CCT/issues/52    |    Yann      |  Contents validated (printable CCITTIA5 version: Saint-Denis (Reunion)), branch will be rebased in alignment with the discussion of [wmo-im/BUFR4#55](https://github.com/wmo-im/BUFR4/issues/55) and updated, in validation status  |
|     2.     |     Issue 50    |     Add new entry to Common Code Table C-5 to identify Nimbus-1 and Nimbus-2 satellite  |     https://github.com/wmo-im/CCT/issues/50    |     Marijana        | Contents validated, branch updated?, in validation status |
|     3.     |     Issue 51    |     Add new entries to Common Code Table C-8 to identify rescued data from Spascia  |     https://github.com/wmo-im/CCT/issues/51    |    Marijana                 |  Confirmed by CGMS TF,  contents validated, branch updated?, in validation status  |
|     4.     |     Issue 53    |     New data category for Lidar (ground based) in Common Code Table C–13  |     https://github.com/wmo-im/CCT/issues/53    |    Marijana     |   Sub-category added, contents validated, branch updated?, in validation status  |
|     5.     |     Issue 55    |     new chemical constituents/aerosols  |     https://github.com/wmo-im/CCT/issues/55    |   Sébastien    |   Contents validated, branch updated, moved to validated status  |
|     6.     |     Issue 57    |     new entry in CCT-13 for marine surface drones  |     https://github.com/wmo-im/CCT/issues/57    |   Jeff    |  Contents validated, branch updated, moved to validated status |

## Recommended practice of Github issue management
* When a new proposal (issue) is created, the issue is generally assigned to the person who makes the proposal and put in "submitted" status.
* Once the team agrees to the general approach and decides to go to validation status, chair moves the issue to "in validation" status and the Secretariat creates a branch. If further discussion is necessary, the issue is moved to "in discussion" status.
* Once the team agrees to the final proposal, asignee consolidates the finalized the proposal in the original post, updates the branch, and post a comment saying "branch updated" with mention to Chair and the Secretariat. (Please do not change issue status.)
* Chair confirms that the proposal is finalized and the associated branch is updated, and moved the issue to the "validated" status.

## Schedule for FT2021-2
The schedule was slightly updated as follows:
* Two 2-hour meetings to review new proposals: April 20-21
* Two 2-hour meetings to conclude the proposals: May 18-19
* Deadline for validation (if not completed by the meeting above): June 24
* One additional meeting to finalize remaining issues: June 29 TBD

## AOB

# List of participants
|No.   |  Name |  Agency | May. 18 | May. 19 |
|---|---|---|---|---|
| 1 | Jitsuko HASEGAWA  |  JMA | X |  |
| 2 | Enrico FUCILE  | WMO Secretariat  | X |  |
| 3 | Abderrazak LEMKHENTER| Météo Maroc  | X |  |
| 4 | Fang ZHAO | CMA  | X |  |
| 5 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  | X |  |
| 6 | Tom KRALIDIS |  Environment and Climate Change Canada | X |  |
| 7 | Jeffrey ATOR  | NOAA  | X |  |
| 8 | Sibylle KREBBER  |  DWD | X |  |
| 9 | Richard WEEDON  | Met office  | X |  |
| 10 | Sébastien VILLAUME |  ECMWF | X |  |
| 11 | Marijana CREPULJA  | ECMWF  | X |  |
| 12 | Simon Stuart ELLIOTT   |  EUMETSAT | X |  |
| 13 | Marian MAJAN   | HMEI | X |  |
| 14 | David Berry | NOC  | X |  |
| 15 | Denis STUBER | France, ET-DRC  |  |  |
| 16 | Christina Lief | USA, ET-DRC  |  |  |
| 17 | Anna MILAN  | WMO Secretariat  | X |  |
| 18 | Xiaoxia CHEN  | WMO Secretariat | X |  |