# Table: tSeasonTicketsFG

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lCalendarID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tCalendar|
|`strSeason`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`lLfdNr`|int|![](./images/unchecked.png)||0||
|`strVoucherNr`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTitle`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strType`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`dblPrice`|double|![](./images/unchecked.png)||0||
|`strName`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strReservedBy`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strIssuance`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strReturn`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strRemark`|text|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lCalendarID`|`tCalendar` . `lID`|RESTRICT|RESTRICT|
## Table Create Statement: 

```SQL
CREATE TABLE `tSeasonTicketsFG` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lCalendarID` int DEFAULT NULL COMMENT 'FK to tCalendar',
  `strSeason` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `lLfdNr` int NOT NULL DEFAULT '0',
  `strVoucherNr` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTitle` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strType` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dblPrice` double NOT NULL DEFAULT '0',
  `strName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strReservedBy` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strIssuance` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strReturn` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lCalendarID` (`lCalendarID`),
  CONSTRAINT `tSeasonTicketsFG_ibfk_1` FOREIGN KEY (`lCalendarID`) REFERENCES `tCalendar` (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=2369 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
