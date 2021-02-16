# Task Team on Table Driven Code Forms (TT-TDCF)

## Teleconference 28.1.2021
# Meeting summary
## Status report on the development of updated DAYCLI sequence ([Issue 51](https://github.com/wmo-im/BUFR4/issues/51))
Denis presented on the different definitions of climatological day in Luxembourg, France and Brazil to demonstrate that there is no homogeneity across the world. Sergio presented the first idea on how to encode a DAYCLI sequence. It was suggested to simplify the approach. 
There was a discussion about how to describe snow details. Discussion on looping versus subsets...
Action: Marijana post suggestion on dates to GitHub issue. 
Action: Sergio will provide some samples for testing. 

## Conclusion of remaining issues for FT2021-1 and summary
The team reviewed the following issues of GRIB2 and concluded as validated. For both issues, decoding of sample dataa was tested only by ECcodes but the team agreed to approve them considering the fact that main users of the products would be ECcodes users.

|     No.    |     GRIB2       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 53    |     New Product Definition Templates to generalize the percentiles (100-quantiles) forecast Templates to any q-quantiles  |     https://github.com/wmo-im/GRIB2/issues/53    |     Sébastien                 |  validated   |
|     2.     |     Issue 6    |     Composite local time in GRIB message                                                       |     https://github.com/wmo-im/GRIB2/issues/6    |         Sébastien          |   validated  | 

## Editorial changes submitted to FT2021-1
* The Secretariat presented editorial changes that were identified by the copyeditor during the publication process and the team agreed that these changes would be submitted to FT2021-1 for approval as editorial changes. 

### Proposal for Managing Status for BUFR, GRIB and CCT
* The Secretariat presented [the proposal](https://wmoomm-my.sharepoint.com/:w:/g/personal/amilan_wmo_int/ESSNINra1G9GqpAX3jmASD4BaX1zZKIeT_Z8MoNl8QNVxw?e=4KZriF) for managing status relying on Github workflow and for managing Github branch.
* The team agreed
  * to remove the "status" column of the tables.
  * to discourage the use of "pre-operational" status, by speeding up the publication of the tables.

## Updated schedule for FT2021-2
After the meeting, the schedule was updated through the discussion between Chair and the Secretariat.
* One 1-1.5 hour meeting to confirm schedule: March 16
* Deadline for submission of proposals: April 2
* Two 2-hour meetings to review new proposals: April 20-21
* Two 2-hour meetings to conclude the proposals: May 18-19
* Deadline for validation (if not completed by the meeting above): June 18
* One additional meeting to finalize remaining issues if necessary: June 22

# Agenda
1. Opening and approval of agenda
1. Status report on the development of updated DAYCLI sequence 
1. Conclusion of remaining issues for FT2021-1 and summary
1. Editorial changes submitted to FT2021-1
1. Discussion on Github status management
1. Tentative schedule for FT2021-2
1. AOB

## Status report on the development of updated DAYCLI sequence ([Issue 51](https://github.com/wmo-im/BUFR4/issues/51))

## Conclusion of remaining issues for FT2021-1 and summary
The team will review and conclude the following issues of GRIB2.

|     No.    |     GRIB2       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 53    |     New Product Definition Templates to generalize the percentiles (100-quantiles) forecast Templates to any q-quantiles  |     https://github.com/wmo-im/GRIB2/issues/53    |     Sébastien                 |  in validation, samples are provided   |
|     2.     |     Issue 6    |     Composite local time in GRIB message                                                       |     https://github.com/wmo-im/GRIB2/issues/6    |         Sébastien          |   in validation, samples  are provided  | 

* C.f. 7.3 Testing with relevant applications: For changes that have an impact on automated processing systems, the extent of the testing required before validation should be decided by the designated committee on a case-by-case basis, depending on the nature of the change. Changes involving a relatively high risk and/or impact on the systems should be tested by the use of at least two independently developed tool sets and two independent centres. In that case, results should be made available to the designated committee with a view to verifying the technical specifications. 

For summary, following issues were concluded as validated at the previous meeting in December and they will be submitted for the approval process, if there are no further discussion.
### [GRIB2](https://github.com/wmo-im/GRIB2/projects/2)
Consolidated branch: https://github.com/wmo-im/GRIB2/tree/FT-21-1-validation

|     No.    |     GRIB2       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 54    |     Add potential evapotranspiration rate in Code Table 4.2, product discipline 2, category 0                                           |     https://github.com/wmo-im/GRIB2/issues/54    |     Sébastien                 |     validated                                                                 |
|     2.     |     Issue 56    |     Add "first guess" and "difference between First guess and Analysis"                                            |     https://github.com/wmo-im/GRIB2/issues/56    |     Sébastien                 |     validated                                                             |
|     3.     |     Issue 57    |     Add new parameters for ocean modelling in Code table 4.2 Discipline 10a                                                                       |     https://github.com/wmo-im/GRIB2/issues/57    |     Sébastien    |     validated                                                           |
|     4.     |     Issue 58    |     Add new temperatures in Code table 4.2                                                         |     https://github.com/wmo-im/GRIB2/issues/58    |     Sébastien                 |     validated  |
|     5.     |     Issue 59    |     Add new entries in Code Table 4.2, product discipline 0, category 1 (moisture)                                                       |     https://github.com/wmo-im/GRIB2/issues/59    |     Sibylle              |     validated   |                                                                           
|     6.     |     Issue 32    |     Ocean Wave Table 4.2 additions                                                       |     https://github.com/wmo-im/GRIB2/issues/32    |     Tom              |     validated   |  

### [BUFR4](https://github.com/wmo-im/BUFR4/projects/2)
https://github.com/wmo-im/BUFR4/tree/FT21-1-validation
|     No.    |     BUFR4       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 21    |     Revision of E-Profile Sequences  |     https://github.com/wmo-im/BUFR4/issues/21    |     Richard                 |  validated, Jitsuko will update E-Profile team  |
|     2.     |     Issue 17    |     Table D sequence for reporting trajectory profile data from marine animal tags  |     https://github.com/wmo-im/BUFR4/issues/17    |     David        |  validated, pre-operational status under discussion  |
|     3.     |     Issue 18    |     New Sequence and descriptors for GNSS Slant Total Delay BUFR  |     https://github.com/wmo-im/BUFR4/issues/18    |     Sibylle        |  validated  |

### [Common Code Tables](https://github.com/wmo-im/CCT/projects/1)
Consolidated branch: https://github.com/wmo-im/CCT/tree/FT21-1-validation

|     No.    |     CCT       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 22    |     Maupuia is misspelled in Table C-12  |     https://github.com/wmo-im/CCT/issues/22    |     Anna                 |  validated   |
|     2.     |     Issue 24    |     Additions to Common Code Table C-3 Instrument make and type for water temperature profile measurements  |     https://github.com/wmo-im/CCT/issues/24    |    David                 |  validated   |
|     3.     |     Issue 26    |     Add new entry to Common Code Table C-5 to identify HY-2C satellite of China  |     https://github.com/wmo-im/CCT/issues/26    |    Fang                 |  validated   |

## Editorial changes submitted to FT2021-1
* The Secretariat will present editorial changes that were identified by the copyeditor during the publication process and will be submitted to FT2021-1 for approval as editorial changes. 
  * https://github.com/wmo-im/CCT/issues/40 / https://github.com/wmo-im/CCT/compare/issue40
  * https://github.com/wmo-im/GRIB2/issues/65 / https://github.com/wmo-im/GRIB2/compare/issue65
  * https://github.com/wmo-im/BUFR4/issues/58 / https://github.com/wmo-im/BUFR4/compare/issue58
* This procedure will keep consistency between contents of the official Manual (PDF version) and tables on Github.

## Discussion on Github status management
### Proposal for Managing Status for BUFR, GRIB and CCT
* The Secretariat will present [the proposal](https://wmoomm-my.sharepoint.com/:w:/g/personal/amilan_wmo_int/ESSNINra1G9GqpAX3jmASD4BaX1zZKIeT_Z8MoNl8QNVxw?e=4KZriF) for managing status relying on Github workflow and for managing Github branch.
* The team will discuss
  * the Secretariat proposal.
  * the possibility of removal of the "status" column of the tables, especially if we can discontinue to keep the "experimental" flag for 16 GRIB2 templates that were added without validation.
  * the use of "pre-operational" status and how to handle this status on Github.

## Tentative schedule for FT2021-2
 * The team will review the proposed tentative schedule for FT2021-2.

## AOB

# List of participants
|No.   |  Name |  Agency | Jan. 28 |
|---|---|---|---|
| 1 | Jitsuko HASEGAWA  |  JMA | Y | 
| 2 | Enrico FUCILE  | WMO Secretariat  | Y | 
| 3 | Abderrazak LEMKHENTER| Météo Maroc  | N | 
| 4 | Fang ZHAO | CMA  | Y |
| 5 | Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  | Y |
| 6 | Tom KRALIDIS |  Environment and Climate Change Canada | Y |
| 7 | Jeffrey ATOR  | NOAA  | Y |
| 8 | Sibylle KREBBER  |  DWD | Y |
| 9 | Richard WEEDON  | Met office  | N |
| 10 | Sébastien VILLAUME |  ECMWF | Y |
| 11 | Marijana CREPULJA  | ECMWF  | Y |
| 12 | Simon Stuart ELLIOTT   |  EUMETSAT | Y |
| 13 | Daniel LEE   |  EUMETSAT | N |
| 14 | Marian MAJAN   | HMEI | Y |
| 15 | David Berry | NOC  | Y |
| 16 | B. L. CHOY | HKO  | N |
| 17 | Denis STUBER | France, ET-DRC  | Y |
| 18 | Christina Lief | USA, ET-DRC  | N |
| 19 | Anna MILAN  | WMO Secretariat  | Y |
| 20 | Xiaoxia CHEN  | WMO Secretariat  | N |
| 21 | Mathieu Belbeoch | OceanOPs | Y |
| 22 | Rodica Nitu | WMO Secretariat | Y |
