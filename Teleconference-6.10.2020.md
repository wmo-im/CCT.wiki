# Task Team on Table Driven Code Forms (TT-TDCF)
## Teleconference 6.10.2020

# Agenda
1.  New BUFR sequence for daily CLIMAT
2.  Way forward of GRIB/BUFR tables on [codes.wmo.int](http://codes.wmo.int)
3.  Update of E-PROFILE sequences
4.  Regulation for reporting WIGOS Station Identifier (WSI)
5.  Proposed schedule for FT2021-1

# Actions
1. ET-DRC experts will provide the first draft of the new BUFR sequence (start from the existing sequence 3 07 074 and add new elements as required through the review of the trial phase). [BUFR4 issue 51](https://github.com/wmo-im/BUFR4/issues/51) (Denis Stuber by 27-10-2020)
1. Provide some more information about the potential use of codes.wmo.int by OGC and in particular WCS. [CCT issue 23](https://github.com/wmo-im/CCT/issues/23) (Tom Kralidis, Marian Majan)
1. Study codes.wmo.int logs to provide information on the users of the codes registry [CCT issue 23](https://github.com/wmo-im/CCT/issues/23) (Richard Weedon, Mark Hedley)
1. Provide a draft for the use of WSI in the Manual on Codes starting from the circular letter sent in 2017 [BUFR4 issue 50](https://github.com/wmo-im/BUFR4/issues/50) Enrico Fucile, Simon Elliott, Jistuko Hasegawa + all others to comment)
1. Provide the proposals for FT2021-1 by **27 October** (everyone)
1. Make a branch for [BUFR4 issue 21](https://github.com/wmo-im/BUFR4/issues/21)
1. Test machine-readable formats for FT2020-2. Enrico and Anna to contact some members of the team before publication. [validate machine-readable formats](https://github.com/wmo-im/CCT/issues/20) 

# Summary of discussion

## DAYCLI
* Dr. Denis Suber introduced the requirement for a new BUFR sequence based on the review of the trial phase of DAYCLI, in which 20 Members showed interest in participation.
* ET-DRC experts will provide the first draft of the new BUFR sequence (start from the existing sequence 3 07 074 and add new elements as required through the review of the trial phase).
* Team members are invited to give feedback to the proposal; contribution of members whose country participates in the trial phase is especially welcome.
* Discussion is at: https://github.com/wmo-im/BUFR4/issues/51

## GRIB2/BUFR4 tables on code registry (codes.wmo.int)
* Chair provided the situation of outdated GRIB2/BUFR4 tables on code registry without official status of WMO, including the fact that IWXXM is making reference to a number of tables, some of them are BUFR Tables defined for BUFR versions of METAR/SPECI and TAF and a potential solution would be to move these entries/tables to No.306 Vol. I.3 and codes.wmo.int/49-2 to be maintained by TT-AvData to resolve dependencies.
* The Secretariat updated the team about the agreement between the WMO Secretariat and UK Met Office over the code registry and indicated that there were no option to delete anything on the registry but the Team could decide to freeze GRIB2/BUFR4 tables saying that they are no longer part of WMO's official resource if it is appropriate; to note, there is no table version control in the code registry.
* The first step is to find other use cases of GRIB2/BUFR4 tables on codes.wmo.int.
* Marian and Tom are requested to give some more information about potential use by WCS.
* Team members are invited to inform if they identify any other use cases.
* Richard is requested to update the status of code registry.

## E-PROFILE BUFR sequences
* Chair provided updates on the development of E-PROFILE BUFR sequences; new Table B descriptors and entries of existing code tables are part of FT2020-2, and the new sequences remain for FT2021-1.
* The Secretariat is requested to create a new branch to finalize the validation process.
* Upon completion of validation, the team will conclude on this issue for inclusion in FT2021-1, separately from other issues.
* Discussion is at: https://github.com/wmo-im/BUFR4/issues/21

## WIGOS Station Identifier
* Chair provided the analysis of the issue of WSI, including the provisions of the Technical Regulations (WMO-No. 49) and the Manual on WIGOS (WMO-No. 1060).
* This is a multi-faceted issue but at this moment the team focuses on how to report WSI in BUFR/CREX.
* The action is to include elements of [the existing guidelines](https://wmoomm.sharepoint.com/sites/wmocpdb/eve_activityarea/Forms/AllItems.aspx?id=%2Fsites%2Fwmocpdb%2Feve%5Factivityarea%2FWMO%20Codes%2FWIGOS%5FID%2F2017%2D10%2D30%2DOBS%2DWIS%2DDRMM%2DDRC%2DWIGOS%2DID%5Fen%2Epdf&parent=%2Fsites%2Fwmocpdb%2Feve%5Factivityarea%2FWMO%20Codes%2FWIGOS%5FID&p=true&originalPath=aHR0cHM6Ly93bW9vbW0uc2hhcmVwb2ludC5jb20vOmI6L3Mvd21vY3BkYi9FWm0ybDh2YWRRWktsaW05amZFb1pqSUJtdjctbTR6VjFHek1td3RFNE5zcF9RP3J0aW1lPXlESEU1YzVwMkVn) in the appropriate parts of Volume I.2 of MoC.
* Team members (Simon and Jitsuko volunteered but also others!) are invited to post ideas how to do in the Github issue at: https://github.com/wmo-im/BUFR4/issues/50

## FT2021-1 schedule
* Provide the proposals by **27 October**
* Teleconference **3 & 4 November** (*) to decide which proposals can make it to FT-2021-1.
* Teleconference **8 & 9 December** (*) to finalise proposals for FT-2021-1
* Send to National Focal Points beginning of January 2021, with the deadline of the beginning of March 2021
* Operational in May 2021
* (*) Two 2-hour teleconference sessions (12-14 UTC) are scheduled for each time but are shortened if possible.

# Actions
1. ET-DRC experts will provide the first draft of the new BUFR sequence (start from the existing sequence 3 07 074 and add new elements as required through the review of the trial phase). (Denis Stuber by 27-10-2020)
1. Provide some more information about the potential use of codes.wmo.int by OGC and in particular WCS. (Tom, Marian)
1. Study codes.wmo.int logs to provide information on the users of the codes registry (Richard, Mark Hedley)
1. Provide a draft for the use of WSI in the Manual on Codes starting from the circular letter sent in 2017 (Enrico, Simon, Jistuko + all others to comment)
1. Provide the proposals for FT2021-1 by **27 October** (everyone)

# List of participants
|No.   |  Name |  Member/Organization |
|---|---|---|
| 1 | Jitsuko HASEGAWA  |  Japan |
| 2 | Enrico FUCILE  | WMO Secretariat  |
| 3 |   Abderrazak LEMKHENTER| Morocco  |
| 4 |  Fang ZHAO | China  |
| 5 |   Sergio Henrique Soares FERREIRA | Brazil  |
| 6 |  Tom KRALIDIS | Canada |
| 7 | Jeffrey ATOR  | USA  |
| 8 | Sibylle KREBBER  |  Germany |
| 9 | Richard WEEDON  | UK  |
| 10 |  Sébastien VILLAUME |  ECMWF |
| 11 | Marijana CREPULJA  | ECMWF  |
| 12 | Simon Stuart ELLIOTT   |  EUMETSAT |
| 13 | Marian MAJAN   | HMEI |
| 14 | Denis STUBER | France, ET-DRC  |
| 15 | Christina  LIEF | USA, ET-DRC |
| 16 | Anna MILAN  | WMO Secretariat  |
| 17 | Xiaoxia CHEN  | WMO Secretariat  |
| 18 | Peer HECHLER  | WMO Secretariat  |