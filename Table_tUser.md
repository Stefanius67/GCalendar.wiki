# Table: tUser

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`strUser`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`lMemberID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK tMember|
|`bBoard`|tinyint(1)|![](./images/unchecked.png)||0||
|`strBoardMember`|text|![](./images/unchecked.png)||*not set*||
|`strFirstName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strLastName`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPhone`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strEMail`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strEncoding`|varchar(25)|![](./images/unchecked.png)||*empty*|encoding for several exports|
|`strIMAP_Server`|varchar(255)|![](./images/checked.png)||*null*||
|`strIMAP_EMail`|varchar(255)|![](./images/checked.png)||*null*||
|`strIMAP_PWD`|varchar(255)|![](./images/checked.png)||*null*||
|`strDescription`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`lRightsRead`|int|![](./images/unchecked.png)||0||
|`lRightsWrite`|int|![](./images/unchecked.png)||0||
|`lRightsManage`|bigint|![](./images/unchecked.png)||0||
|`strGroup`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strPWD`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`strToken`|varchar(100)|![](./images/checked.png)||*null*||
|`bValid`|tinyint(1)|![](./images/unchecked.png)||0|valid user|
|`blobAvatar`|longblob|![](./images/checked.png)||*null*||
|`tsPwdChanged`|datetime|![](./images/checked.png)||*null*|timestamp of last Password change|
|`tsLastLogin`|timestamp|![](./images/checked.png)||*null*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lMemberID`|`tMember` . `lID`|CASCADE|SET NULL|
## Table Create Statement: 

```SQL
CREATE TABLE `tUser` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `strUser` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `lMemberID` int DEFAULT NULL COMMENT 'FK tMember',
  `bBoard` tinyint(1) NOT NULL DEFAULT '0',
  `strBoardMember` text NOT NULL,
  `strFirstName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLastName` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strPhone` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEMail` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strEncoding` varchar(25) NOT NULL DEFAULT '' COMMENT 'encoding for several exports',
  `strIMAP_Server` varchar(255) DEFAULT NULL,
  `strIMAP_EMail` varchar(255) DEFAULT NULL,
  `strIMAP_PWD` varchar(255) DEFAULT NULL,
  `strDescription` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `lRightsRead` int NOT NULL DEFAULT '0',
  `lRightsWrite` int NOT NULL DEFAULT '0',
  `lRightsManage` bigint NOT NULL DEFAULT '0',
  `strGroup` varchar(50) NOT NULL DEFAULT '',
  `strPWD` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strToken` varchar(100) DEFAULT NULL,
  `bValid` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'valid user',
  `blobAvatar` longblob,
  `tsPwdChanged` datetime DEFAULT NULL COMMENT 'timestamp of last Password change',
  `tsLastLogin` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`lID`),
  KEY `lMemberID` (`lMemberID`),
  CONSTRAINT `tUser_ibfk_1` FOREIGN KEY (`lMemberID`) REFERENCES `tMember` (`lID`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=244 DEFAULT CHARSET=latin1
```
