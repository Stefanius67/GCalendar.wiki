# Table: tSeasonTickets

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*||
|`lFanclubID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*||
|`strSeason`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strPayment`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*|Bankname|
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*|deviating account owner|
|`strRemark`|text|![](./images/checked.png)||*null*||
|`strState`|varchar(20)|![](./images/unchecked.png)||prepare||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lFanclubID`|`tFanclubs` . `lID`|CASCADE|CASCADE|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tSeasonTicketsItem` . `lTicketsID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tSeasonTickets` (
  `lID` int NOT NULL AUTO_INCREMENT,
  `lFanclubID` int DEFAULT NULL,
  `strSeason` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPayment` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Bankname',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'deviating account owner',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `strState` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT 'prepare',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  UNIQUE KEY `lFanclubID_2` (`lFanclubID`,`strSeason`),
  KEY `lFanclubID` (`lFanclubID`),
  CONSTRAINT `tSeasonTickets_ibfk_1` FOREIGN KEY (`lFanclubID`) REFERENCES `tFanclubs` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=789 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
