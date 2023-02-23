# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 10.01.2023.
# Agenda
1. Opening and approval of agenda
1. Secretariat updates
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. Schedule of FT2023-1
1. AOB

## Fast-track 2023-1 proposals
The team discussed the following proposals. All notes are in the comment section of each issue. 

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.

|     No.    |     GRIB2       |     Issue                                                                            |     Assignee                                                                                     |
|------------|-----------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------|
|     1.     |    [Issue 167](https://github.com/wmo-im/GRIB2/issues/167)    | New section 4 templates to encode 2D wave spectra and wave parameters selected by wave period|   Sebastien      |
|     2.     |    [Issue 166](https://github.com/wmo-im/GRIB2/issues/166)    | GRIB2_Template_4_91_ProductDefinitionTemplate_en.csv: Possible off-by-one error in description|   Sebastien      |
|     3.     |    [Issue 157](https://github.com/wmo-im/GRIB2/issues/157)    | Categories 8-12 are defined in Common Code Table 4.1 but are not used in Code Table|      Anna  |
|     5.     |    [Issue 168](https://github.com/wmo-im/GRIB2/issues/168)    | Lost wave parameters in Code Table 4.2 during Fast Track 2019-1      | Sebastien
|     6.     |    [Issue 169](https://github.com/wmo-im/GRIB2/issues/169)    | New section 4 templates to encode anomalies, significance and other products in relation with a reference period   | Sebastien
|     7.     |    [Issue 170](https://github.com/wmo-im/GRIB2/issues/170)    | New Fire parameters in Code Table 4.2, discipline 2, category 4 Fire weather products  | Sebastien
|     8.     |    [Issue 171](https://github.com/wmo-im/GRIB2/issues/171)    | New section 4 templates to encode optical products at a particular wavelength or for a particular wavelength range | Sebastien
|     9.     |    [Issue 172](https://github.com/wmo-im/GRIB2/issues/172)    | New Parameter entries in Code table 4.2 for Copernicus and Destination Earth projects | Sebastien
| 10.        |    [Issue 174](https://github.com/wmo-im/GRIB2/issues/174)    |Additional Fire Weather field to Code Table 4.2, Discipline 2, Category 4 (Fire Weather Products) |    Andrew Benjamin (NCEP/NOAA)/Jeff Baghet


### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
The list of issues under consideration, divided into substantial ones and those with editorial nature.

|     No.    |     BUFR4       |     Issue                                                                                                                                           |     Assignee                  |   
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------|
|     1.     |[Issue 132](https://github.com/wmo-im/BUFR4/issues/132) |  New BUFR template for the TROPICS  |    Marijana      |
|     2.     |[Issue 136](https://github.com/wmo-im/BUFR4/issues/136)    | Proposal for new BUFR table entries for EPS-SG : MWI, ICI, SCA, IAS 1, MWS |   Simon & Antoine    |
|     3.     |[Issue 139](https://github.com/wmo-im/BUFR4/issues/139) |  Proposal for new BUFR table entries for FY-4 GIIRS| Xuelei     |
|     4.     |[Issue 138](https://github.com/wmo-im/BUFR4/issues/138) |  New BUFR template for Aerosol Optical Depth |    Marijana      |
|     5.     |[Issue 16](https://github.com/wmo-im/BUFR4/issues/16) |  New Table D sequence for reporting observations from ocean gliders |  Dave    |


### [CCT](https://github.com/wmo-im/CCT/projects/2)
The list of issues under consideration, divided into substantial ones and those with editorial nature.

|     No.    |     CCT      |     Issue                                                                                                                                           |     Assignee                  |   
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------|
|     1.     |[Issue 108](https://github.com/wmo-im/CCT/issues/108)| Change name of Turkey|   Anna   | 
|     2.     |[Issue 110](https://github.com/wmo-im/CCT/issues/110)| Additions to Common Code Table C-3 Instrument make and type for water temperature profile measurements|    Anna   |
|     3.     |[Issue 113](https://github.com/wmo-im/CCT/issues/113)| C08.csv, new entry to identify GEMS and OMPS-limb instruments|   Marijana   | 
|     4.     |[Issue 114](https://github.com/wmo-im/CCT/issues/114)| C13.csv, New sub-category for aerosol|   Marijana   | 
|     5.     |[Issue 116](https://github.com/wmo-im/CCT/issues/116)| Add new entry in Common Code Table C12 to identify NOAA Satellite Operations Facility as a sub-centre for EUMETSAT |   Simon   |
|     6.     |[Issue 122](https://github.com/wmo-im/CCT/issues/122)| C13, 31/8 addition of new entry for data from ocean gliders|   Dave   | 


## Other Proposals
|     No.    |     GRIB2       |     Issue                                                                            |     Assignee                                                                                     |
|------------|-----------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------|
| 1. |    [Issue 163](https://github.com/wmo-im/GRIB2/issues/163)    | Divide CodeFlag_4_2.csv into multiple files|    Anna

## Face to Face Meeting
* (Anna) we should discuss options for the focus of the F2F meeting (Simon) will this be all of ET-Data, because this will change the scope and agenda of the meeting
* other ideas: 
  ** GeoJSON format
  ** GRIB3
  ** GRIB3 using BUFR5 structure?!
  ** GBON requirements
  ** WIGOS identifiers/other WIGOS issues
* Most team members cannot meet in April


## Recommended practice of Github issue management
* When a new proposal (issue) is created, the issue is generally assigned to the person who makes the proposal and put in "submitted" status.
* Once the team agrees to the general approach and decides to go to validation status, chair moves the issue to "in validation" status and the Secretariat creates a branch. If further discussion is necessary, the issue is moved to "in discussion" status.
* Once the team agrees to the final proposal, asignee consolidates the finalized the proposal in the original post, updates the branch, and post a comment saying "branch updated" with mention to Chair and the Secretariat. (Please do not change issue status.)
* Chair confirms that the proposal is finalized and the associated branch is updated, and moved the issue to the "validated" status.

## Schedule for FT2023-1
* One-hour meeting to confirm schedule: September 22, 11-12 UTC
* Deadline for submission of proposals: October 3
* Two 2-hour meetings to review new proposals: October 4-5, 12-14 UTC
* Two 2-hour meetings to conclude the proposals: November 1, 12-14 UTC and November 2, 13:30-15 UTC
* Two 2-hour meetings to conclude the proposals: November 21, 13-15 UTC 
* Two 2-hour meetings to finalize remaining issues if necessary : December 12-13, 13-15 UTC
* Finalize all proposals - mid January 2023
* National Focal Point review: first of February 2023
* WMO adoption process: first of April 2023
* Codes are officially operational: mid-May 2023

## AOB


# List of participants

|No.   |  Name |  Agency | January 10 |  |
|---|---|---|---|--|
| 1| Jeffrey ATOR  | NOAA  | X|   |
| 2 | Marijana CREPULJA  |  ECMWF |X | |
| 3 | Simon Stuart ELLIOTT   |  EUMETSAT |X |  |
| 4 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  |||
| 5 | Tom KRALIDIS |  Environment and Climate Change Canada | |  |
| 6 | Sibylle KREBBER  |  DWD |X||
| 7 | Abderrazak LEMKHENTER| Météo Maroc  | X ||
| 8 | Marian MAJAN   | HMEI | X||
| 9 | Sébastien VILLAUME |  ECMWF | X ||
| 10 | Richard WEEDON  | Met office  |   ||
| 11 | XUE Lei | CMA |||
| 12 | Antoine MERLE | EUMETSAT| X ||
| 13 | Enrico FUCILE  | WMO Secretariat  |  | |
| 14 | Anna MILAN  | WMO Secretariat  | X | |
| 15 | David BERRY  | WMO Secretariat  | X |
| 16 | Victor TURPINO (guest)| OceanOPS | X| |  
