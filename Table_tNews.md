# Table: tNews

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lCalendarID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tCalendar|
|`lCatID`|int|![](./images/checked.png)||*null*||
|`iSuccession`|int|![](./images/unchecked.png)||0||
|`strName`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strType`|varchar(20)|![](./images/checked.png)||*null*||
|`strAuthor`|varchar(50)|![](./images/checked.png)||*null*||
|`datePublished`|date|![](./images/checked.png)||*null*||
|`dateExpires`|date|![](./images/checked.png)||*null*||
|`iVisibility`|int|![](./images/unchecked.png)||0||
|`bSlideShow`|tinyint(1)|![](./images/unchecked.png)||0||
|`strTitle`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strImage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strImageSource`|varchar(100)|![](./images/checked.png)||*null*||
|`strShort`|text|![](./images/checked.png)||*null*||
|`strText`|text|![](./images/unchecked.png)||*not set*||
|`lAccessCount`|int|![](./images/unchecked.png)||0||
|`dtLastAccess`|timestamp|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/checked.png)||*null*||


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tClubJourneys` . `lNewsID`|RESTRICT|RESTRICT|
|`lID`|`tJourneys` . `lNewsID`|RESTRICT|SET NULL|
## Table Create Statement: 

```SQL
CREATE TABLE `tNews` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lCalendarID` int DEFAULT NULL COMMENT 'FK to tCalendar',
  `lCatID` int DEFAULT NULL,
  `iSuccession` int NOT NULL DEFAULT '0',
  `strName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strType` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strAuthor` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `datePublished` date DEFAULT NULL,
  `dateExpires` date DEFAULT NULL,
  `iVisibility` int NOT NULL DEFAULT '0',
  `bSlideShow` tinyint(1) NOT NULL DEFAULT '0',
  `strTitle` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strImage` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strImageSource` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strShort` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `strText` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `lAccessCount` int NOT NULL DEFAULT '0',
  `dtLastAccess` timestamp NULL DEFAULT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  PRIMARY KEY (`lID`),
  KEY `lCalendarID` (`lCalendarID`)
) ENGINE=InnoDB AUTO_INCREMENT=900 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
