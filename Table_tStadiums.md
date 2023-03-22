# Table: tStadiums

[Overview](./Home)

**Informations to the Football Stadiums**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`strClub`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strLeague`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strName`|varchar(100)|![](./images/unchecked.png)||*not set*||
|`strStr`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strCountry`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strPostcode`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`strCity`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`dblLatitude`|double|![](./images/checked.png)||*null*||
|`dblLongitude`|double|![](./images/checked.png)||*null*||
|`strLink`|varchar(255)|![](./images/checked.png)||*null*||
|`strMapURL`|varchar(255)|![](./images/checked.png)||*null*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||
## Table Create Statement: 

```SQL
CREATE TABLE `tStadiums` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `strClub` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLeague` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strStr` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCountry` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPostcode` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strCity` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dblLatitude` double DEFAULT NULL,
  `dblLongitude` double DEFAULT NULL,
  `strLink` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strMapURL` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=80 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='Informations to the Football Stadiums'
```
