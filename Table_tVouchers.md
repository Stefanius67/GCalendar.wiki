# Table: tVouchers

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lCalendarID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tCalendar|
|`lConfigID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tJourneyConfig|
|`bInternal`|tinyint(1)|![](./images/unchecked.png)||0|internal use only|
|`strSupplement`|varchar(50)|![](./images/checked.png)||*null*|Additional information for better differentiation|
|`bReservationOnly`|tinyint(1)|![](./images/unchecked.png)||0|Only for res. (no tickets)|
|`lAmount1`|int|![](./images/checked.png)||0||
|`lAmount2`|int|![](./images/checked.png)||0||
|`lAmount3`|int|![](./images/checked.png)||0||
|`lAmount4`|int|![](./images/checked.png)||0||
|`lAmount5`|int|![](./images/checked.png)||0||
|`lAmount6`|int|![](./images/checked.png)||0||
|`lAmount7`|int|![](./images/checked.png)||0||
|`dblPrice1`|double|![](./images/checked.png)||0||
|`dblPrice2`|double|![](./images/checked.png)||0||
|`dblPrice3`|double|![](./images/checked.png)||0||
|`dblPrice4`|double|![](./images/checked.png)||0||
|`dblPrice5`|double|![](./images/checked.png)||0||
|`dblPrice6`|double|![](./images/checked.png)||0||
|`dblPrice7`|double|![](./images/checked.png)||0||
|`strCat1`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strCat2`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strCat3`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strCat4`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strCat5`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strCat6`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strCat7`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strShort1`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strShort2`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strShort3`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strShort4`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strShort5`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strShort6`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`strShort7`|varchar(30)|![](./images/unchecked.png)||*empty*||
|`bOnline1`|tinyint(1)|![](./images/unchecked.png)||0||
|`bOnline2`|tinyint(1)|![](./images/unchecked.png)||0||
|`bOnline3`|tinyint(1)|![](./images/unchecked.png)||0||
|`bOnline4`|tinyint(1)|![](./images/unchecked.png)||0||
|`bOnline5`|tinyint(1)|![](./images/unchecked.png)||0||
|`bOnline6`|tinyint(1)|![](./images/unchecked.png)||0||
|`bOnline7`|tinyint(1)|![](./images/unchecked.png)||0||
|`bOnlineReservation`|tinyint(1)|![](./images/unchecked.png)||0||
|`dateReservationFrom`|date|![](./images/checked.png)||*null*||
|`dateReservationTo`|date|![](./images/checked.png)||*null*||
|`bOnlineResFanclub`|tinyint(1)|![](./images/unchecked.png)||0||
|`dateResFanclubFrom`|date|![](./images/checked.png)||*null*||
|`dateResFanclubTo`|date|![](./images/checked.png)||*null*||
|`bInternalReservation`|tinyint(1)|![](./images/unchecked.png)||0||
|`bDelivery`|tinyint(1)|![](./images/unchecked.png)||0||
|`dblDelivery`|double|![](./images/unchecked.png)||0||
|`bNoFanclubRes`|tinyint(1)|![](./images/unchecked.png)||0|no fanclubreservation allowed|
|`lMaxAmount`|int|![](./images/unchecked.png)||0|max. count of tickets per reservation|
|`bCleared`|tinyint(1)|![](./images/unchecked.png)||0||
|`strRemark`|text|![](./images/unchecked.png)||*not set*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lCalendarID`|`tCalendar` . `lID`|RESTRICT|RESTRICT|
|`lConfigID`|`tConfig` . `lID`|RESTRICT|RESTRICT|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tVoucherReservation` . `lVoucherID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tVouchers` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lCalendarID` int DEFAULT NULL COMMENT 'FK to tCalendar',
  `lConfigID` int DEFAULT NULL COMMENT 'FK to tJourneyConfig',
  `bInternal` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'internal use only',
  `strSupplement` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL COMMENT 'Additional information for better differentiation',
  `bReservationOnly` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'Only for res. (no tickets)',
  `lAmount1` int DEFAULT '0',
  `lAmount2` int DEFAULT '0',
  `lAmount3` int DEFAULT '0',
  `lAmount4` int DEFAULT '0',
  `lAmount5` int DEFAULT '0',
  `lAmount6` int DEFAULT '0',
  `lAmount7` int DEFAULT '0',
  `dblPrice1` double DEFAULT '0',
  `dblPrice2` double DEFAULT '0',
  `dblPrice3` double DEFAULT '0',
  `dblPrice4` double DEFAULT '0',
  `dblPrice5` double DEFAULT '0',
  `dblPrice6` double DEFAULT '0',
  `dblPrice7` double DEFAULT '0',
  `strCat1` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCat2` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCat3` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCat4` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCat5` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCat6` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCat7` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strShort1` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strShort2` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strShort3` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strShort4` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strShort5` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strShort6` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strShort7` varchar(30) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bOnline1` tinyint(1) NOT NULL DEFAULT '0',
  `bOnline2` tinyint(1) NOT NULL DEFAULT '0',
  `bOnline3` tinyint(1) NOT NULL DEFAULT '0',
  `bOnline4` tinyint(1) NOT NULL DEFAULT '0',
  `bOnline5` tinyint(1) NOT NULL DEFAULT '0',
  `bOnline6` tinyint(1) NOT NULL DEFAULT '0',
  `bOnline7` tinyint(1) NOT NULL DEFAULT '0',
  `bOnlineReservation` tinyint(1) NOT NULL DEFAULT '0',
  `dateReservationFrom` date DEFAULT NULL,
  `dateReservationTo` date DEFAULT NULL,
  `bOnlineResFanclub` tinyint(1) NOT NULL DEFAULT '0',
  `dateResFanclubFrom` date DEFAULT NULL,
  `dateResFanclubTo` date DEFAULT NULL,
  `bInternalReservation` tinyint(1) NOT NULL DEFAULT '0',
  `bDelivery` tinyint(1) NOT NULL DEFAULT '0',
  `dblDelivery` double NOT NULL DEFAULT '0',
  `bNoFanclubRes` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'no fanclubreservation allowed',
  `lMaxAmount` int NOT NULL DEFAULT '0' COMMENT 'max. count of tickets per reservation',
  `bCleared` tinyint(1) NOT NULL DEFAULT '0',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lCalendarID` (`lCalendarID`),
  KEY `lConfigID` (`lConfigID`),
  CONSTRAINT `tVouchers_ibfk_1` FOREIGN KEY (`lCalendarID`) REFERENCES `tCalendar` (`lID`),
  CONSTRAINT `tVouchers_ibfk_2` FOREIGN KEY (`lConfigID`) REFERENCES `tConfig` (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=575 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
