# Table: tAnswerLog

[Overview](./Home)

**Answers for journey and voucher res.**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|Primary Key|
|`lJourneyRegID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tJourneyRegistration|
|`lVoucherResID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tVoucherReservation|
|`strAction`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strState`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strMailFrom`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strMailTo`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strSubject`|text|![](./images/unchecked.png)||*not set*||
|`strMessage`|text|![](./images/unchecked.png)||*not set*||
|`tsCreated`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserCreated`|varchar(50)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lJourneyRegID`|`tJourneyRegistration` . `lID`|CASCADE|CASCADE|
|`lVoucherResID`|`tVoucherReservation` . `lID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tAnswerLog` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'Primary Key',
  `lJourneyRegID` int DEFAULT NULL COMMENT 'FK to tJourneyRegistration',
  `lVoucherResID` int DEFAULT NULL COMMENT 'FK to tVoucherReservation',
  `strAction` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strState` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strMailFrom` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strMailTo` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strSubject` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strMessage` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `tsCreated` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `strUserCreated` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lJourneyRegID` (`lJourneyRegID`),
  KEY `lVoucherResID` (`lVoucherResID`),
  CONSTRAINT `tAnswerLog_ibfk_1` FOREIGN KEY (`lJourneyRegID`) REFERENCES `tJourneyRegistration` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tAnswerLog_ibfk_2` FOREIGN KEY (`lVoucherResID`) REFERENCES `tVoucherReservation` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=38289 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='Answers for journey and voucher res.'
```
