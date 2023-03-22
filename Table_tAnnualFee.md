# Table: tAnnualFee

[Overview](./Home)

**runs collecting the annual fee**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lClubID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tFanclubs|
|`iPeriod`|int|![](./images/checked.png)||*null*|fee/contribution period (Year)|
|`dateCreated`|date|![](./images/checked.png)||*null*|Creation date of the fee run|
|`fltPeriodFee`|double|![](./images/unchecked.png)||0|period (annual) fee|
|`bClosed`|tinyint(1)|![](./images/unchecked.png)||0|run is closed|
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*|Bankname|
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*|account owner|
|`strCI`|varchar(100)|![](./images/unchecked.png)||*empty*|CI (creditor identifier)|
|`dateCreatedDDT`|date|![](./images/checked.png)||*null*|date direct debit transaction created|
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lClubID`|`tFanclubs` . `lID`|CASCADE|RESTRICT|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tAnnualFeeItem` . `lAnnualFeeID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tAnnualFee` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lClubID` int DEFAULT NULL COMMENT 'FK to tFanclubs',
  `iPeriod` int DEFAULT NULL COMMENT 'fee/contribution period (Year)',
  `dateCreated` date DEFAULT NULL COMMENT 'Creation date of the fee run',
  `fltPeriodFee` double NOT NULL DEFAULT '0' COMMENT 'period (annual) fee',
  `bClosed` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'run is closed',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Bankname',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'account owner',
  `strCI` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'CI (creditor identifier)',
  `dateCreatedDDT` date DEFAULT NULL COMMENT 'date direct debit transaction created',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lClubID` (`lClubID`),
  CONSTRAINT `tAnnualFee_ibfk_1` FOREIGN KEY (`lClubID`) REFERENCES `tFanclubs` (`lID`) ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='runs collecting the annual fee'
```
