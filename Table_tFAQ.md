# Table: tFAQ

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|PK|
|`iSuccession`|int|![](./images/unchecked.png)||0||
|`iType`|int|![](./images/unchecked.png)||0||
|`bOnline`|tinyint(1)|![](./images/unchecked.png)||0||
|`strArea`|varchar(20)|![](./images/unchecked.png)||public||
|`strHeader`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strText`|text|![](./images/unchecked.png)||*not set*||
|`strRelatedFile`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strFileIcon`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||
## Table Create Statement: 

```SQL
CREATE TABLE `tFAQ` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'PK',
  `iSuccession` int NOT NULL DEFAULT '0',
  `iType` int NOT NULL DEFAULT '0',
  `bOnline` tinyint(1) NOT NULL DEFAULT '0',
  `strArea` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT 'public',
  `strHeader` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strText` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strRelatedFile` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strFileIcon` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=11 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
