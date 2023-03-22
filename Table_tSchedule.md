# Table: tSchedule

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|PK|
|`iType`|int|![](./images/unchecked.png)||0|Type|
|`lCalendarID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|0|FK to tCalendar|
|`iRelays`|int|![](./images/unchecked.png)||1|count of Relays|
|`strResponsible`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strEMail`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`bAutoMail`|tinyint(1)|![](./images/unchecked.png)||0||
|`strRemark`|text|![](./images/unchecked.png)||*not set*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP|last modification|
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*|User last modified|


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lCalendarID`|`tCalendar` . `lID`|RESTRICT|RESTRICT|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tScheduleItem` . `lScheduleID`|CASCADE|CASCADE|
|`lID`|`tScheduleRelay` . `lScheduleID`|CASCADE|CASCADE|
|`lID`|`tScheduleRelay` . `lScheduleID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tSchedule` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'PK',
  `iType` int NOT NULL DEFAULT '0' COMMENT 'Type',
  `lCalendarID` int NOT NULL DEFAULT '0' COMMENT 'FK to tCalendar',
  `iRelays` int NOT NULL DEFAULT '1' COMMENT 'count of Relays',
  `strResponsible` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEMail` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bAutoMail` tinyint(1) NOT NULL DEFAULT '0',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'last modification',
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'User last modified',
  PRIMARY KEY (`lID`),
  KEY `iSchedule_Calendar` (`lCalendarID`),
  CONSTRAINT `tSchedule_ibfk_1` FOREIGN KEY (`lCalendarID`) REFERENCES `tCalendar` (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=475 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
