# Table: tSeasonTicketsItem

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*||
|`lTicketsID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|*not set*||
|`lPrevSeasonID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to previous Season Item|
|`strSeason`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strType`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strSubType`|varchar(50)|![](./images/checked.png)||*null*||
|`strTypeOld`|varchar(50)|![](./images/checked.png)||*null*||
|`strNumber`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPrevSeasonNumber`|varchar(50)|![](./images/checked.png)||*null*||
|`strSeat`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`dblPrice`|double|![](./images/unchecked.png)||0||
|`lCount`|int|![](./images/unchecked.png)||0||
|`lCountOld`|int|![](./images/checked.png)||*null*||
|`lMemberID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK tMember|
|`lMemberNr`|int|![](./images/checked.png)||*null*|FG / SCF - Mitglieds-Nr.|
|`strName`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strStr`|varchar(50)|![](./images/checked.png)||*null*||
|`strPostcode`|varchar(10)|![](./images/checked.png)||*null*||
|`strCity`|varchar(50)|![](./images/checked.png)||*null*||
|`strCountry`|varchar(10)|![](./images/checked.png)||*null*||
|`bNoOption`|tinyint(1)|![](./images/unchecked.png)||0||
|`iSuccession`|int|![](./images/checked.png)||0||
|`iPayment`|int|![](./images/unchecked.png)||1||
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*|Bankname|
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`iDelivery`|int|![](./images/unchecked.png)||0||
|`strRemark`|text|![](./images/checked.png)||*null*|Anmerkung|
|`strState`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lTicketsID`|`tSeasonTickets` . `lID`|CASCADE|CASCADE|
|`lPrevSeasonID`|`tSeasonTicketsItem` . `lID`|CASCADE|SET NULL|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tSeasonTicketsItem` . `lPrevSeasonID`|CASCADE|SET NULL|


## Trigger

### trSeasonTicketsItemBeforeInsert: BEFORE INSERT

```SQL
BEGIN
  IF NEW.lPrevSeasonID IS NULL AND NEW.strPrevSeasonNumber = '' THEN
    SET NEW.iSuccession = (SELECT MAX(iSuccession) + 1 FROM tSeasonTicketsItem WHERE lTicketsID = NEW.lTicketsID);
  END IF;
END
```

### trSeasonTicketsItemBeforeUpdate: BEFORE UPDATE

```SQL
BEGIN
  IF NEW.lPrevSeasonID IS NULL AND NEW.strPrevSeasonNumber = '' AND OLD.iSuccession = 0 THEN
    SET NEW.iSuccession = (SELECT MAX(iSuccession) + 1 FROM tSeasonTicketsItem WHERE lTicketsID = NEW.lTicketsID);
  END IF ;
END
```
## Table Create Statement: 

```SQL
CREATE TABLE `tSeasonTicketsItem` (
  `lID` int NOT NULL AUTO_INCREMENT,
  `lTicketsID` int NOT NULL,
  `lPrevSeasonID` int DEFAULT NULL COMMENT 'FK to previous Season Item',
  `strSeason` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strType` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strSubType` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strTypeOld` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strNumber` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPrevSeasonNumber` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strSeat` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dblPrice` double NOT NULL DEFAULT '0',
  `lCount` int NOT NULL DEFAULT '0',
  `lCountOld` int DEFAULT NULL,
  `lMemberID` int DEFAULT NULL COMMENT 'FK tMember',
  `lMemberNr` int DEFAULT NULL COMMENT 'FG / SCF - Mitglieds-Nr.',
  `strName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strStr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strPostcode` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strCity` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strCountry` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `bNoOption` tinyint(1) NOT NULL DEFAULT '0',
  `iSuccession` int DEFAULT '0',
  `iPayment` int NOT NULL DEFAULT '1',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Bankname',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `iDelivery` int NOT NULL DEFAULT '0',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci COMMENT 'Anmerkung',
  `strState` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lTicketsID` (`lTicketsID`),
  KEY `lPrevSeasonID` (`lPrevSeasonID`),
  KEY `lMemberID` (`lMemberID`),
  CONSTRAINT `tSeasonTicketsItem_ibfk_1` FOREIGN KEY (`lTicketsID`) REFERENCES `tSeasonTickets` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tSeasonTicketsItem_ibfk_2` FOREIGN KEY (`lPrevSeasonID`) REFERENCES `tSeasonTicketsItem` (`lID`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=12518 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
