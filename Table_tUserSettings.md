# Table: tUserSettings

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|Primary Key|
|`strUser`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strKey`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strValue`|varchar(255)|![](./images/unchecked.png)||*empty*||
## Table Create Statement: 

```SQL
CREATE TABLE `tUserSettings` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'Primary Key',
  `strUser` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strKey` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strValue` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=1760 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
