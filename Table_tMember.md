# Table: tMember

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`strClub`|varchar(100)|![](./images/unchecked.png)|![](./images/mul_key.png)|*empty*|Club|
|`lMemberNr`|int|![](./images/unchecked.png)||0||
|`lMemberNrSCF`|int|![](./images/unchecked.png)||0||
|`lMemberNrAlt`|int|![](./images/unchecked.png)||0|FG-Mitgl.Nr. bis 2012|
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strMaidenName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strNickName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strStr`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPostcode`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strCity`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strCountry`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strPhone`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strMobile`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strFAX`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`dateBirth`|date|![](./images/checked.png)||*null*||
|`strSex`|varchar(10)|![](./images/unchecked.png)||*empty*|male: 'm';  female: 'w'|
|`strPositionClub`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPositionFG`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strGroups`|text|![](./images/unchecked.png)||*not set*||
|`strAdditionalClubs`|varchar(255)|![](./images/unchecked.png)||*not set*||
|`dateMembership`|date|![](./images/checked.png)||*null*||
|`bResigned`|tinyint(1)|![](./images/unchecked.png)||0|ausgetreten|
|`dateResigned`|date|![](./images/checked.png)||*null*|Austrittsdatum|
|`strRemark`|text|![](./images/unchecked.png)||*not set*||
|`strFeePayment`|varchar(20)|![](./images/unchecked.png)||*empty*|Payment of fee (1904)|
|`lFeePaymentByID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to member that pays the fee|
|`lSepaMandateRef`|int|![](./images/checked.png)|![](./images/uni_key.png)|*null*|unique SEPA mandate reference|
|`dateSepaMandate`|date|![](./images/checked.png)||*null*|date of the Sepa mandate|
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*|Bankname|
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*|deviating account owner|
|`bShowInMap`|tinyint(1)|![](./images/unchecked.png)||0||
|`dblLatitude`|double|![](./images/checked.png)||*null*||
|`dblLongitude`|double|![](./images/checked.png)||*null*||
|`strCardPrinted`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strCardIssued`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strCardBack`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`bNewValues`|tinyint(1)|![](./images/unchecked.png)||0||
|`strFirstNameNew`|varchar(50)|![](./images/unchecked.png)||*empty*|geänderte Strasse|
|`strLastNameNew`|varchar(50)|![](./images/unchecked.png)||*empty*|geänderte Strasse|
|`strStrNew`|varchar(50)|![](./images/unchecked.png)||*empty*|geänderte Strasse|
|`strPostcodeNew`|varchar(10)|![](./images/unchecked.png)||*empty*|geänderte PLZ|
|`strCityNew`|varchar(50)|![](./images/unchecked.png)||*empty*|geänderte Stadt|
|`strCountryNew`|varchar(10)|![](./images/unchecked.png)||*empty*|geändertes Land|
|`strPhoneNew`|varchar(20)|![](./images/unchecked.png)||*empty*|geänderte TelNr|
|`strMobileNew`|varchar(20)|![](./images/unchecked.png)||*empty*|geänderte handyNr|
|`strEMailNew`|varchar(100)|![](./images/unchecked.png)||*empty*|geänderte eMail|
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`strClub`|`tFanclubs` . `strName`|CASCADE|CASCADE|
|`lFeePaymentByID`|`tMember` . `lID`|CASCADE|SET NULL|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tAnnualFeeItem` . `lMemberID`|CASCADE|CASCADE|
|`lID`|`tJourneyRegistration` . `lMemberID`|CASCADE|SET NULL|
|`lID`|`tMember` . `lFeePaymentByID`|CASCADE|SET NULL|
|`lID`|`tScheduleItem` . `lMemberID`|CASCADE|SET NULL|
|`lID`|`tUser` . `lMemberID`|CASCADE|SET NULL|
## Table Create Statement: 

```SQL
CREATE TABLE `tMember` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `strClub` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Club',
  `lMemberNr` int NOT NULL DEFAULT '0',
  `lMemberNrSCF` int NOT NULL DEFAULT '0',
  `lMemberNrAlt` int NOT NULL DEFAULT '0' COMMENT 'FG-Mitgl.Nr. bis 2012',
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strMaidenName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strNickName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strStr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPostcode` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCity` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCountry` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strMobile` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strFAX` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dateBirth` date DEFAULT NULL,
  `strSex` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'male: ''m'';  female: ''w''',
  `strPositionClub` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPositionFG` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strGroups` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strAdditionalClubs` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `dateMembership` date DEFAULT NULL,
  `bResigned` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'ausgetreten',
  `dateResigned` date DEFAULT NULL COMMENT 'Austrittsdatum',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strFeePayment` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Payment of fee (1904)',
  `lFeePaymentByID` int DEFAULT NULL COMMENT 'FK to member that pays the fee',
  `lSepaMandateRef` int DEFAULT NULL COMMENT 'unique SEPA mandate reference',
  `dateSepaMandate` date DEFAULT NULL COMMENT 'date of the Sepa mandate',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Bankname',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'deviating account owner',
  `bShowInMap` tinyint(1) NOT NULL DEFAULT '0',
  `dblLatitude` double DEFAULT NULL,
  `dblLongitude` double DEFAULT NULL,
  `strCardPrinted` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCardIssued` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCardBack` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bNewValues` tinyint(1) NOT NULL DEFAULT '0',
  `strFirstNameNew` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte Strasse',
  `strLastNameNew` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte Strasse',
  `strStrNew` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte Strasse',
  `strPostcodeNew` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte PLZ',
  `strCityNew` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte Stadt',
  `strCountryNew` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geändertes Land',
  `strPhoneNew` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte TelNr',
  `strMobileNew` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte handyNr',
  `strEMailNew` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'geänderte eMail',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  UNIQUE KEY `lSepaMandateRef` (`lSepaMandateRef`),
  KEY `iMemberClub` (`strClub`),
  KEY `lDuePaymentBy` (`lFeePaymentByID`),
  CONSTRAINT `tMember_ibfk_1` FOREIGN KEY (`strClub`) REFERENCES `tFanclubs` (`strName`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tMember_ibfk_2` FOREIGN KEY (`lFeePaymentByID`) REFERENCES `tMember` (`lID`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=6429 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
