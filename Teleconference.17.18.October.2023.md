# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 
* 17 and 18 October 12-14h UTC

# Agenda (draft)
1. Opening and approval of agenda
1. Secretariat updates
1. Revisit [actions](https://github.com/wmo-im/CCT/wiki/20.to.22.September.2023#actions) from last meeting 
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. AOB

## Notes
### Tuesday
 - Marijana opened the meeting
 - The team revisited actions from the last meeting
 - Sebastien talked about options for drought index codes GRIB2/issues/221
 - Lennart discussed recent changes to the GRIB2/issues/173
 - The team discussed the plan for updating GRIB code table 4.2 and prefers to have the table change in between fast-track proposal 
 - Jeff Ator introduced new ocean and ice parameters GRIB2/issues/222
 - Sebastien introduced GRIB2/issues/224, GRIB2/issues/225, GRIB2/issues/226
 - Chris and Martin introduced their request for [map GRIB to ISO 19111 Issue 187](https://github.com/wmo-im/GRIB2/issues/187); a decision on how to move forward - see notes
 
### Wednesday
- Marijana opened the meeting
- Giannokos and Sebastien, from Geosphere, introduced  BUFR issue #184
- Lennart responded to the comments on GRIB issue 173
- Sebastien introduced GRIB2 issue 227
- team briefly looked at BUFR issue 78
- Marijana provided a status on BUFR issue 158
- Marijana introduced CCT issues 163 and 164, there was a discussion on practices for introducing proposals codes for instruments/satellites maintained by satellite agencies
- Xue Lei introduced CCT issue 166
  - Team discussed how represent radiosondes that were reused and a new issue can be opened to address this if needed 
- Sebastien showed his approach in GRIB issue 221
- COB - Marijana asked if all proposals were in GitHub and the team confirmed

## Fast-track 2024-1 proposals
_All notes are in the comment section of each issue._

### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
1. [Updates to facilitate needs in modelling for nuclear protection #173](https://github.com/wmo-im/GRIB2/issues/173) - Lennart/Sebastien- in discussion*
1. [new entry for "Convectively-induced turbulence" in Code Table 4.2 #218](https://github.com/wmo-im/GRIB2/issues/218) - Jeff - in validation
1. [Additional entry of length or number of octets in GRIB2_Template_ csv-files #219](https://github.com/wmo-im/GRIB2/issues/219) - Sybille - in discussion
1. [Code Table 4.2 : adding new parameters #220](https://github.com/wmo-im/GRIB2/issues/220) - Sebastien - preliminary, in discussion
1. [Encoding of Drought indexes as defined by WMO #221](https://github.com/wmo-im/GRIB2/issues/221) - Sebastien - preliminary, in discussion*
1. [new ocean and ice parameters in Code Table 4.2, Discipline 10 #222](https://github.com/wmo-im/GRIB2/issues/222) (Jeff)*, in validation
1. [new probability templates for large ensemble #224](https://github.com/wmo-im/GRIB2/issues/224) - Sebastien - in discussion*
1. [new templates for probability forecasts based on focal statistics #225](https://github.com/wmo-im/GRIB2/issues/225) - Sebastien - in discussion*
1. [new section 4 template for further statistics on probabilities based on focal statistics #226](https://github.com/wmo-im/GRIB2/issues/226) - Sebastien - in discussion*
1. [new hydrology parameters in code Table 4.2 #227](https://github.com/wmo-im/GRIB2/issues/227) - Sebastien - in validation*

### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
1. [Proposal for BUFRCREX_CodeFlag_en_40.csv #78](https://github.com/wmo-im/BUFR4/issues/78) - Simon - in validation*
1. [BUFR Table D 10, New BUFR template for satellite reflectance #158](https://github.com/wmo-im/BUFR4/issues/158) - Marijana - in discussion
1. [Code table 042017 new quality flags for wave spectra #166](https://github.com/wmo-im/BUFR4/issues/166) - Marijana - in validation
1. [Retirement of CREX #180](https://github.com/wmo-im/BUFR4/issues/180) - Anna/Sibylle? - in discussion for INFCOM-3*
1. [Update BUFRCREX_TableB_en_04.csv: Lidar L2b classification type #181](https://github.com/wmo-im/BUFR4/issues/181) - Marijana - in validation 
1. [Update BUFRCREX_CodeFlag_en_01.csv Retrieval identifier #182](https://github.com/wmo-im/BUFR4/issues/182) - Marijana - in validation*
1. [Fix notes CSVs for Table D Category 1 #183](https://github.com/wmo-im/BUFR4/issues/183) - Anna - GitHub cleanup
1. [New BUFR entries for representing ASCAT in BUFR #184](https://github.com/wmo-im/BUFR4/issues/184) - Marijana - in discussion*

### [CCT](https://github.com/wmo-im/CCT/projects/2)
1. [CCT 02 code value errors? #126](https://github.com/wmo-im/CCT/issues/126) - Anna - in discussion
1. [CCT-1 and CCT-11, new entry for AWI #158](https://github.com/wmo-im/CCT/issues/158) - Sibylle - in validation
1. [CCT 05, new entries to identify TEMPO satellite #159](https://github.com/wmo-im/CCT/issues/159) - Marijana/Simon - in discussion
1. [CCT 08, new entry to identify TEMPO instrument #160](https://github.com/wmo-im/CCT/issues/160) - Marijana/Simon - in discussion
1. [CCT 05 request to EUMETSAT, ESA, EC to identify CO2M-A satellite #161](https://github.com/wmo-im/CCT/issues/161) - Marijana/Simon - in discussion
1. [CCT 05 request to identify GOSAT-2 #163](https://github.com/wmo-im/CCT/issues/163) - Marijana/Simon - in discussion*
1. [CCT 08 request to identify TANSO-FTS2 instrument #164](https://github.com/wmo-im/CCT/issues/164) - Marijana/Simon - in discussion*
1. [CCT 02, new entries to identify RadiosondeSoundingSystems of China #166](https://github.com/wmo-im/CCT/issues/166) - Shirley-Xuelei - in validation*

## Other issues
1. [Divide CodeFlag_4_2.csv into multiple files #163](https://github.com/wmo-im/GRIB2/issues/163) - Anna/Sebvi - in discussion
1. [map GRIB to ISO 19111 #187](https://github.com/wmo-im/GRIB2/issues/187)
1. [Register GRIB with IANA #175](https://github.com/wmo-im/GRIB2/issues/175) - close? - keep open until decision is made
1. [Register BUFR with IANA #140](https://github.com/wmo-im/BUFR4/issues/140) - close? - keep open until decision is made
1. [Use of GRIB and BUFR registers in codes.wmo.int #23](https://github.com/wmo-im/CCT/issues/23) - Anna
1. [Update broken links on WMO Community website #165](https://github.com/wmo-im/CCT/issues/165) - Anna 


## Schedule for FT2024-1
*   **15 Dec** - Complete validations of proposals
*   **15 Jan** - Finalize all proposals
    *   Validate and document (in issues) all proposals
    *   _2-week window to prepare amendments_
*   **1 Feb** - National Focal Point (NFP) review
    *   submit amendments for endorsement and review
    *   _2-month window for National Focal Point (NFP) review_
*   **1 April ** - WMO Adoption Procedure
    *   _1.5-month window for final WMO adoption and publication_
*   **15 May ** - operational date (we are planning on releasing the machine-readable codes earlier)

see: https://github.com/wmo-im/wmo-im.github.io/wiki/Fast-Track-Schedules


## Meeting schedule
* 17 and 18 October 2023
* 21 and 22 November 2023
* 12 December 2023
* ? January 2024

## AOB

# List of participants
## TT-TDCF Members
|No.   |  Name |  Agency | 17 Oct |  18 Oct|
|---|---|---|---|--|
| 1 | Jeffrey ATOR | NOAA  |X|X|
| 2 | Marijana CREPULJA (lead)|  ECMWF |X|X|
| 3 | Simon Stuart ELLIOTT |  EUMETSAT |X|X|
| 4 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  |X|X|
| 5 | Tom KRALIDIS |  Environment and Climate Change Canada |||
| 6 | Sibylle KREBBER |  DWD |X|X|
| 7 | Abderrazak LEMKHENTER| Météo Maroc  |||
| 8 | Marian MAJAN | HMEI |||
| 10 | XUE Lei | CMA |X|X|

## Collaborators/Guests
|  Name |  Agency | 17 Oct | 18 Oct|
|---|---|---|--|
| Sébastien VILLAUME | ECMWF |X|X|
| Antoine MERLE | EUMETSAT|X|X|
| Jakub Beer | HMEI|X|X|
| Lennart ROBERTSON |SMHI|X|X|
| Chris Little| UK Met |X|X|
| Martin Desruisseaux | GEOMATYS/OGC |X|
| Sebastien HANS |Geosphere||X|
| Giannokos APOSTOLOS|Geosphere||X|

## WMO Secretariat
|  Name | 17 Oct | 18 Oct|
|---|---|---|
| Anna MILAN  |X|X|
