# Table: tAnnualFeeItem

[Overview](./Home)

**Annual fee payment item for a memebr**

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lAnnualFeeID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|*not set*|FK to the parent|
|`lMemberID`|int|![](./images/unchecked.png)|![](./images/mul_key.png)|*not set*|FK to the member|
|`fltFee`|double|![](./images/unchecked.png)||0|Fee to pay/payed|
|`strPayment`|varchar(20)|![](./images/unchecked.png)||*not set*|type of payment|
|`bPayed`|tinyint(1)|![](./images/unchecked.png)||0|fee is payed|
|`datePayed`|date|![](./images/checked.png)||*null*|date of payment|
|`lSepaMandateRef`|int|![](./images/checked.png)||*null*|SEPA mandate reference|
|`dateSepaMandate`|date|![](./images/checked.png)||*null*|date of the Sepa mandate|
|`strBankName`|varchar(255)|![](./images/unchecked.png)||*empty*|Bankname|
|`strIBAN`|varchar(100)|![](./images/unchecked.png)||*empty*|IBAN|
|`strBIC`|varchar(100)|![](./images/unchecked.png)||*empty*|BIC|
|`strAccountOwner`|varchar(100)|![](./images/unchecked.png)||*empty*|deviating account owner|
|`strRemark`|text|![](./images/unchecked.png)||*not set*|Remark|
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP|time last modified|
|`strUserModified`|varchar(50)|![](./images/unchecked.png)||*empty*|user of last modification|


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lAnnualFeeID`|`tAnnualFee` . `lID`|CASCADE|CASCADE|
|`lMemberID`|`tMember` . `lID`|CASCADE|CASCADE|
## Table Create Statement: 

```SQL
CREATE TABLE `tAnnualFeeItem` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lAnnualFeeID` int NOT NULL COMMENT 'FK to the parent',
  `lMemberID` int NOT NULL COMMENT 'FK to the member',
  `fltFee` double NOT NULL DEFAULT '0' COMMENT 'Fee to pay/payed',
  `strPayment` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL COMMENT 'type of payment',
  `bPayed` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'fee is payed',
  `datePayed` date DEFAULT NULL COMMENT 'date of payment',
  `lSepaMandateRef` int DEFAULT NULL COMMENT 'SEPA mandate reference',
  `dateSepaMandate` date DEFAULT NULL COMMENT 'date of the Sepa mandate',
  `strBankName` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'Bankname',
  `strIBAN` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'IBAN',
  `strBIC` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'BIC',
  `strAccountOwner` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'deviating account owner',
  `strRemark` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL COMMENT 'Remark',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'time last modified',
  `strUserModified` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '' COMMENT 'user of last modification',
  PRIMARY KEY (`lID`),
  KEY `lAnnualFeeID` (`lAnnualFeeID`),
  KEY `lMemberID` (`lMemberID`),
  CONSTRAINT `tAnnualFeeItem_ibfk_1` FOREIGN KEY (`lAnnualFeeID`) REFERENCES `tAnnualFee` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `tAnnualFeeItem_ibfk_2` FOREIGN KEY (`lMemberID`) REFERENCES `tMember` (`lID`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=543 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci COMMENT='Annual fee payment item for a memebr'
```
