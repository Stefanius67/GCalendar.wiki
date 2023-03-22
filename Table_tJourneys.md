# Table: tJourneys

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`lID`|int|![](./images/unchecked.png)|![](./images/pri_key.png)|*not set*|internal ID / PK|
|`lCalendarID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*|FK to tCalendar|
|`lConfigID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*||
|`iJourneyType`|int|![](./images/unchecked.png)||0||
|`strExtPrice`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`dblPriceFG`|double|![](./images/unchecked.png)||0||
|`dblPriceAll`|double|![](./images/unchecked.png)||0||
|`dblPriceVoucher1`|double|![](./images/unchecked.png)||0||
|`dblPriceVoucher2`|double|![](./images/unchecked.png)||0||
|`dblPriceVoucher3`|double|![](./images/unchecked.png)||0||
|`dblPriceVoucher4`|double|![](./images/unchecked.png)||0||
|`dblPriceVoucher5`|double|![](./images/unchecked.png)||0||
|`bVoucher1`|tinyint(1)|![](./images/unchecked.png)||0|voucher 1 available|
|`bVoucher2`|tinyint(1)|![](./images/unchecked.png)||0|voucher 2 available|
|`bVoucher3`|tinyint(1)|![](./images/unchecked.png)||0|voucher 3 available|
|`bVoucher4`|tinyint(1)|![](./images/unchecked.png)||0|voucher 4 available|
|`bVoucher5`|tinyint(1)|![](./images/unchecked.png)||0|voucher 5 available|
|`strNoVouchersText`|varchar(100)|![](./images/unchecked.png)||*empty*||
|`bTrain`|tinyint(1)|![](./images/unchecked.png)||0||
|`strTimeFR`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeHB`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeGR`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeLR`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeOG`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTarget`|varchar(50)|![](./images/unchecked.png)||*empty*||
|`strTimeTarget`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeFRBack`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeHBBack`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeGRBack`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeLRBack`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeOGBack`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strTimeTargetBack`|varchar(20)|![](./images/unchecked.png)||*empty*||
|`strDepartures`|text|![](./images/unchecked.png)||*not set*||
|`strSelectText`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strSelectList`|text|![](./images/unchecked.png)||*not set*||
|`strBusNames`|text|![](./images/unchecked.png)||*not set*||
|`bOnline`|tinyint(1)|![](./images/unchecked.png)||0||
|`bClosed`|tinyint(1)|![](./images/unchecked.png)||0||
|`bCleared`|tinyint(1)|![](./images/unchecked.png)||0||
|`bReservation`|tinyint(1)|![](./images/unchecked.png)||0||
|`dateReservationFrom`|date|![](./images/checked.png)||*null*||
|`dateReservationTo`|date|![](./images/checked.png)||*null*||
|`bInternalReservation`|tinyint(1)|![](./images/unchecked.png)||0||
|`bSoldOut`|tinyint(1)|![](./images/unchecked.png)||0||
|`bTempSoldOut`|tinyint(1)|![](./images/unchecked.png)||0||
|`bAcceptSCF`|tinyint(1)|![](./images/unchecked.png)||0||
|`bPersonalized`|tinyint(1)|![](./images/unchecked.png)||0||
|`bVoucherNeeded`|tinyint(1)|![](./images/unchecked.png)||0||
|`bVoucherOnly`|tinyint(1)|![](./images/unchecked.png)||0||
|`bDelivery`|tinyint(1)|![](./images/unchecked.png)||0||
|`dblDelivery`|double|![](./images/checked.png)||0||
|`iPersLimit`|int|![](./images/unchecked.png)||0||
|`lNewsID`|int|![](./images/checked.png)|![](./images/mul_key.png)|*null*||
|`strReturn`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strExtText`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strExtFile`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strVoucherInfoFile`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strLogoImage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||


## References to other Tables
|Column|Reference to|UPDATE|DELETE|
|------|------------|------|------|
|`lCalendarID`|`tCalendar` . `lID`|RESTRICT|RESTRICT|
|`lConfigID`|`tConfig` . `lID`|RESTRICT|SET NULL|
|`lNewsID`|`tNews` . `lID`|RESTRICT|SET NULL|


## Tables referencing this Table
|Column|Referenced by|UPDATE|DELETE|
|------|-------------|------|------|
|`lID`|`tJourneyRegistration` . `lJourneyID`|CASCADE|CASCADE|


## Trigger

### trJourneysAfterUpdate: AFTER UPDATE

```SQL
BEGIN
  IF NEW.lNewsID > 0 THEN
    UPDATE tNews SET iVisibility = NEW.bOnline WHERE lID = NEW.lNewsID;
  END IF;
END
```
## Table Create Statement: 

```SQL
CREATE TABLE `tJourneys` (
  `lID` int NOT NULL AUTO_INCREMENT COMMENT 'internal ID / PK',
  `lCalendarID` int DEFAULT NULL COMMENT 'FK to tCalendar',
  `lConfigID` int DEFAULT NULL,
  `iJourneyType` int NOT NULL DEFAULT '0',
  `strExtPrice` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `dblPriceFG` double NOT NULL DEFAULT '0',
  `dblPriceAll` double NOT NULL DEFAULT '0',
  `dblPriceVoucher1` double NOT NULL DEFAULT '0',
  `dblPriceVoucher2` double NOT NULL DEFAULT '0',
  `dblPriceVoucher3` double NOT NULL DEFAULT '0',
  `dblPriceVoucher4` double NOT NULL DEFAULT '0',
  `dblPriceVoucher5` double NOT NULL DEFAULT '0',
  `bVoucher1` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'voucher 1 available',
  `bVoucher2` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'voucher 2 available',
  `bVoucher3` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'voucher 3 available',
  `bVoucher4` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'voucher 4 available',
  `bVoucher5` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'voucher 5 available',
  `strNoVouchersText` varchar(100) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `bTrain` tinyint(1) NOT NULL DEFAULT '0',
  `strTimeFR` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeHB` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeGR` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeLR` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeOG` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTarget` varchar(50) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeTarget` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeFRBack` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeHBBack` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeGRBack` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeLRBack` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeOGBack` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strTimeTargetBack` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strDepartures` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strSelectText` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strSelectList` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `strBusNames` text CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL,
  `bOnline` tinyint(1) NOT NULL DEFAULT '0',
  `bClosed` tinyint(1) NOT NULL DEFAULT '0',
  `bCleared` tinyint(1) NOT NULL DEFAULT '0',
  `bReservation` tinyint(1) NOT NULL DEFAULT '0',
  `dateReservationFrom` date DEFAULT NULL,
  `dateReservationTo` date DEFAULT NULL,
  `bInternalReservation` tinyint(1) NOT NULL DEFAULT '0',
  `bSoldOut` tinyint(1) NOT NULL DEFAULT '0',
  `bTempSoldOut` tinyint(1) NOT NULL DEFAULT '0',
  `bAcceptSCF` tinyint(1) NOT NULL DEFAULT '0',
  `bPersonalized` tinyint(1) NOT NULL DEFAULT '0',
  `bVoucherNeeded` tinyint(1) NOT NULL DEFAULT '0',
  `bVoucherOnly` tinyint(1) NOT NULL DEFAULT '0',
  `bDelivery` tinyint(1) NOT NULL DEFAULT '0',
  `dblDelivery` double DEFAULT '0',
  `iPersLimit` int NOT NULL DEFAULT '0',
  `lNewsID` int DEFAULT NULL,
  `strReturn` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strExtText` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strExtFile` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strVoucherInfoFile` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `strLogoImage` varchar(255) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  `tsModified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `strUserModified` varchar(20) CHARACTER SET latin1 COLLATE latin1_german1_ci NOT NULL DEFAULT '',
  PRIMARY KEY (`lID`),
  KEY `lCalendarID` (`lCalendarID`),
  KEY `lConfigID` (`lConfigID`),
  KEY `lNewsID` (`lNewsID`),
  CONSTRAINT `tJourneys_ibfk_1` FOREIGN KEY (`lCalendarID`) REFERENCES `tCalendar` (`lID`),
  CONSTRAINT `tJourneys_ibfk_2` FOREIGN KEY (`lConfigID`) REFERENCES `tConfig` (`lID`) ON DELETE SET NULL,
  CONSTRAINT `tJourneys_ibfk_3` FOREIGN KEY (`lNewsID`) REFERENCES `tNews` (`lID`) ON DELETE SET NULL
) ENGINE=InnoDB AUTO_INCREMENT=197 DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci
```
