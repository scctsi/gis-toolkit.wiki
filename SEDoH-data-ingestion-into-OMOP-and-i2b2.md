# SEDoH data ingestion into OMOP and i2b2

I)	Data preparation 
a. Combine SEDoH Data, Patient address data, and SEDoH concept table  
•	GIS_Measurement_V2   (SEDoH Data)
•	GIS_Contacts (Patient address data)
•	GIS_Measurement_Concept_V2 (SEDoH entity - concept)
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







I.	Details for Data preparation
Table Details:
_GET RID: Database name -  [CommunityVitalSigns]_

## View that contains hashed patient IDs and Address IDs. Can be exported for use with the GIS Toolkit (Python) 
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

## Concept table joined with enhanced data elements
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

Process details: (in SSIS package – PKG_GIS_Preparation)
1.	Truncate  GIS_Measurement
2.	Drop Index 
3.	Fix source data (if needed)   
4.	Get GIS_Measurement (from GIS_Measurement_V2 and GIS_Contact)
SELECT 
       m.[P_ID]
      ,m.[Address_ID]
      ,[GEOLOCATION]
      ,[SPATIAL_GEOID]
      ,[ENTITY]
      ,[NUMERIC]
      ,[ATTRIBUTE_VALUE]
  ,[PROVIDER]
      ,[ERROR]
      ,[OUTPUT_DATE]
  ,c.[period_start_date]
      ,c.[period_end_date]
  ,c.LOAD_DATE
  FROM [CommunityVitalSigns].[dbo].[GIS_Measurement_V2] m 
  INNER JOIN [CommunityVitalSigns].[GIS].[GIS_Contacts] c on c.p_id= m.p_id and c.address_id = m.Address_ID
  WHERE  m.[P_ID] IS NOT NULL and 
         m.[Address_ID] IS NOT NULL and
 m.[NUMERIC] <> -99 and
 m.[NUMERIC] <> -9999 

5.	Create Index
6.	Merge in GIS Concept
update [CommunityVitalSigns].[dbo].[GIS_Measurement] 
set [MEASUREMENT_TYPE] =  c.[MEASURE_TYPE],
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
inner join [CommunityVitalSigns].[dbo].[GIS_MeasurementConcept_V2] c 
on c.entity = m.entity and c.attribute_value = m.attribute_value and c.[PROVIDER] = m.[PROVIDER]
7.	Delete out of date range records  
delete from  [CommunityVitalSigns].[dbo].[GIS_Measurement] where (period_start_date > ENTITY_RELEASE_END_DATE )  or (period_end_date <  ENTITY_RELEASE_START_DATE)   
8.	Calculate Start and End Date (merge in address period) 
--address after release end date -- should be already deleted in previous step
update  [CommunityVitalSigns].[dbo].[GIS_Measurement]
set START_DATE = NULL,  END_DATE = NULL
from [CommunityVitalSigns].[dbo].[GIS_Measurement]  where period_start_date > ENTITY_RELEASE_END_DATE
 
--address before release start date -- should be already deleted in previous step
update  [CommunityVitalSigns].[dbo].[GIS_Measurement]
set START_DATE = NULL,  END_DATE = NULL
from [CommunityVitalSigns].[dbo].[GIS_Measurement]  where period_end_date < ENTITY_RELEASE_START_DATE 
 
--address start before release start date
update  [CommunityVitalSigns].[dbo].[GIS_Measurement]
set START_DATE = ENTITY_RELEASE_START_DATE
from [CommunityVitalSigns].[dbo].[GIS_Measurement]  where period_start_date <= ENTITY_RELEASE_START_DATE
 
--address start after release start date
update  [CommunityVitalSigns].[dbo].[GIS_Measurement]
set START_DATE = period_start_date
from [CommunityVitalSigns].[dbo].[GIS_Measurement]  where period_start_date > ENTITY_RELEASE_START_DATE
 
-- address end before release end date
update  [CommunityVitalSigns].[dbo].[GIS_Measurement]
set END_DATE = period_end_date
from [CommunityVitalSigns].[dbo].[GIS_Measurement]  where period_end_date <= ENTITY_RELEASE_END_DATE
 
--address end after release end date
update  [CommunityVitalSigns].[dbo].[GIS_Measurement]
set END_DATE = ENTITY_RELEASE_END_DATE
from [CommunityVitalSigns].[dbo].[GIS_Measurement]  where period_end_date > ENTITY_RELEASE_END_DATE

NOTE: End of load  
II) Details of Data integrate into OMOP common data model
a.	Create local OMOP concept for all entity
•	New records in vocabulary table  
vocabulary_name	vocabulary_reference	vocabulary_version	vocabulary_concept_id	vocabulary_id
GIS-SDoH-ACS	CTSI CRI GIS Vocabulary	2016	2,000,000,023	GIS-SDoH-ACS
GIS-SDoH-CalEPA_CES	CTSI CRI GIS Vocabulary	2013	2,000,000,024	GIS-SDoH-CalEPA_CES
GIS-SDoH-CDC	CTSI CRI GIS Vocabulary	2014	2,000,000,025	GIS-SDoH-CDC
GIS-SDoH-Esri-BA	CTSI CRI GIS Vocabulary	2017	2,000,000,026	GIS-SDoH-Esri-BA
GIS-ENVX-SCEHSC	CTSI CRI GIS Vocabulary	1998-2013	2,000,000,027	GIS-ENVX-SCEHSC
GIS-SDoH-USDA	CTSI CRI GIS Vocabulary	2013	2,000,000,028	GIS-SDoH-USDA
•	New records in Concept table for Vocabulary
Concept_Id	Concept Name	domain_id	vocabulary_id	Concept_Class_Id	Concept_code
2,000,000,023  	GIS-SDoH-ACS	Metadata	vocabulary	vocabulary	GIS-SDoH-ACS
2,000,000,024	GIS-SDoH-CalEPA_CES	Metadata	vocabulary	vocabulary	GIS-SDoH-CalEPA_CES
2,000,000,025	GIS-SDoH-CDC	Metadata	vocabulary	vocabulary	GIS-SDoH-CDC
2,000,000,026	GIS-SDoH-Esri-BA	Metadata	vocabulary	vocabulary	GISt-SDoH-Esri-BA
2,000,000,027	GIS-ENVX-SCEHSC	Metadata	vocabulary	vocabulary	GIS_ENVX_SCEHSC
2,000,000,028	GIS-SDoH-USDA	Metadata	vocabulary	vocabulary	GIS-SDoH-USDA
•	New records in Concept table for Meas Type 
Concept_Id	Concept Name	domain_id	vocabulary_id	Concept_Class_Id	Concept_code
2,000,000,029	GIS Survey	Type Concept	Meas Type	Meas Type	GIS Survey
2,000,000,030	GIS ENV	Type Concept	Meas Type	Meas Type	GIS ENV
•	New records in Concept table for Visit 
Concept_Id	Concept Name	domain_id	vocabulary_id	Concept_Class_Id	Concept_code
2,000,000,031	GIS Visit	Visit	Visit	Visit	GIS Visit
b.	How to match Patient flagged by local patient id  
To get:  pm.person_source_value  (Cerner personId)
              pm.person_id (OMOP person_id)
By select and join from the following three tables:
FROM CommunityVitalSigns.dbo.GIS_Measurement m 
       join Keck_PHI..phi_person p on m.P_ID = p.hash_master_id 
       join Keck_Upgraded_OMOP_v5..person_mapping pm on pm.person_source_value = p.master_id
c.	Create pseudo visit record in OMOP Visit_occurrence table
Pseudo visit - 
cast(x.person_id as varchar(50))  + '|' +  
  cast ( x.address_id as varchar(50) ) + '|' +  
  x.PROVIDER + '|' +  
  convert(varchar(50),x.START_DATE, 112)  as visit_occurrence_source_value,  

Source:
select   
  cast(x.person_id as varchar(50))  + '|' +  
  cast ( x.address_id as varchar(50) ) + '|' +  
  x.PROVIDER + '|' +  
  convert(varchar(50),x.START_DATE, 112) as visit_occurrence_source_value, 
  x.person_id, 
  x.person_source_value as person_source_value, 
  (select concept_id from Keck_Upgraded_OMOP_v5..concept where concept_name = 'GIS VIsit' and vocabulary_id = 'visit') as visit_concept_id,
  'GIS Visit' as visit_source_value, 
  (select concept_id from Keck_Upgraded_OMOP_v5..concept where concept_name = 'GIS VIsit' and vocabulary_id = 'visit') as visit_source_concept_id, 
  x.START_DATE as visit_start_date, 
  x.END_DATE  as visit_end_date, 
  0 as visit_type_concept_id ,
  spatial_geoid as care_site_source_value
FROM (select pm.person_source_value ,
       pm.person_id, address_id, spatial_geoid, provider, m.START_DATE , m.END_DATE 
       FROM CommunityVitalSigns.dbo.GIS_Measurement m 
       join Keck_PHI..phi_person p on m.P_ID = p.hash_master_id 
       join Keck_Upgraded_OMOP_v5..person_mapping pm on pm.person_source_value = p.master_id 
      where P_ID is not null and P_Id <> '' and pm.person_id is not null and 
          m.START_DATE is not null and m.START_DATE <> ''  
      group by pm.person_source_value, pm.person_id, address_id, m.spatial_geoid, m.provider,  m.START_DATE , m.END_DATE 
              ) x   
Destination: 
Visit_occurrence table 
CREATE TABLE [dbo].[visit_occurrence](
[visit_occurrence_id] [int] IDENTITY(1,1) NOT NULL,
[visit_occurrence_source_value] [varchar](50) NULL,
[person_id] [int] NOT NULL,
[person_source_value] [varchar](50) NULL,
[visit_concept_id] [int] NOT NULL,
[visit_source_value] [varchar](50) NULL,
[visit_source_concept_id] [int] NULL,
[visit_start_date] [date] NOT NULL,
[visit_start_datetime] [datetime2](7) NULL,
[visit_end_date] [date] NOT NULL,
[visit_end_datetime] [datetime2](7) NULL,
[visit_type_concept_id] [int] NOT NULL,
[visit_type_source_value] [varchar](50) NULL,
[visit_type_source_concept_id] [int] NULL,
[provider_id] [int] NULL,
[provider_source_value] [varchar](50) NULL,
[care_site_id] [int] NULL,
[care_site_source_value] [varchar](50) NULL,
[admitting_concept_id] [int] NULL,
[admitting_source_concept_id] [int] NULL,
[admitting_source_value] [varchar](50) NULL,
[admitting_source_source_concept_id] [int] NULL,
[discharge_to_concept_id] [int] NULL,
[discharge_to_source_value] [varchar](50) NULL,
[discharge_to_source_concept_id] [int] NULL,
[preceding_visit_occurrence_id] [int] NULL,
[reason_for_visit] [varchar](2000) NULL,
[Row_Status_CD] [varchar](1) NULL,
[Row_Status_Desc] [varchar](50) NULL,
[Src_System_Date] [datetime] NULL,
[Load_Cycle_ID] [int] NULL,
[Load_Date] [datetime] NULL,
[Load_User_ID] [varchar](50) NULL,
[med_service_source_value] [varchar](50) NULL,
CONSTRAINT [xpk_visit_occurrence] PRIMARY KEY NONCLUSTERED 
(
[visit_occurrence_id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
Audit:
Update Audit table 
d.	Create OMOP observation table
1.	Truncate observation_gis 
2.	Drop Index
3.	Get entity (for processing by batches 
select entity FROM CommunityVitalSigns.dbo.GIS_Measurement where entity is not null and entity <> '' group by entity

4.	Loop through batches
•	source	
select 
pm.person_id as [person_id], 
pm.person_source_value as [person_source_value], 
entity+'|' + ATTRIBUTE_VALUE as [observation_source_value], 
stc.target_concept_id as [observation_concept_id], 
c.concept_name as [observation_source_value_desc], 
c.concept_id as [observation_source_concept_id], 
cast (m.start_date as date) as [observation_date],
m.start_date as  [observation_datetime],
(select concept_id from Keck_Upgraded_OMOP_v5..concept where concept_name = 'GIS Survey' and vocabulary_id = 'Meas Type') as  [observation_type_concept_id], 
(select concept_id from Keck_Upgraded_OMOP_v5..concept where concept_name = 'GIS Survey' and vocabulary_id = 'Meas Type') as [observation_type_source_concept_id], 
'GIS Survey' as [observation_type_source_value], 
NUMERIC as value_as_number, 
stc.target_vocabulary_id as [vocabulary_id] ,  
stc.target_domain_id as [domain_id], 
Numeric_Type as [unit_source_value],       
-1 as [visit_occurrence_id], -- will update later 
cast(pm.person_id as varchar(50))  + '|' +  
cast (address_id as varchar(50) ) + '|' +  
PROVIDER + '|' +  
convert(varchar(50),START_DATE, 112) as visit_occurrence_source_value ,
cast (m.end_date as date) as [observation_end_date],
m.end_date as  [observation_end_datetime]
FROM CommunityVitalSigns.dbo.GIS_Measurement m 
join Keck_PHI..phi_person p on m.P_ID = p.hash_master_id 
join Keck_Upgraded_OMOP_v5..person_mapping pm on pm.person_source_value = p.master_id  
join Keck_Upgraded_OMOP_v5..concept c on  c.concept_name = entity+'|' + ATTRIBUTE_VALUE  
                   and c.vocabulary_id = 'GIS-' + measurement_type + '-' + case when [provider] = 'Esri Business Analyst' then 'Esri-BA' 
                                  else provider  end 
join Keck_Upgraded_OMOP_v5..source_to_concept_map stc on stc.source_concept_id = c.concept_id 
where  entity = ?
•	Destination 
Observation_gis (a separate observation table)

•	Update Audit table 
5.	Create Index
6.	Update visit_occurrence_id
update observation_Gis  
set visit_occurrence_id = v.visit_occurrence_id
from observation_gis o  
join visit_occurrence v on v.visit_occurrence_source_value = o.visit_occurrence_source_value

III) Details of Data Integrate into i2b2 Master database
a.	Refresh table OBSERVATION_FACT_GIS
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
[TEXT_SEARCH_INDEX] [int] IDENTITY(1000000000,1) NOT NULL,
[OBSV_DESC] [varchar](1000) NULL,
[OBSV_SOURCE_VALUE] [varchar](200) NULL,
[OBSV_SOURCE_VALUE_DESC] [varchar](1000) NULL,
[OBSV_TYPE_CD] [varchar](50) NULL,
[OBSV_TYPE_DESC] [varchar](1000) NULL,
[OBSV_TYPE_SOURCE_VALUE] [varchar](200) NULL,
[MODIFIER_SOURCE_VALUE] [varchar](50) NULL,
[SOURCE_VOCABULARY] [varchar](50) NULL,
[VOCABULARY_ID] [varchar](50) NULL,
[DOMAIN_ID] [varchar](50) NULL
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
 
ALTER TABLE [dbo].[OBSERVATION_FACT_GIS] ADD  DEFAULT ('@') FOR [MODIFIER_CD]
GO
 
ALTER TABLE [dbo].[OBSERVATION_FACT_GIS] ADD  DEFAULT ((1)) FOR [INSTANCE_NUM]
GO
Steps -
truncate target table
prepare batch list
Get batch list for Process
Process batch:
Source – OMOP - OBSERVATION_FACT_GIS
SELECT  
--distinct 
EL.ENCOUNTER_NUM, 
PL.PATIENT_NUM, 
OBS.OBSERVATION_Source_CONCEPT_ID,
OBS_CODE.concept_code AS CONCEPT_CD,  
'@' AS PROVIDER_ID, 
OBS.observation_datetime AS START_DATE, 
'@' AS MODIFIER_CD,  
1 AS INSTANCE_NUM, 
CASE 
WHEN (OBS_CODE.concept_code not in ( 'SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty') ) AND (OBS.value_as_number IS NOT NULL) THEN 'N' 
ELSE 'T' 
END AS VALTYPE_CD, 
CASE 
WHEN (OBS_CODE.concept_code in ( 'SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) AND (OBS.value_as_number = 1) THEN 'Y'
WHEN (OBS_CODE.concept_code in ( 'SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) AND (OBS.value_as_number = 0) THEN 'N'
WHEN (OBS_CODE.concept_code not in ( 'SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) AND (OBS.value_as_number IS NOT NULL) THEN 'E' 
ELSE OBS.value_as_string  
END AS TVAL_CHAR, 
CASE
WHEN (OBS_CODE.concept_code in ( 'SEDoH:LowFoodAccessTract', 'SEDoH:SB535DisadvCmnty')) THEN NULL
ELSE OBS.value_as_number 
END AS NVAL_NUM, 
NULL AS VALUEFLAG_CD,  
NULL AS QUANTITY_NUM, 
OBS.unit_source_value AS UNITS_CD, 
OBS.observation_end_datetime  AS END_DATE, 
'@' AS LOCATION_CD, 
CAST('<Data>  
    <ObservationSourceValue>' + isnull(OBS_CODE.concept_code, '') + '</ObservationSourceValue>  
<UnitSourceValue>' + isnull(OBS.unit_source_value, '') + '</UnitSourceValue> 
<RangeHigh>' + isnull(OBS.range_high_source_value, '') + '</RangeHigh> 
    <RangeLow>' + isnull(OBS.range_low_source_value , '') + '</RangeLow>  
</Data>' AS VARCHAR(MAX)) 
AS OBSERVATION_BLOB,  
NULL AS CONFIDENCE_NUM, 
OBS.src_system_date AS UPDATE_DATE, 
OBS.LOAD_DATE DOWNLOAD_DATE, 
GETDATE() AS IMPORT_DATE,  
'GIS' AS SOURCESYSTEM_CD,  
NULL AS UPLOAD_ID ,
OBS_CODE.CONCEPT_NAME AS OBSV_DESC,
OBS.OBSERVATION_SOURCE_VALUE AS OBSV_SOURCE_VALUE, 
OBS.OBSERVATION_SOURCE_VALUE_DESC AS OBSV_SOURCE_VALUE_DESC, 
OBS_TYPE.CONCEPT_CODE AS OBSV_TYPE_CD,
OBS_TYPE.CONCEPT_NAME AS OBSV_TYPE_DESC, 
OBS.OBSERVATION_TYPE_SOURCE_VALUE AS OBSV_TYPE_SOURCE_VALUE,
NULL AS MODIFIER_SOURCE_VALUE, 
OBS.OBSERVATION_SOURCE_VOCABULARY AS SOURCE_VOCABULARY,
OBS.VOCABULARY_ID AS VOCABULARY_ID, 
OBS.DOMAIN_ID AS DOMAIN_ID 
FROM Keck_Upgraded_OMOP_v5.dbo.Observation_GIS OBS 
INNER JOIN Keck_i2b2Master.dbo.ENCOUNTER_LOOKUP EL ON EL.ENCOUNTER_SOURCE_VALUE = OBS.VISIT_OCCURRENCE_SOURCE_VALUE 
INNER JOIN Keck_i2b2Master.dbo.PATIENT_LOOKUP PL ON PL.PATIENT_SOURCE_VALUE = OBS.PERSON_SOURCE_VALUE  
LEFT JOIN Keck_Upgraded_OMOP_v5.dbo.CONCEPT OBS_CODE ON OBS.OBSERVATION_Source_CONCEPT_ID = OBS_CODE.CONCEPT_ID 
LEFT JOIN Keck_Upgraded_OMOP_v5.dbo.CONCEPT OBS_TYPE ON OBS.OBSERVATION_TYPE_CONCEPT_ID = OBS_TYPE.CONCEPT_ID 
where OBSERVATION_Source_CONCEPT_ID = ?
Target – keck_i2b2master.dbo.[OBSERVATION_FACT_GIS]

b.	 Create i2b2 project views including Observation_Fact view that include GIS data
create view [ACT].[V_OBSERVATION_FACT_GIS] as 
select * from Keck_i2b2Master..OBSERVATION_FACT_GIS
GO



