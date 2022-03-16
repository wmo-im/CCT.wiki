# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 16.3.2022
# Agenda
1. Opening and approval of agenda
1. Schedule of FT2022-2
1. Secretariat updates
1. Updates on specific activities
1. Outstanding GRIB issues
1. Outstanding BUFR issues
1. Outstanding Common Code Tables issues
1. AOB

## Schedule for FT2022-2
* One-hour meeting to confirm schedule: March 16, 14-15 CET or 13-14 UTC
* Deadline for submission of proposals: March 31
* Two 2-hour meetings to review new proposals: April 13-14, 14-16 CEDT or 12-14 UTC
* Two 2-hour meetings to conclude the proposals: May 18-19,  14-16 CEDT or 12-14 UTC
* Deadline for validation (if not completed by the meeting above): June 3
* One additional meeting to finalize remaining issues if necessary: June 8,  14-16 CEDT or 12-14 UTC
* National Focal Point review: mid-July 2022
* WMO adoption process: mid-September 2022
* Codes are officially operational: mid-November 2022

## Updates on specific activities
* DAYCLI BUFR sequence ([Issue 51](https://github.com/wmo-im/BUFR4/issues/51))

## Secretariat Updates 
* to be discussed at another meeting
   * Status of normalization of GRIB2 template notes questions ([GRIB 2 #118](https://github.com/wmo-im/GRIB2/issues/118)): will take some more time to finalize, each question will be posted as a separated issue.
   * Status of normalization of BUFR4/CCT notes ([BUFR4 #74](https://github.com/wmo-im/BUFR4/issues/74) and [CCT #58](https://github.com/wmo-im/CCT/issues/58)): will take some more time to finalize, each question will be posted as a separated issue.
   * A new issue will be created to discuss if it is useful to indicate "deprecated" (or "discouraged" if more appropriate) in addition to "see Note X" in GRIB2 parameters that are "deprecated."

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
Outstanding issues of FT2022-1
|     No.    |     GRIB2       |     Issue                                                                            |     Assignee                  |     Status                                                                     |
|------------|-----------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |    [Issue 89](https://github.com/wmo-im/GRIB2/issues/89)    |     Surface adjusted wind (UK)   |      Richard   |  in discussion   | 
|  E. 1  |     [Issue 120](https://github.com/wmo-im/GRIB2/issues/120)    |  Code Table 4.240/Att.III - Error in function  |   Anna               |  in discussion, Sibylle is looking for the original proposal, will be discussed in FT2022-2  |

### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
Outstanding issues of FT2022-1
|     No.    |     BUFR4       |     Issue                                                                                                                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|    1.     |   [Issue 78](https://github.com/wmo-im/BUFR4/issues/78)|  Proposal for BUFRCREX_CodeFlag_en_40.csv |     Simon     |  To be discussed in FT2022-2  | 
|    2.     |   |  New BUFR template for the GIIRS (Geostationary Interferometric Infrared Sounder) observations |    Marijana      |  To discuss the sequence with interested parties, only table B descriptor was added in FT2022-1 ([Issue 85](https://github.com/wmo-im/BUFR4/issues/85)) | 


### [Common Code Tables](https://github.com/wmo-im/CCT/projects/2)
No outstanding issues


## Recommended practice of Github issue management
* When a new proposal (issue) is created, the issue is generally assigned to the person who makes the proposal and put in "submitted" status.
* Once the team agrees to the general approach and decides to go to validation status, chair moves the issue to "in validation" status and the Secretariat creates a branch. If further discussion is necessary, the issue is moved to "in discussion" status.
* Once the team agrees to the final proposal, asignee consolidates the finalized the proposal in the original post, updates the branch, and post a comment saying "branch updated" with mention to Chair and the Secretariat. (Please do not change issue status.)
* Chair confirms that the proposal is finalized and the associated branch is updated, and moved the issue to the "validated" status.

## AOB
* Development of standardized reporting practices (possibly including a new BUFR sequence) for hourly reporting from GBON stations 
  ([Issue 107](https://github.com/wmo-im/BUFR4/issues/107))

## Other discussions
* Jeff Ator: https://github.com/wmo-im/BUFR4/issues/106
  * The team discussed options for updating changing sequences and bits and the impact on users. Some software doesn't recognize versioning.


# List of participants
|No.   |  Name |  Agency | Mar. 16 |
|---|---|---|---|
| 1 | Marijana CREPULJA  | ECMWF  | X | 
| 2 | Anna MILAN  | WMO Secretariat  | X | 
| 3 | Abderrazak LEMKHENTER| Météo Maroc  | X |
| 4 | Fang ZHAO | CMA  | X | 
| 5 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  | X |
| 6 | Tom KRALIDIS |  Environment and Climate Change Canada |  | 
| 7 | Jeffrey ATOR  | NOAA  | X | 
| 8 | Sibylle KREBBER  |  DWD | X |
| 9 | Richard WEEDON  | Met office  |  |
| 10 | Sébastien VILLAUME |  ECMWF | X | 
| 11 | Simon Stuart ELLIOTT   |  EUMETSAT | X | 
| 12 | Marian MAJAN   | HMEI | X | 
| 13 | Enrico FUCILE  | WMO Secretariat  | X | 
| 14 | Dave BERRY  | WMO Secretariat | X | 
| 15 | Jitsuko HASEGAWA  | WMO Secretariat | X | 
