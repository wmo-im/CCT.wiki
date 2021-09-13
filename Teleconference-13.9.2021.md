# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 13.9.2021
# Agenda
1. Opening and approval of agenda
1. Schedule of FT2022-1
1. Secretariat updates
1. Updates on specific activities
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. AOB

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

## Secretariat Updates
* Standard development for uncrewed aircraft observations: new activity (deferred)
   * (EF) the 2nd meeting will take place tomorrow and (MK) they will use marine trajectories in NetCDF as a starting point and they will take a look at what needs to be represented in BUFR (EF) don't think there will be a need for Fast-Track right now. It would be good if Marijana could provide updates as it progresses. 
* MoC draft available at https://community.wmo.int/activity-areas/wis/wis-manuals
* Normalization of notes
     * GRIB: https://github.com/wmo-im/GRIB2/issues/97
     * BUFR: https://github.com/wmo-im/BUFR4/issues/74
     * CCT: https://github.com/wmo-im/CCT/issues/58


## Updates on specific activities
* DAYCLI BUFR sequence: status update
  * (JH) this was deferred to this FT cycle. the latest sequence is in the GitHub issue. the precision of the time period has changed and they are now producing some sample data from real data for validation. (SF) there is a sample available on the issue as a start. There was a discussion about whether the time should be local or UTC. After checking with current practices, it was determined to use UTC. 

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.
|     No.    |     GRIB2       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 89    |     surface adjusted wind (UK)   |     https://github.com/wmo-im/GRIB2/issues/89    |     Richard   |   pending  | 
|     2.     |     Issue 106   |    code table 4.2: new hydrological parameters, part 2  |     https://github.com/wmo-im/GRIB2/issues/106    |    Sébastien   |   Reviewd by hydrological experts  | 
|     3.     |     Issue 108    |     Convective lightning potential index   |     https://github.com/wmo-im/GRIB2/issues/108    |     Sibylle   |   Checking status   | 
|   4.  |     Issue 109    |  code table 4.2 height (agl) and altitude (amsl) disambiguation     |     https://github.com/wmo-im/GRIB2/issues/109    |  Mark     |    | 
|  5.  |     Issue 110    |  Code Table 4.201: changing entry 0 "reserved" to "no precipitation/none"   |     https://github.com/wmo-im/GRIB2/issues/110    |   Sébastien                 |    |
|    E 1.     |     Issue 113    |     Fix Typo in PDT 4.53 and 4.54  |     https://github.com/wmo-im/GRIB2/issues/113    |     Anna      |      Only CSV?,  branch will be created    |
|     E 2.    |     Issue 115    |     Fix typo in Code Table 4.246  |     https://github.com/wmo-im/GRIB2/issues/115    |      Anna   |  Only CSV, branch will be created |
|     E 3.     |     Issue 116    |     unit of vorticity in code table 3.15 |     https://github.com/wmo-im/GRIB2/issues/116    |     Anna   | Both PDF and CSV, branch will be created    |           
|     E. 4    |     Issue 117    |     fix code table 4.248 formatting  |     https://github.com/wmo-im/GRIB2/issues/117    |     Anna   |   Only CSV, branch will be created   |  


### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.
|     No.    |     BUFR4       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |   Issue 51    |   BUFR sequence for DAYCLI |     https://github.com/wmo-im/BUFR4/issues/51    |     Sergio      |   Checking format using sample data.  | 
|     2.     |   Issue 78    |  Proposal for BUFRCREX_CodeFlag_en_40.csv |     https://github.com/wmo-im/BUFR4/issues/78    |    Daniel      |    | 
|     3.     |   Issue 83    |  New entries of Code Table 0 01 036 (UK) |     https://github.com/wmo-im/BUFR4/issues/83    |    Anna      |    | 
|     4.     |   Issue 85    |  New BUFR template for the GIIRS (Geostationary Interferometric Infrared Sounder) observations |     https://github.com/wmo-im/BUFR4/issues/85    |    Marijana      |    | 
|     E 1.     |     Issue 80    |     CodeFlag 031031 is missing EntryName value  |     https://github.com/wmo-im/BUFR4/issues/80    |     Anna       |   |



### [Common Code Tables](https://github.com/wmo-im/CCT/projects/2)
The list of issues proposed so far, divided into substantial ones and those with editorial nature.
|     No.    |     CCT       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|    1.     |     Issue 63   |     Add new entries to C-5 to identify HY-2D, FY-3E and FY-4B satellites of China  |     https://github.com/wmo-im/CCT/issues/63    |    Fang      |    |
|    2.     |     Issue 64   |     Add a new entry to C-2 for radiosonde of China  |     https://github.com/wmo-im/CCT/issues/64    |    Fang      |    |
|    4.     |     Issue 64  |     new entry for radiosonde|     https://github.com/wmo-im/CCT/issues/64    |    Fang      |    |
|    E 1.     |     Issue 61   |     Correction of spelling: milimetre in C08.csv  |     https://github.com/wmo-im/CCT/issues/61    |    Anna      |  Correction will be made both in PDF and CSV, branch will be created  |


## Recommended practice of Github issue management
* When a new proposal (issue) is created, the issue is generally assigned to the person who makes the proposal and put in "submitted" status.
* Once the team agrees to the general approach and decides to go to validation status, chair moves the issue to "in validation" status and the Secretariat creates a branch. If further discussion is necessary, the issue is moved to "in discussion" status.
* Once the team agrees to the final proposal, asignee consolidates the finalized the proposal in the original post, updates the branch, and post a comment saying "branch updated" with mention to Chair and the Secretariat. (Please do not change issue status.)
* Chair confirms that the proposal is finalized and the associated branch is updated, and moved the issue to the "validated" status.


## AOB

# List of participants
|No.   |  Name |  Agency | Sep. 13 |
|---|---|---|---|
| 1 | Jitsuko HASEGAWA  |  JMA | X | 
| 2 | Enrico FUCILE  | WMO Secretariat  | X | 
| 3 | Abderrazak LEMKHENTER| Météo Maroc  | X |
| 4 | Fang ZHAO | CMA  | X | 
| 5 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  |  X |
| 6 | Tom KRALIDIS |  Environment and Climate Change Canada |  | 
| 7 | Jeffrey ATOR  | NOAA  | X | 
| 8 | Sibylle KREBBER  |  DWD |  X |
| 9 | Richard WEEDON  | Met office  | X |
| 10 | Sébastien VILLAUME |  ECMWF | X | 
| 11 | Marijana CREPULJA  | ECMWF  | X | 
| 12 | Simon Stuart ELLIOTT   |  EUMETSAT |  | 
| 13 | Marian MAJAN   | HMEI |  | 
| 14 | Anna MILAN  | WMO Secretariat  | X | 
| 15 | Xiaoxia CHEN  | WMO Secretariat |  | 
| 16 | Dave BERRY  | WMO Secretariat | X | 