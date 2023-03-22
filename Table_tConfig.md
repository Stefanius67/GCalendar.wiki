# Table: tConfig

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`iType`|int|![](./images/unchecked.png)||0||
|`strContactName`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strContactEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strContactPhone`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strDeliveryConfirmation`|text|![](./images/checked.png)||*null*||
|`strAnswerConfirmShort`|text|![](./images/unchecked.png)||*not set*||
|`strAnswerConfirmLong`|text|![](./images/unchecked.png)||*not set*||
|`strAnswerPayed`|text|![](./images/unchecked.png)||*not set*||
|`strAnswerCancel`|text|![](./images/unchecked.png)||*not set*||
|`strAnswerDefer`|text|![](./images/unchecked.png)||*not set*||
|`strDispatch`|text|![](./images/unchecked.png)||*not set*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tJourneys` . `lConfigID`|RESTRICT|SET NULL|
|`lID`|`tVouchers` . `lConfigID`|RESTRICT|RESTRICT|
## Table Create Statement: 

```SQL
CREATE TABLE `tConfig` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `iType` int NOT NULL DEFAULT '0',
  `strContactName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strContactEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strContactPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strDeliveryConfirmation` text CHARACTER SET latin1 COLLATE latin1_german1_ci,
  `strAnswerConfirmShort` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strAnswerConfirmLong` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strAnswerPayed` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strAnswerCancel` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strAnswerDefer` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strDispatch` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=264 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
