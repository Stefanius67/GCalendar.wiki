# Table: tSettings

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*||
|`iSuccession`|int|![](./images/checked.png)||*null*||
|`strGroup`|varchar(50)|![](./images/checked.png)||*null*||
|`strName`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strValue`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strTitle`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strDescription`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`iType`|int|![](./images/unchecked.png)||0||
|`strInitDir`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`bSupervisor`|tinyint(1)|![](./images/unchecked.png)||0||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||
## Table Create Statement: 

```SQL
CREATE TABLE `tSettings` (
  `lID` int NOT NULL AUTO_INCREMENT,
  `iSuccession` int DEFAULT NULL,
  `strGroup` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci DEFAULT NULL,
  `strName` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strValue` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTitle` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strDescription` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `iType` int NOT NULL DEFAULT '0',
  `strInitDir` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bSupervisor` tinyint(1) NOT NULL DEFAULT '0',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
