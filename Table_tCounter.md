# Table: tCounter

[Overview](./Home)

**Visitors counter**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID/ PK|
|`strObserved`|varchar(50)|![](./images/checked.png)||*null*|Observed Area / Page|
|`dateVisited`|date|![](./images/unchecked.png)||*not set*||
|`lCount`|int|![](./images/unchecked.png)||*not set*||
## Table Create Statement: 

```SQL
CREATE TABLE `tCounter` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID/ PK',
  `strObserved` varchar(50) CHARACTER SET utf8mb3 COLLATE utf8mb3_german2_ci DEFAULT NULL COMMENT 'Observed Area / Page',
  `dateVisited` date NOT NULL,
  `lCount` int NOT NULL,
  PRIMARY KEY (`lID`)
) ENGINE=InnoDB AUTO_INCREMENT=1156 DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_german2_ci COMMENT='Visitors counter'
```
