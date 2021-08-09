# Overview
## Refresh table OBSERVATION_FACT_GIS
```sql
CREATE TABLE [dbo].[OBSERVATION_FACT_GIS](
             [ENCOUNTER_NUM] [int] NOT NULL,
             [PATIENT_NUM] [int] NOT NULL,
             [CONCEPT_CD] [varchar](50) NOT NULL,
             [PROVIDER_ID] [varchar](50) NOT NULL,
             [START_DATE] [datetime] NOT NULL,
             [MODIFIER_CD] [varchar](100) NOT NULL,
             [INSTANCE_NUM] [int] NOT NULL,
             [VALTYPE_CD] [varchar](50) NULL,
             [TVAL_CHAR] [varchar](255) NULL,
             [NVAL_NUM] [decimal](18, 5) NULL,
             [VALUEFLAG_CD] [varchar](50) NULL,
             [QUANTITY_NUM] [decimal](18, 5) NULL,
             [UNITS_CD] [varchar](50) NULL,
             [END_DATE] [datetime] NULL,
             [LOCATION_CD] [varchar](50) NULL,
             [OBSERVATION_BLOB] [varchar](max) NULL,
             [CONFIDENCE_NUM] [decimal](18, 5) NULL,
             [UPDATE_DATE] [datetime] NULL,
             [DOWNLOAD_DATE] [datetime] NULL,
             [IMPORT_DATE] [datetime] NULL,
             [SOURCESYSTEM_CD] [varchar](50) NULL,
             [UPLOAD_ID] [int] NULL,
             [TEXT_SEARCH_INDEX] [int] IDENTITY(1000000000, 1) NOT NULL,
             [OBSV_DESC] [varchar](1000) NULL,
             [OBSV_SOURCE_VALUE] [varchar](200) NULL,
             [OBSV_SOURCE_VALUE_DESC] [varchar](1000) NULL,
             [OBSV_TYPE_CD] [varchar](50) NULL,
             [OBSV_TYPE_DESC] [varchar](1000) NULL,
             [OBSV_TYPE_SOURCE_VALUE] [varchar](200) NULL,
             [MODIFIER_SOURCE_VALUE] [varchar](50) NULL,
             [SOURCE_VOCABULARY] [varchar](50) NULL,
             [VOCABULARY_ID] [varchar](50) NULL,
             [DOMAIN_ID] [varchar](50) NULL) 
          ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

ALTER TABLE [dbo].[OBSERVATION_FACT_GIS] 
ADD DEFAULT ('@') FOR [MODIFIER_CD]
GO

ALTER TABLE [dbo].[OBSERVATION_FACT_GIS] 
ADD DEFAULT ((1)) FOR [INSTANCE_NUM]
GO
```

### Steps
* Truncate target table
* Prepare batch list
* Get batch list for Process
* Process batch (Source – OMOP - OBSERVATION_FACT_GIS)

```sql
SELECT  
--distinct 
EL.ENCOUNTER_NUM, PL.PATIENT_NUM, OBS.OBSERVATION_Source_CONCEPT_ID, OBS_CODE.concept_code AS CONCEPT_CD, '@' AS PROVIDER_ID, 
OBS.observation_datetime AS START_DATE, '@' AS MODIFIER_CD, 1 AS INSTANCE_NUM, 
  CASE 
      WHEN (OBS_CODE.concept_code NOT IN ('SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) AND (OBS.value_as_number IS NOT NULL) THEN 'N' 
      ELSE 'T' 
   END AS VALTYPE_CD, 
  CASE 
      WHEN (OBS_CODE.concept_code IN ('SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) AND (OBS.value_as_number = 1) THEN 'Y'
      WHEN (OBS_CODE.concept_code IN ('SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) AND (OBS.value_as_number = 0) THEN 'N'
      WHEN (OBS_CODE.concept_code NOT IN ('SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) AND (OBS.value_as_number IS NOT NULL) THEN 'E' 
      ELSE OBS.value_as_string
   END AS TVAL_CHAR, 
  CASE
      WHEN (OBS_CODE.concept_code IN ('SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) THEN NULL
      ELSE OBS.value_as_number 
   END AS NVAL_NUM, 
NULL AS VALUEFLAG_CD, NULL AS QUANTITY_NUM, OBS.unit_source_value AS UNITS_CD, OBS.observation_end_datetime  AS END_DATE, '@' AS LOCATION_CD, 
CAST('<Data><ObservationSourceValue>' + ISNULL(OBS_CODE.concept_code, '') + '</ObservationSourceValue><UnitSourceValue>' + ISNULL(OBS.unit_source_value, '') + '</UnitSourceValue><RangeHigh>' + ISNULL(OBS.range_high_source_value, '') + '</RangeHigh><RangeLow>' + ISNULL(OBS.range_low_source_value , '') + '</RangeLow></Data>' AS VARCHAR(MAX)) AS OBSERVATION_BLOB,  NULL AS CONFIDENCE_NUM, OBS.src_system_date AS UPDATE_DATE, OBS.LOAD_DATE DOWNLOAD_DATE,  
GETDATE() AS IMPORT_DATE, 'GIS' AS SOURCESYSTEM_CD, NULL AS UPLOAD_ID, OBS_CODE.CONCEPT_NAME AS OBSV_DESC, OBS.OBSERVATION_SOURCE_VALUE AS OBSV_SOURCE_VALUE, OBS.OBSERVATION_SOURCE_VALUE_DESC AS OBSV_SOURCE_VALUE_DESC, OBS_TYPE.CONCEPT_CODE AS OBSV_TYPE_CD, OBS_TYPE.CONCEPT_NAME AS OBSV_TYPE_DESC, OBS.OBSERVATION_TYPE_SOURCE_VALUE AS OBSV_TYPE_SOURCE_VALUE, NULL AS MODIFIER_SOURCE_VALUE, OBS.OBSERVATION_SOURCE_VOCABULARY AS SOURCE_VOCABULARY, OBS.VOCABULARY_ID AS VOCABULARY_ID, OBS.DOMAIN_ID AS DOMAIN_ID 
      FROM Keck_Upgraded_OMOP_v5.dbo.Observation_GIS OBS 
INNER JOIN Keck_i2b2Master.dbo.ENCOUNTER_LOOKUP EL 
        ON EL.ENCOUNTER_SOURCE_VALUE = OBS.VISIT_OCCURRENCE_SOURCE_VALUE 
INNER JOIN Keck_i2b2Master.dbo.PATIENT_LOOKUP PL 
        ON PL.PATIENT_SOURCE_VALUE = OBS.PERSON_SOURCE_VALUE  
LEFT JOIN Keck_Upgraded_OMOP_v5.dbo.CONCEPT OBS_CODE 
        ON OBS.OBSERVATION_Source_CONCEPT_ID = OBS_CODE.CONCEPT_ID 
LEFT JOIN Keck_Upgraded_OMOP_v5.dbo.CONCEPT OBS_TYPE 
        ON OBS.OBSERVATION_TYPE_CONCEPT_ID = OBS_TYPE.CONCEPT_ID 
     WHERE OBSERVATION_Source_CONCEPT_ID = ?
```

## Create i2b2 project views including Observation_Fact view that include GIS data
```sql
CREATE VIEW [ACT].[V_OBSERVATION_FACT_GIS] AS 
     SELECT * 
       FROM Keck_i2b2Master..OBSERVATION_FACT_GIS
GO
```

