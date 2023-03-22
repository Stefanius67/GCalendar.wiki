# Table: tCountry

[Overview](./Home)

**Countries (alpha-2/alpha-3)**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`strName`|varchar(50)|![](./images/unchecked.png)||*not set*||
|`strShort2`|varchar(10)|![](./images/unchecked.png)||*not set*||
|`strShort3`|varchar(10)|![](./images/unchecked.png)||*not set*||
## Table Create Statement: 

```SQL
CREATE TABLE `tCountry` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `strName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strShort2` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strShort3` varchar(10) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=251 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='Countries (alpha-2/alpha-3)'
```
