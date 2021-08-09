# Overview
1. Create a local OMOP concept for all entities in the vocabulary table and the concept table
2. Match patient IDs to local patient IDs
3. Create pseudo visit records in visit_occurrence table 
4. Create OMOP observation table and refresh it going forward

# Intial setup of the OMOP CDM (Creating local OMOP concepts for all entities)

## New records in vocabulary table
| vocabulary\_name     | vocabulary\_reference   | vocabulary\_version | vocabulary\_concept\_id | vocabulary\_id       |
| ---                  | ---                     | ---                 | ---                     | ---                  |
| GIS-SDoH-ACS         | CTSI CRI GIS Vocabulary | 2016                | 2,000,000,023           | GIS-SDoH-ACS         |
| GIS-SDoH-CalEPA\_CES | CTSI CRI GIS Vocabulary | 2013                | 2,000,000,024           | GIS-SDoH-CalEPA\_CES |
| GIS-SDoH-CDC         | CTSI CRI GIS Vocabulary | 2014                | 2,000,000,025           | GIS-SDoH-CDC         |
| GIS-SDoH-Esri-BA     | CTSI CRI GIS Vocabulary | 2017                | 2,000,000,026           | GIS-SDoH-Esri-BA     |
| GIS-ENVX-SCEHSC      | CTSI CRI GIS Vocabulary | 1998-2013           | 2,000,000,027           | GIS-ENVX-SCEHSC      |
| GIS-SDoH-USDA        | CTSI CRI GIS Vocabulary | 2013                | 2,000,000,028           | GIS-SDoH-USDA        |

## New records in concept table
### 1. For Vocabulary
| Concept\_Id   | Concept Name         | domain\_id | vocabulary\_id | Concept\_Class\_Id | Concept\_code        |
| ---           | ---                  | ---        | ---            | ---                | ---                  |
| 2,000,000,023 | GIS-SDoH-ACS         | Metadata   | vocabulary     | vocabulary         | GIS-SDoH-ACS         |
| 2,000,000,024 | GIS-SDoH-CalEPA\_CES | Metadata   | vocabulary     | vocabulary         | GIS-SDoH-CalEPA\_CES |
| 2,000,000,025 | GIS-SDoH-CDC         | Metadata   | vocabulary     | vocabulary         | GIS-SDoH-CDC         |
| 2,000,000,026 | GIS-SDoH-Esri-BA     | Metadata   | vocabulary     | vocabulary         | GISt-SDoH-Esri-BA    |
| 2,000,000,027 | GIS-ENVX-SCEHSC      | Metadata   | vocabulary     | vocabulary         | GIS\_ENVX\_SCEHSC    |
| 2,000,000,028 | GIS-SDoH-USDA        | Metadata   | vocabulary     | vocabulary         | GIS-SDoH-USDA        |

### 2. For Meas Type
| Concept\_Id   | Concept Name | domain\_id   | vocabulary\_id | Concept\_Class\_Id | Concept\_code |
| ---           | ---          | ---          | ---            | ---                | ---           |
| 2,000,000,029 | GIS Survey   | Type Concept | Meas Type      | Meas Type          | GIS Survey    |
| 2,000,000,030 | GIS ENV      | Type Concept | Meas Type      | Meas Type          | GIS ENV       |

### 3. For Visit
| Concept\_Id   | Concept Name | domain\_id | vocabulary\_id | Concept\_Class\_Id | Concept\_code |
| ---           | ---          | ---        | ---            | ---                | ---           |
| 2,000,000,031 | GIS Visit    | Visit      | Visit          | Visit              | GIS Visit     |

### 4. For GIS measurements

| concept\_id | concept\_name                                    | domain\_id  | vocabulary\_id       | concept\_class\_id | concept\_code    |
| ---         | ---                                              | ---         | ---                  | ---       | ---                       |
| 2000000100  | SOCIAL\_VULNERABILITY|INDEX                      | Measurement | GIS-SDoH-CDC         | Meas Type | SEDoH:SVI                 |
| 2000000101  | INEQUALITY|GINI\_INDEX                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:Gini                |
| 2000000102  | OLDAGE\_DEPENDENCY|RATIO                         | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:OldAgeDR            |
| 2000000103  | OZONE|MEAN PPM                                   | Measurement | GIS-SDoH-CalEPA\_CES | Meas Type | SEDoH:O3                  |
| 2000000104  | PM2.5|MEAN µg/m³                                 | Measurement | GIS-SDoH-CalEPA\_CES | Meas Type | SEDoH:PM2.5               |
| 2000000105  | WATER\_CONTAMINANTS|INDEX                        | Measurement | GIS-SDoH-CalEPA\_CES | Meas Type | SEDoH:DWQI                |
| 2000000106  | ALCOHOL\_ACCESS|RATIO                            | Measurement | GIS-SDoH-Esri-BA     | Meas Type | SEDoH:LiqStrDen           |
| 2000000107  | FOOD\_ACCESS|LOWACCESS\_POPULATION               | Measurement | GIS-SDoH-USDA        | Meas Type | SEDoH:PctLowFoodAccess    |
| 2000000108  | FOOD\_ACCESS|LOWACCESS\_TRACT                    | Measurement | GIS-SDoH-USDA        | Meas Type | SEDoH:LowFoodAccessTract  |
| 2000000109  | HOUSING\_MEDIANAGE|YEAR\_BUILT                   | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:HsngMedianYear      |
| 2000000110  | HOUSING\_LACKINTERNET|PROPORTION                 | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHsngNoInternet   |
| 2000000111  | POP\_DENSITY|POP\_SQKM                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PopDen              | 
| 2000000112  | HISPANIC|N                                       | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctNonHispanic      |
| 2000000113  | HISPANIC|Y                                       | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHispanic         |
| 2000000114  | RACE|1                                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctAIAN             |
| 2000000115  | RACE|2                                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctAsian            |
| 2000000116  | RACE|3                                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctBlack            |
| 2000000117  | RACE|4                                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctNHOPI            |
| 2000000118  | RACE|5                                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctWhite            |
| 2000000119  | RACE|6                                           | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctMultRace         |
| 2000000120  | RACE|OT                                          | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctOtherRace        |
| 2000000121  | INCOME\_100FPL|PROPORTION                        | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctIncBelow100FPL   |
| 2000000122  | INCOME\_200FPL|PROPORTION                        | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctIncBelow200FPL   |
| 2000000123  | EDUCATION|PCT\_withDegree                        | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctBachelors        |
| 2000000124  | INCOME|AMOUNT\_USD                               | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:MedIncome           |
| 2000000125  | UNEMPLOYMENT|PROPORTION                          | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:UnempRate           |
| 2000000126  | OZONE|MEAN PPB                                   | Measurement | GIS-ENVX-SCEHSC      | Meas Type | SEDoH:KeckO3              |
| 2000000127  | NO2|MEAN PPB                                     | Measurement | GIS-ENVX-SCEHSC      | Meas Type | SEDoH:KeckNO2             |
| 2000000128  | PM10|MEAN µg/m³                                  | Measurement | GIS-ENVX-SCEHSC      | Meas Type | SEDoH:KeckPM10            |
| 2000000129  | PM2.5|MEAN µg/m³                                 | Measurement | GIS-ENVX-SCEHSC      | Meas Type | SEDoH:KeckPM2.5           |
| 2000000130  | ASTHMA\_ER\_VISITS|RATIO                         | Measurement | GIS-SDoH-CalEPA\_CES | Meas Type | SEDoH:AsthmaERFreq        |
| 2000000131  | CHILD\_DEPENDENCY|RATIO                          | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:ChildDR             |
| 2000000132  | EDUCATION|PCT\_HSGrad                            | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHSGrads          |
| 2000000133  | FOOD\_SNAP|PROPORTION                            | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctSNAP             |
| 2000000134  | LTD\_ENGLISH|PROPORTION                          | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctLmtdEnglish      |
| 2000000135  | SB535\_DISADVANTAGED|SB535\_DISADVANTAGED\_TRACT | Measurement | GIS-SDoH-CalEPA\_CES | Meas Type | SEDoH:SB535DisadvCmnty    |
| 2000000136  | HOUSING\_LACKBEDROOM|PROPORTION                  | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHsngNoBedrooms   |
| 2000000137  | HOUSING\_LACKCOMPUTER|PROPORTION                 | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHsngNoComputer   |
| 2000000138  | HOUSING\_LACKKITCHEN|PROPORTION                  | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHsngLackKitchen  |
| 2000000139  | HOUSING\_LACKPLUMBING|PROPORTION                 | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHsngLackPlumbing |
| 2000000140  | HOUSING\_LACKVEHICLE|PROPORTION                  | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctHsngNoVehicle    |
| 2000000141  | INCOME\_300FPL|PROPORTION                        | Measurement | GIS-SDoH-ACS         | Meas Type | SEDoH:PctIncBelow300FPL   |

# Data load into OMOP CDM
## Match person using local ID (ID assigned to person during input preparation)
In order to get the EHR person ID (pm.person_source_value) and the OMOP person ID (pm.person_id):

```sql 
FROM CommunityVitalSigns.dbo.GIS_Measurement m 
JOIN Keck_PHI.phi_person p 
  ON m.P_ID = p.hash_master_id 
JOIN Keck_Upgraded_OMOP_v5.person_mapping pm 
  ON pm.person_source_value = p.master_id
```

## Create pseudo-visit record in visit_occurrence table 
```sql
   CAST(x.person_id as varchar(50)) + '|' +
   CAST(x.address_id as varchar(50)) + '|' + x.PROVIDER + '|' +
CONVERT(varchar(50),x.START_DATE, 112) AS visit_occurrence_source_value
```

### Source
```sql
 SELECT CAST(x.person_id as varchar(50)) + '|' + CAST(x.address_id as varchar(50)) + '|' + x.PROVIDER + '|' + CONVERT(varchar(50),x.START_DATE, 112) AS visit_occurrence_source_value, x.person_id, x.person_source_value AS person_source_value, 
 (SELECT concept_id 
    FROM Keck_Upgraded_OMOP_v5..concept 
   WHERE concept_name = 'GIS VIsit' 
     AND vocabulary_id = 'visit') AS visit_concept_id, 'GIS Visit' AS visit_source_value, 
 (SELECT concept_id 
    FROM Keck_Upgraded_OMOP_v5..concept 
   WHERE concept_name = 'GIS VIsit' 
     AND vocabulary_id = 'visit') AS visit_source_concept_id, x.START_DATE AS visit_start_date, x.END_DATE AS visit_end_date, 0 AS visit_type_concept_id, spatial_geoid AS care_site_source_value 
    FROM (
  SELECT pm.person_source_value, pm.person_id, address_id, spatial_geoid, provider, m.START_DATE, m.END_DATE 
    FROM CommunityVitalSigns.dbo.GIS_Measurement m 
    JOIN Keck_PHI..phi_person p 
      ON m.P_ID = p.hash_master_id 
    JOIN Keck_Upgraded_OMOP_v5..person_mapping pm 
      ON pm.person_source_value = p.master_id 
   WHERE P_ID IS NOT NULL 
     AND P_ID <> '' 
     AND pm.person_id IS NOT NULL
     AND m.START_DATE IS NOT NULL 
     AND m.START_DATE <> ''
GROUP BY pm.person_source_value, pm.person_id, address_id, m.spatial_geoid, m.provider, m.START_DATE , m.END_DATE) x
```

### Destination (visit_occurrence table)
```sql
CREATE TABLE [dbo].[visit_occurrence] (
             [visit_occurrence_id] [int] IDENTITY(1,1) NOT NULL, 
             [visit_occurrence_source_value] varchar NULL, 
             [person_id] [int] NOT NULL, 
             [person_source_value] varchar NULL, 
             [visit_concept_id] [int] NOT NULL, 
             [visit_source_value] varchar NULL, 
             [visit_source_concept_id] [int] NULL, 
             [visit_start_date] [date] NOT NULL, 
             [visit_start_datetime] datetime2 NULL, 
             [visit_end_date] [date] NOT NULL, 
             [visit_end_datetime] datetime2 NULL, 
             [visit_type_concept_id] [int] NOT NULL, 
             [visit_type_source_value] varchar NULL, 
             [visit_type_source_concept_id] [int] NULL, 
             [provider_id] [int] NULL, 
             [provider_source_value] varchar NULL, 
             [care_site_id] [int] NULL, 
             [care_site_source_value] varchar NULL, 
             [admitting_concept_id] [int] NULL, 
             [admitting_source_concept_id] [int] NULL, 
             [admitting_source_value] varchar NULL, 
             [admitting_source_source_concept_id] [int] NULL, 
             [discharge_to_concept_id] [int] NULL, 
             [discharge_to_source_value] varchar NULL, 
             [discharge_to_source_concept_id] [int] NULL, 
             [preceding_visit_occurrence_id] [int] NULL, 
             [reason_for_visit] varchar NULL, 
             [Row_Status_CD] varchar NULL, 
             [Row_Status_Desc] varchar NULL, 
             [Src_System_Date] [datetime] NULL, 
             [Load_Cycle_ID] [int] NULL, 
             [Load_Date] [datetime] NULL, 
             [Load_User_ID] varchar NULL, 
             [med_service_source_value] varchar NULL, 
  CONSTRAINT [xpk_visit_occurrence] PRIMARY KEY NONCLUSTERED ([visit_occurrence_id] ASC) WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY] ) ON [PRIMARY] 
GO 
```

## Create OMOP observation table
1. Truncate observation_gis
2. Drop index
3. Get entity (for processing by batches)
```sql 
  SELECT entity 
    FROM CommunityVitalSigns.dbo.GIS_Measurement 
   WHERE entity IS NOT NULL 
     AND entity <> '' 
GROUP BY entity
```
### Loop through batches (source)
```sql 
 SELECT pm.person_id AS [person_id], pm.person_source_value AS [person_source_value], entity+'|' + ATTRIBUTE_VALUE AS [observation_source_value], stc.target_concept_id AS [observation_concept_id], c.concept_name AS [observation_source_value_desc], c.concept_id AS [observation_source_concept_id], CAST(m.start_date as date) AS [observation_date], m.start_date AS [observation_datetime], 
(SELECT concept_id 
   FROM Keck_Upgraded_OMOP_v5..concept 
  WHERE concept_name = 'GIS Survey' 
    AND vocabulary_id = 'Meas Type') AS [observation_type_concept_id], 
(SELECT concept_id 
   FROM Keck_Upgraded_OMOP_v5..concept 
  WHERE concept_name = 'GIS Survey' 
    AND vocabulary_id = 'Meas Type') AS [observation_type_source_concept_id], 'GIS Survey' AS [observation_type_source_value], NUMERIC AS value_as_number, stc.target_vocabulary_id AS [vocabulary_id], stc.target_domain_id AS [domain_id], Numeric_Type AS [unit_source_value], -1 as [visit_occurrence_id], -- will update later 
CAST(pm.person_id as varchar(50)) + '|' + CAST(address_id as varchar(50)) + '|' + PROVIDER + '|' + CONVERT(varchar(50),START_DATE, 112) AS visit_occurrence_source_value, CAST(m.end_date AS date) AS [observation_end_date], m.end_date AS [observation_end_datetime] 
   FROM CommunityVitalSigns.dbo.GIS_Measurement m 
   JOIN Keck_PHI..phi_person p ON m.P_ID = p.hash_master_id 
   JOIN Keck_Upgraded_OMOP_v5..person_mapping pm ON pm.person_source_value = p.master_id
   JOIN Keck_Upgraded_OMOP_v5..concept c ON c.concept_name = entity + '|' + ATTRIBUTE_VALUE
    AND c.vocabulary_id = 'GIS-' + measurement_type + '-' + 
   CASE 
       WHEN [provider] = 'Esri Business Analyst' 
       THEN 'Esri-BA' 
       ELSE provider 
    END 
   JOIN Keck_Upgraded_OMOP_v5..source_to_concept_map stc ON stc.source_concept_id = c.concept_id where entity = ? 
```
### Destination (observation_gis - a separate observation table)
4. Create Index 
5. Update visit_occurrence_id 
7. Update observation_gis
```sql
 SET  visit_occurrence_id = v.visit_occurrence_id 
FROM observation_gis o
JOIN visit_occurrence v ON v.visit_occurrence_source_value = o.visit_occurrence_source_value
```