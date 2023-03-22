# Table: tFanclubs

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`bInternal`|tinyint(1)|![](./images/unchecked.png)||0||
|`bDirectMembers`|tinyint(1)|![](./images/unchecked.png)||0|Member belongs directly to the FG|
|`strName`|varchar(100)|![](./images/unchecked.png)|![](./images/uni_key.png)|*empty*|Name of Club|
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*|Data of  Contact Person / President|
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strStr`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strCountry`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strPostcode`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strCity`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPhone`|varchar(20)|![](./images/checked.png)||*null*||
|`strMobile`|varchar(20)|![](./images/checked.png)||*null*||
|`strEMail`|varchar(100)|![](./images/checked.png)||*null*||
|`strEMail2`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strHomepage`|varchar(100)|![](./images/checked.png)||*null*||
|`bEMailPublic`|tinyint(1)|![](./images/unchecked.png)||0||
|`bPhonePublic`|tinyint(1)|![](./images/unchecked.png)||0||
|`bMobilePublic`|tinyint(1)|![](./images/unchecked.png)||0||
|`dateFounded`|date|![](./images/checked.png)||*null*|Gründungsdatum|
|`dateMembership`|date|![](./images/checked.png)||*null*|FG - Eintrittsdatum|
|`bResigned`|tinyint(1)|![](./images/unchecked.png)||0|ausgetreten|
|`dateResigned`|date|![](./images/checked.png)||*null*||
|`strEditing`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strRemark`|text|![](./images/unchecked.png)||*not set*||
|`strSCFAccountEMail`|varchar(255)|![](./images/checked.png)||*null*|e-Mail of the SCF Fanclubaccount|
|`strSCFAccountMemberNr`|varchar(20)|![](./images/checked.png)||*null*|Member-Nr. of the SCF Fanclubaccount|
|`lSepaMandateRef`|int|![](./images/checked.png)||*null*|unique SEPA mandate reference|
|`dateSepaMandate`|date|![](./images/checked.png)||*null*|date of the Sepa mandate|
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*|Bankname|
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*|deviating account owner|
|`bShowInMap`|tinyint(1)|![](./images/unchecked.png)||1|Show Fanclub in Bin-Map|
|`dblLatitude`|double|![](./images/checked.png)||*null*|Latitude in Map|
|`dblLongitude`|double|![](./images/checked.png)||*null*|Longitude in Map|
|`blobLogo`|longblob|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tAnnualFee` . `lClubID`|CASCADE|RESTRICT|
|`lID`|`tClubJourneyItem` . `lFanclubID`|CASCADE|CASCADE|
|`strName`|`tMember` . `strClub`|CASCADE|CASCADE|
|`lID`|`tSeasonTickets` . `lFanclubID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tFanclubs` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `bInternal` tinyint(1) NOT NULL DEFAULT '0',
  `bDirectMembers` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'Member belongs directly to the FG',
  `strName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Name of Club',
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Data of  Contact Person / President',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strStr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCountry` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPostcode` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCity` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strMobile` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strEMail2` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strHomepage` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `bEMailPublic` tinyint(1) NOT NULL DEFAULT '0',
  `bPhonePublic` tinyint(1) NOT NULL DEFAULT '0',
  `bMobilePublic` tinyint(1) NOT NULL DEFAULT '0',
  `dateFounded` date DEFAULT NULL COMMENT 'Gründungsdatum',
  `dateMembership` date DEFAULT NULL COMMENT 'FG - Eintrittsdatum',
  `bResigned` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'ausgetreten',
  `dateResigned` date DEFAULT NULL,
  `strEditing` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strSCFAccountEMail` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL COMMENT 'e-Mail of the SCF Fanclubaccount',
  `strSCFAccountMemberNr` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL COMMENT 'Member-Nr. of the SCF Fanclubaccount',
  `lSepaMandateRef` int DEFAULT NULL COMMENT 'unique SEPA mandate reference',
  `dateSepaMandate` date DEFAULT NULL COMMENT 'date of the Sepa mandate',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Bankname',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'deviating account owner',
  `bShowInMap` tinyint(1) NOT NULL DEFAULT '1' COMMENT 'Show Fanclub in Bin-Map',
  `dblLatitude` double DEFAULT NULL COMMENT 'Latitude in Map',
  `dblLongitude` double DEFAULT NULL COMMENT 'Longitude in Map',
  `blobLogo` longblob,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  UNIQUE KEY `iFanclubName` (`strName`)
) ENGINE=InnoDB AUTO_INCREMENT=133 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
