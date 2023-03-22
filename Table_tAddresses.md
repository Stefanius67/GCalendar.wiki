# Table: tAddresses

[Overview](./Home)

**Additional addresses (guests, press, ...)**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`strType`|varchar(50)|![](./images/unchecked.png)||*empty*|Adress-Art|
|`strSearch1`|varchar(100)|![](./images/unchecked.png)||*empty*|Club|
|`strSearch2`|varchar(100)|![](./images/unchecked.png)||*empty*|Club|
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strStr`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPostcode`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strCity`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strCountry`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strPhone`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strMobile`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strFAX`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strRemark`|text|![](./images/unchecked.png)||*not set*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||
## Table Create Statement: 

```SQL
CREATE TABLE `tAddresses` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `strType` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Adress-Art',
  `strSearch1` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Club',
  `strSearch2` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Club',
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strStr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPostcode` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCity` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCountry` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strMobile` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strFAX` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=349 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='Additional addresses (guests, press, ...) '
```
