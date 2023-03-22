# Table: tScheduleRelay

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lScheduleID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|0|FK to tSchedule|
|`iRelay`|int|![](./images/unchecked.png)||0|Relay-Nr (1-indexed)|
|`strRelay`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`iMinPersons`|int|![](./images/unchecked.png)||0|Persons needed|
|`iMaxPersons`|int|![](./images/unchecked.png)||0|Max. Persons |
|`strPositions`|text|![](./images/unchecked.png)||*not set*||
|`iDay`|int|![](./images/unchecked.png)||0|Day|
|`tBegin`|time|![](./images/unchecked.png)||00:00:00|Time Relay Starts|
|`tDuration`|time|![](./images/unchecked.png)||00:00:00|Duration of Relay|
|`iTimeType`|int|![](./images/unchecked.png)||0|Type of Starttime  (abs, before, after)|
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP|Last Modification|
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*|User last modified|


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lScheduleID`|`tSchedule` . `lID`|CASCADE|CASCADE|
|`lScheduleID`|`tSchedule` . `lID`|CASCADE|CASCADE|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tScheduleItem` . `lRelayID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tScheduleRelay` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lScheduleID` int NOT NULL DEFAULT '0' COMMENT 'FK to tSchedule',
  `iRelay` int NOT NULL DEFAULT '0' COMMENT 'Relay-Nr (1-indexed)',
  `strRelay` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `iMinPersons` int NOT NULL DEFAULT '0' COMMENT 'Persons needed',
  `iMaxPersons` int NOT NULL DEFAULT '0' COMMENT 'Max. Persons ',
  `strPositions` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `iDay` int NOT NULL DEFAULT '0' COMMENT 'Day',
  `tBegin` time NOT NULL DEFAULT '00:00:00' COMMENT 'Time Relay Starts',
  `tDuration` time NOT NULL DEFAULT '00:00:00' COMMENT 'Duration of Relay',
  `iTimeType` int NOT NULL DEFAULT '0' COMMENT 'Type of Starttime  (abs, before, after)',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Last Modification',
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'User last modified',
  PRIMARY KEY (`lID`),
  KEY `iScheduleRelay_Schedule` (`lScheduleID`),
  CONSTRAINT `tScheduleRelay_ibfk_1` FOREIGN KEY (`lScheduleID`) REFERENCES `tSchedule` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tScheduleRelay_ibfk_2` FOREIGN KEY (`lScheduleID`) REFERENCES `tSchedule` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=1112 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
