# Table: tPages

[Overview](./Home)

**Hompage Content**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|Primary Key|
|`lParentID`|int|![](./images/checked.png)||*null*|Parent item in the same table|
|`strName`|varchar(50)|![](./images/unchecked.png)||*not set*||
|`strSubName`|varchar(100)|![](./images/checked.png)||*null*||
|`strURL`|varchar(255)|![](./images/unchecked.png)||*not set*||
|`lMenuID`|int|![](./images/unchecked.png)||*not set*||
|`iSuccession`|int|![](./images/unchecked.png)||*not set*||
|`bOnline`|tinyint(1)|![](./images/unchecked.png)||1||
|`bSmart`|tinyint(1)|![](./images/unchecked.png)||1||
|`strHeader`|varchar(50)|![](./images/unchecked.png)||*empty*|Page header|
|`strDescription`|mediumtext|![](./images/unchecked.png)||*not set*||
|`strContent`|text|![](./images/unchecked.png)||*not set*|Content of the page (HTML)|
|`strH1Image`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strH1Color`|varchar(10)|![](./images/unchecked.png)||*empty*||
|`tsLastModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*||
## Table Create Statement: 

```SQL
CREATE TABLE `tPages` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'Primary Key',
  `lParentID` int DEFAULT NULL COMMENT 'Parent item in the same table',
  `strName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strSubName` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strURL` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `lMenuID` int NOT NULL,
  `iSuccession` int NOT NULL,
  `bOnline` tinyint(1) NOT NULL DEFAULT '1',
  `bSmart` tinyint(1) NOT NULL DEFAULT '1',
  `strHeader` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Page header',
  `strDescription` mediumtext CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strContent` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL COMMENT 'Content of the page (HTML)',
  `strH1Image` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strH1Color` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `tsLastModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=203 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='Hompage Content'
```
