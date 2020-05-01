# Agenda
1. Short communication regarding GitHub
1. Review of GRIB proposals.
1. Review of BUFR proposals.
1. Review of Common Code Tables proposals.
1. Next teleconference.
1. AOBS

# Summary
The team reviewed the following issues.
## [GRIB2](https://github.com/wmo-im/GRIB2/projects/1)
### Submitted
1. [Composite local time in GRIB message](https://github.com/wmo-im/GRIB2/issues/6)
Introduction by Sebastien explaining that the purpose is to initiate the discussion and to seek consensus on proceeding and agreement that there is interest for it. Opinion of the team is that it is worth exploring. This is going to In progress.
1. [New type of Level: departure level of a most unstable parcel of air](https://github.com/wmo-im/GRIB2/issues/16)
Introduction by Sebastien. There are several comments and there is interest for the proposed new level. In validation. 
1. [GRIB2 template 4.82 in v25.0.0](https://github.com/wmo-im/GRIB2/issues/14)
Agreed the proposal by Jeff Ator as reported in the issue. Using the status column in the tables to communicate that the template is “recommended to use ... instead”. We should also try to communicate this to the users. We should do the same for other templates in similar situations. It is going to "in validation".
1. [GRIB2 code/flag tables in v25.0.0](https://github.com/wmo-im/GRIB2/issues/13)
Just an editorial change going in review.
1. [incorrect units of "Potential evaporation rate" in Code Table 4.2](https://github.com/wmo-im/GRIB2/issues/15)
Similar as #14 . Possible conflict of 122 with another proposal. Go to "in validation".
1. [clarify 4.2 Direction of Combined Wind Waves and Swell](https://github.com/wmo-im/GRIB2/issues/22)
Agreement on the proposed change and this is going to "in validation".
1. [New GRIB table entry for describing probability](https://github.com/wmo-im/GRIB2/issues/26)
Consider this to be validated. No need to produced samples. It is using a known template with an extra entry in the table already used. Going to "in validation" to finalise the proposal.
1. [New GRIB2 Code Table 4.2 entries for the physical atmospheric properties of seeing and sky transparency](https://github.com/wmo-im/GRIB2/issues/25)
The proposal is approved for validation. There are notes describing the parameters. For the moment they will be reported as notes, but in the future, we are going to include the description. Action on Secretariat to analyse the possibility of adding a description column. "In validation" only to check that the codes are available.
1. [New parameters in Code Table 4.2 for Fire weather Forecasting](https://github.com/wmo-im/GRIB2/issues/27)
Approved for validation. Descriptions are proposed. It is desirable that parameters are described, but there is also the conflicting need to avoid to have too much information in the pdf files. The second parameter proposed is also expressing the valid range for the variable that is not optional information, but a mandatory description needed to properly encode and decode the parameter. 
1. [convective rain and snow specific water content in Code Table 4.2](https://github.com/wmo-im/GRIB2/issues/24)
Parameter names accepted as proposed. "In validation". No need to provide samples, need to check the code numbers.
1. [New entries in Code Table 4.238](https://github.com/wmo-im/GRIB2/issues/28)
Approved the proposal deleting the notes. "In validation" without samples.
### In progress
12. [A product definition template for statistics over an ensemble](https://github.com/wmo-im/GRIB2/issues/11)
### In validation
13. [Representing gnomonic grids](https://github.com/wmo-im/GRIB2/issues/10)
1. [New Table 4.2 entries proposed by Canada](https://github.com/wmo-im/GRIB2/issues/17)
1. [New GRIB2 code Table 4.2 entries requested by Norway](https://github.com/wmo-im/GRIB2/issues/20)
## [BUFR4](https://github.com/wmo-im/BUFR4/projects/1)
### Submitted
1. [Add perturbed forecast in table 0-01-092](https://github.com/wmo-im/BUFR4/issues/3)
Proposal approved for validation without any change. No need for samples.
1. [New BUFR sequence for tropical cyclone tracks](https://github.com/wmo-im/BUFR4/issues/4)
Proposal approved for validation. A table D descriptor has to be allocated to the sequence. The sequence will go in validation. ECMWF will start distributing the product with the explicit sequence and in parallel, a validation of the sequence with a table D descriptor will proceed with the aim to validate by end of the year.
1. [Table D sequence for reporting trajectory profile data from marine animal tags](https://github.com/wmo-im/BUFR4/issues/17)
Presented by David Berry. Accepted for validation. Some more work is needed with the community. Sample data and validation is expected.
1. [New Table D sequence for reporting observations from ocean gliders](https://github.com/wmo-im/BUFR4/issues/16)
Introduced by David Berry. Accepted for validation. Samples to be provided.
1. [New table B descriptor for a sensor identifier](https://github.com/wmo-im/BUFR4/issues/19)
The team discussed the possible use of “platform transmitter id number”, but the consensus was that a new table B element is a better solution. Approved for validation as proposed.
1. [New Sequence and descriptors for GNSS Slant Total Delay BUFR](https://github.com/wmo-im/BUFR4/issues/18)
1. [new entries in BUFR flag table 0-33-066](https://github.com/wmo-im/BUFR4/issues/7)
1. [New BUFR Table B and D descriptors for scatterometer data](https://github.com/wmo-im/BUFR4/issues/20)
1. [Proposal for new BUFR table entries for Sentinel-6 Michael Freilich](https://github.com/wmo-im/BUFR4/issues/15)
1. [Table D sequence for reporting scatterometer data from CFOSAT](https://github.com/wmo-im/BUFR4/issues/12)
1. [New BUFR sequences for encoding IKFS2 products](https://github.com/wmo-im/BUFR4/issues/10)
1. [Correct clerical error in BUFR Table B entry 0-40-063](https://github.com/wmo-im/BUFR4/issues/9)
### In validation
13. [Additional bio-geochemical sequences for data from Argo profiling floats](https://github.com/wmo-im/BUFR4/issues/5)
1. [Table D sequence for reporting marine observations from unmanned surface vehicles](https://github.com/wmo-im/BUFR4/issues/8)
## [Common Code Tables](https://github.com/wmo-im/CCT/projects/1)
### Submitted
1. [Add 3 new entries to C-2 for radiosondes of China](https://github.com/wmo-im/CCT/issues/11)
1. [Add a new entry to Common Code Tables C-11 to identify IAP](https://github.com/wmo-im/CCT/issues/7)
1. [New sub-category for TC tracks from deterministic](https://github.com/wmo-im/CCT/issues/4)
1. [new CCT C-1/11, C-5 and C-8 entries for commercial providers of radio occultation data](https://github.com/wmo-im/CCT/issues/10)
1. [Amendment to Common Code table C-3 by Japan](https://github.com/wmo-im/CCT/issues/6)
1. [New sub-category for Mode-S in C-13](https://github.com/wmo-im/CCT/issues/9)
1. [Proposal for new entries in Common Code Tables C5 and C8](https://github.com/wmo-im/BUFR4/issues/11)
1. [Proposal for new entry in Common Code Tables C5](https://github.com/wmo-im/CCT/issues/8)
1. [add new chemical species, aerosols and pollen in Common Code Table 14](https://github.com/wmo-im/CCT/issues/12)

The team decided to review the following issues during the next teleconference on 7 May 2020. New milestones have been created for FT-2021-1 and FT-2021-2. Assignees of the issues are requested to choose the aimed milestone consistently with the expectations for the resolution of the issue and its level of maturity.

## [GRIB2](https://github.com/wmo-im/GRIB2/projects/1)
### In progress
1. [A product definition template for statistics over an ensemble](https://github.com/wmo-im/GRIB2/issues/11)
### In validation
2. [Representing gnomonic grids](https://github.com/wmo-im/GRIB2/issues/10)
1. [New Table 4.2 entries proposed by Canada](https://github.com/wmo-im/GRIB2/issues/17)
1. [New GRIB2 code Table 4.2 entries requested by Norway](https://github.com/wmo-im/GRIB2/issues/20)

## [BUFR4](https://github.com/wmo-im/BUFR4/projects/1)
### Submitted
1. [New Sequence and descriptors for GNSS Slant Total Delay BUFR](https://github.com/wmo-im/BUFR4/issues/18)
1. [new entries in BUFR flag table 0-33-066](https://github.com/wmo-im/BUFR4/issues/7)
1. [New BUFR Table B and D descriptors for scatterometer data](https://github.com/wmo-im/BUFR4/issues/20)
1. [Proposal for new BUFR table entries for Sentinel-6 Michael Freilich](https://github.com/wmo-im/BUFR4/issues/15)
1. [Table D sequence for reporting scatterometer data from CFOSAT](https://github.com/wmo-im/BUFR4/issues/12)
1. [New BUFR sequences for encoding IKFS2 products](https://github.com/wmo-im/BUFR4/issues/10)
1. [Correct clerical error in BUFR Table B entry 0-40-063](https://github.com/wmo-im/BUFR4/issues/9)
### In validation
8. [Additional bio-geochemical sequences for data from Argo profiling floats](https://github.com/wmo-im/BUFR4/issues/5)
1. [Table D sequence for reporting marine observations from unmanned surface vehicles](https://github.com/wmo-im/BUFR4/issues/8)

## [Common Code Tables](https://github.com/wmo-im/CCT/projects/1)
### Submitted
1. [Add 3 new entries to C-2 for radiosondes of China](https://github.com/wmo-im/CCT/issues/11)
1. [Add a new entry to Common Code Tables C-11 to identify IAP](https://github.com/wmo-im/CCT/issues/7)
1. [New sub-category for TC tracks from deterministic](https://github.com/wmo-im/CCT/issues/4)
1. [new CCT C-1/11, C-5 and C-8 entries for commercial providers of radio occultation data](https://github.com/wmo-im/CCT/issues/10)
1. [Amendment to Common Code table C-3 by Japan](https://github.com/wmo-im/CCT/issues/6)
1. [New sub-category for Mode-S in C-13](https://github.com/wmo-im/CCT/issues/9)
1. [Proposal for new entries in Common Code Tables C5 and C8](https://github.com/wmo-im/BUFR4/issues/11)
1. [Proposal for new entry in Common Code Tables C5](https://github.com/wmo-im/CCT/issues/8)
1. [add new chemical species, aerosols and pollen in Common Code Table 14](https://github.com/wmo-im/CCT/issues/12)