# Table: tJourneyRegistration

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lJourneyID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|0|FK to tJourneys|
|`lMemberID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tMember|
|`lMemberNr`|int|![](./images/checked.png)||*null*||
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strPhone`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strStr`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strCountry`|varchar(10)|![](./images/unchecked.png)||*empty*|country code (ISO 3166/Alpha-2)|
|`strPostcode`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strCity`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`lSepaMandateRef`|int|![](./images/checked.png)||*null*|unique SEPA mandate reference|
|`dateSepaMandate`|date|![](./images/checked.png)||*null*|date of the Sepa mandate|
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*|deviating account owner|
|`dateBirth`|date|![](./images/checked.png)||*null*||
|`iPersons`|int|![](./images/unchecked.png)||0||
|`strParticipants`|text|![](./images/unchecked.png)||*not set*||
|`strVoucher`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`bVoucherOnly`|tinyint(1)|![](./images/unchecked.png)||0||
|`strClub`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strDeparture`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strDirection`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`iBusNr`|int|![](./images/unchecked.png)||0||
|`strPayJourney`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPayVoucher`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`dblPayJourneyEUR`|double|![](./images/checked.png)||*null*||
|`dblPayVoucherEUR`|double|![](./images/checked.png)||*null*||
|`iDelivery`|int|![](./images/unchecked.png)||0||
|`strOptionSet`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strIssue`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strReady`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strSource`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strState`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`dtAnnouncement`|datetime|![](./images/checked.png)||*null*||
|`strRemark`|text|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lJourneyID`|`tJourneys` . `lID`|CASCADE|CASCADE|
|`lMemberID`|`tMember` . `lID`|CASCADE|SET NULL|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tAnswerLog` . `lJourneyRegID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tJourneyRegistration` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lJourneyID` int NOT NULL DEFAULT '0' COMMENT 'FK to tJourneys',
  `lMemberID` int DEFAULT NULL COMMENT 'FK to tMember',
  `lMemberNr` int DEFAULT NULL,
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strStr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCountry` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'country code (ISO 3166/Alpha-2)',
  `strPostcode` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCity` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `lSepaMandateRef` int DEFAULT NULL COMMENT 'unique SEPA mandate reference',
  `dateSepaMandate` date DEFAULT NULL COMMENT 'date of the Sepa mandate',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'deviating account owner',
  `dateBirth` date DEFAULT NULL,
  `iPersons` int NOT NULL DEFAULT '0',
  `strParticipants` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strVoucher` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bVoucherOnly` tinyint(1) NOT NULL DEFAULT '0',
  `strClub` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strDeparture` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strDirection` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `iBusNr` int NOT NULL DEFAULT '0',
  `strPayJourney` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPayVoucher` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dblPayJourneyEUR` double DEFAULT NULL,
  `dblPayVoucherEUR` double DEFAULT NULL,
  `iDelivery` int NOT NULL DEFAULT '0',
  `strOptionSet` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strIssue` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strReady` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strSource` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strState` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dtAnnouncement` datetime DEFAULT NULL,
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lJourneyID` (`lJourneyID`),
  KEY `lMemberID` (`lMemberID`),
  CONSTRAINT `tJourneyRegistration_ibfk_1` FOREIGN KEY (`lJourneyID`) REFERENCES `tJourneys` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tJourneyRegistration_ibfk_2` FOREIGN KEY (`lMemberID`) REFERENCES `tMember` (`lID`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=9362 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
