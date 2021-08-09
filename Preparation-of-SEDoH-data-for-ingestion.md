# Overview
The OMOP CDM uses the concept of a visit, which is a patient's encounter with a health care system. SEDoH variables are variables that measure the "exposure" of a patient (or other entity with an address) to a social or environmental condition over a certain period of time. 

In order to map SEDoH variables to an OMOP visit: 
1. We created pseudo-visits with a duration = the intersection of a patient's stay at a particular address and the time period for which a SEDoH variable was released. 
2. We created custom concepts (using the support provided by OMOP) for each SEDoH variable.

# Data preparation
1. Combine
   * SEDoH data (**GIS_Measurement_V2**; Schema described below)
   * Patient address data (**GIS_Contacts**; Schema described below)
   * SEDoH concept table (**GIS_Measurement_Concept_V2**; Schema described below)
2. Calculate a pseudo-visit start and end date
The pseudo-visit start and end date is the intersection of the following dates
   * Entity_Release_start_date
   * Entity_Release_end_date
   * period_start_date
   * period_end_date
3. Create/update target table **GIS_measurement**

# Schemas 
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

## Database table that contains GIS measurement concepts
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

NOTE: GIS_Contacts is a view from our PHI table – it contains address information

## Table containing SEDoH values, Patient IDs and Address IDs, and SEDoH concepts 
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

# Detailed process
1. Truncate GIS_Measurement
2. Drop Index 
3. Get GIS_Measurement (from GIS_Measurement_V2 and GIS_Contact)
```sql
    SELECT m.[P_ID],
           m.[Address_ID],
           [GEOLOCATION],
           [SPATIAL_GEOID],
           [ENTITY],
           [NUMERIC],
           [ATTRIBUTE_VALUE],
           [PROVIDER],
           [ERROR],
           [OUTPUT_DATE],
           c.[period_start_date],
           c.[period_end_date],
           c.LOAD_DATE
      FROM [CommunityVitalSigns].[dbo].[GIS_Measurement_V2] m 
INNER JOIN [CommunityVitalSigns].[GIS].[GIS_Contacts] c 
        ON c.p_id= m.p_id 
       AND c.address_id = m.Address_ID
     WHERE m.[P_ID] IS NOT NULL 
       AND m.[Address_ID] IS NOT NULL 
       AND m.[NUMERIC] <> -99
       AND m.[NUMERIC] <> -9999 
```
4. Create Index
5. Merge in GIS Concept
```sql
    UPDATE [CommunityVitalSigns].[dbo].[GIS_Measurement]
       SET [MEASUREMENT_TYPE] = c.[MEASURE_TYPE],
           [TERMINOLOGY] = c.[TERMINOLOGY],
           [TERMINOLOGY_VERSION] = c.[TERMINOLOGY_VERSION],
           [TERMINOLOGY_CODE_ID] =  c.[TERMINOLOGY_CODE_ID],
           [ATTRIBUTE_VALUE] =  c.[ATTRIBUTE_VALUE],
           [RAW_ATTRIBUTE_DESC] =  c.[RAW_ATTRIBUTE_DESC],
           [NUMERIC_TYPE] = c.[NUMERIC_TYPE],
           [ERROR_TYPE] = c.ERROR_TYPE,
           [ENTITY_RELEASE_YEAR] = c.[ENTITY_RELEASE_YEAR],
           [ENTITY_RELEASE_START_DATE] = c.[ENTITY_RELEASE_START_DATE],
           [ENTITY_RELEASE_END_DATE] =  c.[ENTITY_RELEASE_END_DATE],
           [PROVIDER] = c.[PROVIDER],
           [OUTPUT_DATE] = c.[DATE_OUTPUT]
      FROM [CommunityVitalSigns].[dbo].[GIS_Measurement] m
INNER JOIN [CommunityVitalSigns].[dbo].[GIS_MeasurementConcept_V2] c
        ON c.entity = m.entity
       AND c.attribute_value = m.attribute_value
       AND c.[PROVIDER] = m.[PROVIDER]
```
6. Delete out of date range records
```sql
DELETE FROM [CommunityVitalSigns].[dbo].[GIS_Measurement]
      WHERE (period_start_date > ENTITY_RELEASE_END_DATE)
         OR (period_end_date < ENTITY_RELEASE_START_DATE)
```
7. Calculate pseudo-visit start and end date (merge in address period) 
```sql
--address after release end date -- should be already deleted in previous step
UPDATE [CommunityVitalSigns].[dbo].[GIS_Measurement]
   SET START_DATE = NULL, END_DATE = NULL
  FROM [CommunityVitalSigns].[dbo].[GIS_Measurement]
 WHERE period_start_date > ENTITY_RELEASE_END_DATE

--address before release start date -- should be already deleted in previous step
UPDATE [CommunityVitalSigns].[dbo].[GIS_Measurement]
   SET START_DATE = NULL, END_DATE = NULL
  FROM [CommunityVitalSigns].[dbo].[GIS_Measurement]  
 WHERE period_end_date < ENTITY_RELEASE_START_DATE

--address start before release start date
UPDATE [CommunityVitalSigns].[dbo].[GIS_Measurement]
   SET START_DATE = ENTITY_RELEASE_START_DATE
  FROM [CommunityVitalSigns].[dbo].[GIS_Measurement]  
 WHERE period_start_date <= ENTITY_RELEASE_START_DATE
 
--address start after release start date
UPDATE [CommunityVitalSigns].[dbo].[GIS_Measurement]
   SET START_DATE = period_start_date
  FROM [CommunityVitalSigns].[dbo].[GIS_Measurement]
 WHERE period_start_date > ENTITY_RELEASE_START_DATE
 
-- address end before release end date
UPDATE [CommunityVitalSigns].[dbo].[GIS_Measurement]
   SET END_DATE = period_end_date
  FROM [CommunityVitalSigns].[dbo].[GIS_Measurement]  
 WHERE period_end_date <= ENTITY_RELEASE_END_DATE
 
--address end after release end date
UPDATE [CommunityVitalSigns].[dbo].[GIS_Measurement]
   SET END_DATE = ENTITY_RELEASE_END_DATE
  FROM [CommunityVitalSigns].[dbo].[GIS_Measurement]  
 WHERE period_end_date > ENTITY_RELEASE_END_DATE
```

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
