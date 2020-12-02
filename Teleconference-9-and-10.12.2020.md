# Task Team on Table Driven Code Forms (TT-TDCF)

## Teleconference 9-10.12.2020

# Agenda
1. Opening and schedule
1. Review of GRIB proposals
1. Review of BUFR proposals
1. Review of Common Code Tables proposals
1. Review of Issues related to amendment process and publication of Manuals
1. Next teleconference
1. AOB

The team will review the following issues.
## [GRIB2](https://github.com/wmo-im/GRIB2/projects/1)

|     No.    |     GRIB2       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 53    |     New Product Definition Templates to generalize the percentiles (100-quantiles) forecast Templates to any q-quantiles  |     https://github.com/wmo-im/GRIB2/issues/53    |     Sébastien                 |  in validation, branch will be created   |
|     2.     |     Issue 54    |     Add potential evapotranspiration rate in Code Table 4.2, product discipline 2, category 0                                           |     https://github.com/wmo-im/GRIB2/issues/54    |     Sébastien                 |     in validation, branch will be created                                                                 |
|     3.     |     Issue 56    |     Add "first guess" and "difference between First guess and Analysis"                                            |     https://github.com/wmo-im/GRIB2/issues/56    |     Sébastien                 |     in validation, discuss with DWD about the sign of difference (adding two entries is also an option) and the meaning of "initialized analysis," branch will be created when ready                                                                |
|     4.     |     Issue 57    |     Add new parameters for ocean modelling in Code table 4.2 Discipline 10a                                                                       |     https://github.com/wmo-im/GRIB2/issues/57    |     Sébastien    |     in validation, branch will be created, entry numbers should be shifted down by 2 in Code table 4.2 Discipline 10, category 4                                                              |
|     5.     |     Issue 58    |     Add new temperatures in Code table 4.2                                                         |     https://github.com/wmo-im/GRIB2/issues/58    |     Sébastien                 |     in validation, branch will be created  |
|     6.     |     Issue 59    |     Add new entries in Code Table 4.2, product discipline 0, category 1 (moisture)                                                       |     https://github.com/wmo-im/GRIB2/issues/59    |     Sibylle              |     in validation, discuss with ECMWF about the definition of "cloud ice precipitation," branch will be created   |                                                                           
|     7.     |     Issue 32    |     Ocean Wave Table 4.2 additions                                                       |     https://github.com/wmo-im/GRIB2/issues/32    |     Tom              |     in validation, branch will be created   |  
|     8.     |     Issue 6    |     Composite local time in GRIB message                                                       |     https://github.com/wmo-im/GRIB2/issues/6    |         Sébastien          |    proposal will be submitted, will try to make it to FT2021-1   | 

## [BUFR4](https://github.com/wmo-im/BUFR4/projects/1)

|     No.    |     BUFR4       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 21    |     Revision of E-Profile Sequences  |     https://github.com/wmo-im/BUFR4/issues/21    |     Richard                 |  in validation, branch created and updated, Marijana will confirm the validation result  |
|     2.     |     Issue 16    |     New Table D sequence for reporting observations from ocean gliders  |     https://github.com/wmo-im/BUFR4/issues/16    |     David        |  in validation, samples provided, Marijana and Marian will support validation  |
|     3.     |     Issue 17    |     Table D sequence for reporting trajectory profile data from marine animal tags  |     https://github.com/wmo-im/BUFR4/issues/17    |     David        |  validation completed, will be in FT2021-1, seek pre-operational status  |
|     4.     |     Issue 18    |     New Sequence and descriptors for GNSS Slant Total Delay BUFR  |     https://github.com/wmo-im/BUFR4/issues/18    |     Sibylle        |  in validation, samples provided, Jeff, Marijana and Sergio will support validation  |
|     5.     |     Issue 5    |     Additional bio-geochemical sequences for data from Argo profiling floats  |     https://github.com/wmo-im/BUFR4/issues/5    |     David        |  in validation, samples required |
|     6.     |     Issue 51    |     BUFR sequence for DAYCLI  |     https://github.com/wmo-im/BUFR4/issues/51    |     Denis (ET-DRC)                 |  target FT2021-2, discussion summarized below   |
|     7.     |     Issue 50    |     WIGOS Station Identifier  |     https://github.com/wmo-im/BUFR4/issues/50    |     Jitsuko                 |  target INFCOM (Part III), discussion summarized below   |

### BUFR sequence for DAYCLI ([Issue 51](https://github.com/wmo-im/BUFR4/issues/51))
* Update from ET-DRC

### WIGOS Station Identifier ([Issue 50](https://github.com/wmo-im/BUFR4/issues/50))
* Update from Chair and the Secretariat
* Decision on what the team will submit to INFCOM in February

## [Common Code Tables](https://github.com/wmo-im/CCT/projects/1)

|     No.    |     CCT       |     Issue                                                                                                          |     Link                                           |     Assignee                  |     Status                                                                     |
|------------|-----------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------|
|     1.     |     Issue 22    |     Maupuia is misspelled in Table C-12  |     https://github.com/wmo-im/CCT/issues/22    |     Anna                 |  in validation, branch will be created   |
|     2.     |     Issue 24    |     Additions to Common Code Table C-3 Instrument make and type for water temperature profile measurements  |     https://github.com/wmo-im/CCT/issues/24    |    David                 |  in validation, branch will be created   |
|     3.     |     Issue 26    |     Add new entry to Common Code Table C-5 to identify HY-2C satellite of China  |     https://github.com/wmo-im/CCT/issues/26    |    Fang                 |  in validation, branch will be created   |

## Issues related to publication of Manuals
### Review of the change in procedure to manage tables on Github through amendment process
* The team will review the process using a "validation branch" and modify/discontinue as necessary; the team needs to pay attention to the cases where validation takes long time and does not go to the next Fast Track. 
* See wiki page on [WIS-IM Workflow](https://github.com/wmo-im/wmo-im.github.io/wiki/Repository-Workflow-Guidance)

### [Validate machine-readable legacy format](https://github.com/wmo-im/BUFR4/issues/23)
### [Discontinue the use of pre-operational status](https://github.com/wmo-im/GRIB2/issues/xx)
### [use of GRIB and BUFR registers in codes.wmo.int](https://github.com/wmo-im/CCT/issues/23)
* Updates since last meeting

# List of participants
|No.   |  Name |  Agency | Dec. 9 | Dec. 10 |
|---|---|---|---|---|
| 1 | Jitsuko HASEGAWA  |  JMA |  |  |
| 2 | Enrico FUCILE  | WMO Secretariat  |  |  |
| 3 |   Abderrazak LEMKHENTER| Météo Maroc  |  |  |
| 4 |  Fang ZHAO | CMA  |  |  |
| 5 |   Sergio Henrique Soares FERREIRA | National Institute for Space Research, Brazil  |  |  |
| 6 |  Tom KRALIDIS |  Environment and Climate Change Canada |  |  |
| 7 | Jeffrey ATOR  | NOAA  |  |  |
| 8 | Sibylle KREBBER  |  DWD |  |  |
| 9 | Richard WEEDON  | Met office  |  |  |
| 10 |  Sébastien VILLAUME |  ECMWF |  |  |
| 11 | Marijana CREPULJA  | ECMWF  |  |  |
| 12 | Simon Stuart ELLIOTT   |  EUMETSAT |  |  |
| 13 | Marian MAJAN   | HMEI |  |  |
| 14 | David Berry | NOC  |  |  |
| 15 | B. L. CHOY | HKO  |  |  |
| 16 | Denis STUBER | France, ET-DRC  |  |  |
| 17 | Anna MILAN  | WMO Secretariat  |  |  |
| 18 | Xiaoxia CHEN  | WMO Secretariat  |  |  |
