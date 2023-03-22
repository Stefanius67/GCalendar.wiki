# Table: tClubJourneys

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lCalendarID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tCalendar|
|`bOnline`|tinyint(1)|![](./images/unchecked.png)||0||
|`lNewsID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*||
|`strLogoImage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lCalendarID`|`tCalendar` . `lID`|RESTRICT|RESTRICT|
|`lNewsID`|`tNews` . `lID`|RESTRICT|RESTRICT|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tClubJourneyItem` . `lClubJourneyID`|CASCADE|CASCADE|


## Trigger

### trClubJourneysAfterUpdate: AFTER UPDATE

```SQL
BEGIN
      IF NEW.lNewsID > 0 AND NEW.bOnline <> OLD.bOnline THEN
        UPDATE tNews SET iVisibility = NEW.bOnline WHERE lID = NEW.lNewsID;
        IF NEW.bOnline > 0 THEN
          CALL moveNewsItem(NEW.lNewsID, 'top');
        END IF;
      END IF;
    END
```

### trClubJourneysAfterDelete: AFTER DELETE

```SQL
BEGIN
      IF OLD.lNewsID > 0 THEN
        DELETE FROM tNews WHERE lID = OLD.lNewsID;
      END IF;
    END
```
## Table Create Statement: 

```SQL
CREATE TABLE `tClubJourneys` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lCalendarID` int DEFAULT NULL COMMENT 'FK to tCalendar',
  `bOnline` tinyint(1) NOT NULL DEFAULT '0',
  `lNewsID` int DEFAULT NULL,
  `strLogoImage` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lCalendarID` (`lCalendarID`),
  KEY `lNewsID` (`lNewsID`),
  CONSTRAINT `tClubJourneys_ibfk_1` FOREIGN KEY (`lCalendarID`) REFERENCES `tCalendar` (`lID`),
  CONSTRAINT `tClubJourneys_ibfk_2` FOREIGN KEY (`lNewsID`) REFERENCES `tNews` (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=44 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
