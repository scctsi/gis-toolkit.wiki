# Overview

_The OMOP CDM uses the concept of a visit, which is a patient's encounter with a health care system. SEDoH variables are variables that measure the "exposure" of a patient (or other entity with an address) to a social or environmental condition over a certain period of time. 

In order to map SEDoH variables to an OMOP visit: 
1. We created pseudo-visits with a duration = the intersection of a patient's stay at a particular address and the time period for which a SEDoH variable was released. 
2. We created custom concepts (using the support provided by OMOP) for each SEDoH variable_

1. Combine 
   * SEDoH data (GIS_Measurement_V2; Schema described below)
   * Patient address data (GIS_Contacts; Schema described below)
   * SEDoH concept table (GIS_Measurement_Concept_V2; Schema described below)
2. Calculate a 

b. Calculate start and end date
Each observation record contains: SEDoH data, Patient address GEO coding, Entity concepts, and patient stay date range start data and end data.
Patients stay date range is the intersection of entity date range and patient address period range, which are from the following dates   
•	Entity_Release_start_date
•	Entity_Release_end_date
•	period_start_date
•	period_end_date
c.  Create target table GIS_measurement   table	
II)	Data integrate into OMOP common data model   
a.	Create local OMOP concept for all entity
•	Vocabulary table
•	Concept table 
b.	Matching Patient flagged by local patient id
c.	Create pseudo visit record in OMOP Visit_occurrence table 
d.	Create OMOP observation table    and refresh it going forward
III)	Data Integrate into i2b2 Master data base
a.	Refresh table OBSERVATION_FACT_GIS 
b.	Create i2b2 project views including Observation_Fact view that include GIS data







# Step 3.	Details for data preparation
Table Details:
_GET RID: Database name -  [CommunityVitalSigns]_

## Database table that contains enhanced data along with patient IDs and Address IDs.
```sql
CREATE TABLE [dbo].[GIS_Measurement_V2] (
             [P_ID]            [varchar](200)   NULL,
             [ADDRESS_ID]      [int]            NOT NULL,
             [GEOLOCATION]     [int]            NULL,
             [SPATIAL_GEOID]   [varchar](50)    NULL,
             [ENTITY]          [varchar](50)    NULL,
             [ATTRIBUTE_VALUE] [varchar](50)    NULL,
             [NUMERIC]         [decimal](10, 2) NULL,
             [ERROR]           [decimal](10, 2) NULL,
             [PROVIDER]        [varchar](50)    NULL,
             [OUTPUT_DATE]     [varchar](50)    NULL 
) ON [PRIMARY]
```

## Database table that contains GIS measurement concept Concept table 
```sql 
CREATE TABLE [dbo].[GIS_MeasurementConcept] (
             [MEASURE_TYPE]              [varchar](50)    NULL,
             [TERMINOLOGY]               [varchar](50)    NULL,
             [TERMINOLOGY_VERSION]       [decimal](10, 2) NULL,
             [TERMINOLOGY_CODE_ID]       [varchar](50)    NULL,
             [ENTITY]                    [varchar](50)    NULL,
             [ATTRIBUTE_VALUE]           [varchar](50)    NULL,
             [RAW_ATTRIBUTE_DESC]        [varchar](50)    NULL,
             [NUMERIC_TYPE]              [varchar](50)    NULL,
             [ERROR_TYPE]                [varchar](50)    NULL,
             [ENTITY_RELEASE_YEAR]       [int]            NULL,
             [ENTITY_RELEASE_START_DATE] [datetime]       NULL,
             [ENTITY_RELEASE_END_DATE]   [datetime]       NULL,
             [PROVIDER]                  [varchar](50)    NULL,
             [DATE_OUTPUT]               [varchar](50)    NULL
) ON [PRIMARY]
```

GIS_Contacts is a view from our PHI table – it contains address information
## Table merged with Patient IDs and Address IDs and concepts 
```sql
CREATE TABLE [dbo].[GIS_Measurement] (
             [P_ID]                      [varchar](200)      NULL,
             [Address_ID]                [int]               NOT NULL,
             [START_DATE]                [datetime]          NULL,
             [END_DATE]                  [datetime]          NULL,
             [LOAD_DATE]                 [datetime]          NULL,
             [GEOLOCATION]               [int]               NULL,
             [SPATIAL_GEOID]             [varchar](50)       NULL,
             [MEASUREMENT_TYPE]          [varchar](50)       NULL,
             [TERMINOLOGY]               [varchar](50)       NULL,
             [TERMINOLOGY_VERSION]       [decimal](10, 2)    NULL,
             [TERMINOLOGY_CODE_ID]       [varchar](50)       NULL,
             [ENTITY]                    [varchar](50)       NULL,
             [ATTRIBUTE_VALUE]           [varchar](50)       NULL,
             [RAW_ATTRIBUTE_DESC]        [varchar](50)       NULL,
             [NUMERIC]                   [decimal](10, 2)    NULL,
             [NUMERIC_TYPE]              [varchar](50)       NULL,
             [ERROR]                     [decimal](10, 2)    NULL,
             [ERROR_TYPE]                [varchar](50)       NULL,
             [ENTITY_RELEASE_YEAR]       [int]               NULL,
             [ENTITY_RELEASE_START_DATE] [datetime]          NULL,
             [ENTITY_RELEASE_END_DATE]   [datetime]          NULL,
             [PROVIDER]                  [varchar](50)       NULL,
             [OUTPUT_DATE]               [varchar](50)       NULL,
             [PERIOD_START_DATE]         [datetime]          NULL,
             [PERIOD_END_DATE]           [datetime]          NULL,
             [SEQUENCE_ID]               [int] IDENTITY(0,1) NOT NULL
) ON [PRIMARY]
```