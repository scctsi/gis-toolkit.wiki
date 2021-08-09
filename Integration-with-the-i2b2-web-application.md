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
```