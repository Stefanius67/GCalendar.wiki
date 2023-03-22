# Table: tVoucherReservation

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lVoucherID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|0|Foreign Key|
|`lMemberID`|int|![](./images/checked.png)||*null*|Member-ID / FK|
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`lMemberNr`|int|![](./images/unchecked.png)||0||
|`strClub`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`bFanclub`|tinyint(1)|![](./images/unchecked.png)||1||
|`strStr`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strCountry`|varchar(10)|![](./images/unchecked.png)||*empty*|country code (ISO 3166/Alpha-2)|
|`strPostcode`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strCity`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPhone`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strSCFAccountMemberNr`|varchar(255)|![](./images/checked.png)||*null*|e-Mail of the SCF Fanclubaccount|
|`lAmount1`|int|![](./images/unchecked.png)||0||
|`lAmount2`|int|![](./images/unchecked.png)||0||
|`lAmount3`|int|![](./images/unchecked.png)||0||
|`lAmount4`|int|![](./images/unchecked.png)||0||
|`lAmount5`|int|![](./images/unchecked.png)||0||
|`lAmount6`|int|![](./images/unchecked.png)||0||
|`lAmount7`|int|![](./images/unchecked.png)||0||
|`lBusesNeeded`|int|![](./images/unchecked.png)||0||
|`strBusesOrdered`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPayment`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPaymentBy`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`lSepaMandateRef`|int|![](./images/checked.png)||*null*|unique SEPA mandate reference|
|`dateSepaMandate`|date|![](./images/checked.png)||*null*|date of the Sepa mandate|
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*|Bankname|
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*|deviating account owner|
|`iDelivery`|int|![](./images/unchecked.png)||0||
|`strReserved`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strOptionSet`|varchar(50)|![](./images/unchecked.png)||*empty*|SCF option set |
|`strOptionNr`|varchar(50)|![](./images/unchecked.png)||*empty*|SCF option receipt number|
|`strIssue`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strRgNr`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strReady`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strState`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strSource`|varchar(50)|![](./images/unchecked.png)||*not set*||
|`strRemark`|text|![](./images/unchecked.png)||*not set*||
|`dtAnnouncement`|datetime|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lVoucherID`|`tVouchers` . `lID`|CASCADE|CASCADE|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tAnswerLog` . `lVoucherResID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tVoucherReservation` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lVoucherID` int NOT NULL DEFAULT '0' COMMENT 'Foreign Key',
  `lMemberID` int DEFAULT NULL COMMENT 'Member-ID / FK',
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `lMemberNr` int NOT NULL DEFAULT '0',
  `strClub` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bFanclub` tinyint(1) NOT NULL DEFAULT '1',
  `strStr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCountry` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'country code (ISO 3166/Alpha-2)',
  `strPostcode` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCity` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strSCFAccountMemberNr` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL COMMENT 'e-Mail of the SCF Fanclubaccount',
  `lAmount1` int NOT NULL DEFAULT '0',
  `lAmount2` int NOT NULL DEFAULT '0',
  `lAmount3` int NOT NULL DEFAULT '0',
  `lAmount4` int NOT NULL DEFAULT '0',
  `lAmount5` int NOT NULL DEFAULT '0',
  `lAmount6` int NOT NULL DEFAULT '0',
  `lAmount7` int NOT NULL DEFAULT '0',
  `lBusesNeeded` int NOT NULL DEFAULT '0',
  `strBusesOrdered` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPayment` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPaymentBy` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `lSepaMandateRef` int DEFAULT NULL COMMENT 'unique SEPA mandate reference',
  `dateSepaMandate` date DEFAULT NULL COMMENT 'date of the Sepa mandate',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Bankname',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'deviating account owner',
  `iDelivery` int NOT NULL DEFAULT '0',
  `strReserved` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strOptionSet` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'SCF option set ',
  `strOptionNr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'SCF option receipt number',
  `strIssue` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strRgNr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strReady` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strState` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strSource` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `dtAnnouncement` datetime DEFAULT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lVoucherID` (`lVoucherID`),
  CONSTRAINT `tVoucherReservation_ibfk_1` FOREIGN KEY (`lVoucherID`) REFERENCES `tVouchers` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=15865 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
