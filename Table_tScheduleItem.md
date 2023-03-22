# Table: tScheduleItem

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|in|
|`lScheduleID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|0|FK to tSchedule|
|`lRelayID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|0|FK to tScheduleRelay|
|`lMemberID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tMember|
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strMobile`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strRemark`|text|![](./images/checked.png)||*null*||
|`strState`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP|Last Modification|
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*|User last modified|


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lRelayID`|`tScheduleRelay` . `lID`|CASCADE|CASCADE|
|`lMemberID`|`tMember` . `lID`|CASCADE|SET NULL|
|`lScheduleID`|`tSchedule` . `lID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tScheduleItem` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'in',
  `lScheduleID` int NOT NULL DEFAULT '0' COMMENT 'FK to tSchedule',
  `lRelayID` int NOT NULL DEFAULT '0' COMMENT 'FK to tScheduleRelay',
  `lMemberID` int DEFAULT NULL COMMENT 'FK to tMember',
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strMobile` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `strState` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Last Modification',
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'User last modified',
  PRIMARY KEY (`lID`),
  KEY `iScheduleItem_ScheduleRelay` (`lRelayID`),
  KEY `iScheduleItem_Member` (`lMemberID`),
  KEY `iScheduleItem_Schedule` (`lScheduleID`),
  CONSTRAINT `tScheduleItem_ibfk_1` FOREIGN KEY (`lRelayID`) REFERENCES `tScheduleRelay` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tScheduleItem_ibfk_2` FOREIGN KEY (`lMemberID`) REFERENCES `tMember` (`lID`) ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT `tScheduleItem_ibfk_3` FOREIGN KEY (`lScheduleID`) REFERENCES `tSchedule` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=4453 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
