# Table: tCalendar

[Overview](./Home)

**Calendar (internal and external)**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID|
|`lSeriesID`|int|![](./images/checked.png)||*null*||
|`strImage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`dtBegin`|datetime|![](./images/checked.png)||*null*||
|`dtEnd`|datetime|![](./images/checked.png)||*null*||
|`bAllDay`|tinyint(1)|![](./images/unchecked.png)||0||
|`strSubject`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strLocation`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strDescription`|text|![](./images/checked.png)||*null*||
|`strParticipants`|text|![](./images/checked.png)||*null*||
|`iType`|int|![](./images/unchecked.png)||0||
|`iArea`|int|![](./images/unchecked.png)||0||
|`strSection`|varchar(100)|![](./images/checked.png)||*null*||
|`strCategories`|varchar(255)|![](./images/checked.png)||*null*||
|`strOwner`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strAuthorized`|text|![](./images/checked.png)||*null*||
|`strOponent`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`bHome`|tinyint(1)|![](./images/unchecked.png)||0||
|`strOponentImage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strCustomImage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strRemark`|text|![](./images/checked.png)||*null*||
|`strCustom1`|varchar(100)|![](./images/checked.png)||*null*||
|`strCustom2`|varchar(100)|![](./images/checked.png)||*null*||
|`strCustom3`|varchar(100)|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tClubJourneys` . `lCalendarID`|RESTRICT|RESTRICT|
|`lID`|`tJourneys` . `lCalendarID`|RESTRICT|RESTRICT|
|`lID`|`tSchedule` . `lCalendarID`|RESTRICT|RESTRICT|
|`lID`|`tSeasonTicketsFG` . `lCalendarID`|RESTRICT|RESTRICT|
|`lID`|`tVouchers` . `lCalendarID`|RESTRICT|RESTRICT|


## Trigger

### trCalendarAfterUpdate: AFTER UPDATE

```SQL
BEGIN
      IF NEW.dtBegin <> OLD.dtBegin THEN
        UPDATE tNews SET dateExpires = DATE(NEW.dtBegin) WHERE lCalendarID = NEW.lID AND dateExpires = DATE(OLD.dtBegin);
      END IF;
    END
```
## Table Create Statement: 

```SQL
CREATE TABLE `tCalendar` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID',
  `lSeriesID` int DEFAULT NULL,
  `strImage` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dtBegin` datetime DEFAULT NULL,
  `dtEnd` datetime DEFAULT NULL,
  `bAllDay` tinyint(1) NOT NULL DEFAULT '0',
  `strSubject` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLocation` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strDescription` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `strParticipants` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `iType` int NOT NULL DEFAULT '0',
  `iArea` int NOT NULL DEFAULT '0',
  `strSection` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strCategories` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strOwner` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strAuthorized` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `strOponent` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bHome` tinyint(1) NOT NULL DEFAULT '0',
  `strOponentImage` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCustomImage` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `strCustom1` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strCustom2` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strCustom3` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=1246 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='Calendar (internal and external)'
```
