# Table: tClubJourneyItem

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lClubJourneyID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|0|FK to tClubJourneys|
|`lFanclubID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tFanclubs|
|`strContactName`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strContactEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strContactPhone`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strHomepage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strPDF`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`bOnline`|tinyint(1)|![](./images/unchecked.png)||0|Bus is online|
|`bSoldOut`|tinyint(1)|![](./images/unchecked.png)||0||
|`strRemark`|text|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lClubJourneyID`|`tClubJourneys` . `lID`|CASCADE|CASCADE|
|`lFanclubID`|`tFanclubs` . `lID`|CASCADE|CASCADE|


## Trigger

### trClubJourneyItemAfterUpdate: AFTER UPDATE

```SQL
BEGIN 
      IF NEW.bOnline <> OLD.bOnline AND NEW.bOnline > 0 THEN 
        UPDATE tClubJourneys SET bOnline = NEW.bOnline WHERE lID = NEW.lClubJourneyID AND bOnline <> NEW.bOnline; 
      END IF; 
    END
```
## Table Create Statement: 

```SQL
CREATE TABLE `tClubJourneyItem` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lClubJourneyID` int NOT NULL DEFAULT '0' COMMENT 'FK to tClubJourneys',
  `lFanclubID` int DEFAULT NULL COMMENT 'FK to tFanclubs',
  `strContactName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strContactEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strContactPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strHomepage` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPDF` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bOnline` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'Bus is online',
  `bSoldOut` tinyint(1) NOT NULL DEFAULT '0',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lClubJourneyID` (`lClubJourneyID`),
  KEY `lFanclubID` (`lFanclubID`),
  CONSTRAINT `tClubJourneyItem_ibfk_1` FOREIGN KEY (`lClubJourneyID`) REFERENCES `tClubJourneys` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tClubJourneyItem_ibfk_2` FOREIGN KEY (`lFanclubID`) REFERENCES `tFanclubs` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=20 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
