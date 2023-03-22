# View: vJourneysFull

[Overview](./Home)

|Field|Type|N|Key|Default|Comment|
|-----|----|-|:-:|-------|-------|
|`dateGame`|date|![](./images/checked.png)||*null*||
|`dtBegin`|datetime|![](./images/checked.png)||*null*||
|`dtEnd`|datetime|![](./images/checked.png)||*null*||
|`strOponent`|varchar(255)|![](./images/checked.png)||*null*||
|`iType`|int|![](./images/checked.png)||*null*||
|`strOponentOrg`|varchar(100)|![](./images/checked.png)||*empty*||
|`iContest`|int|![](./images/checked.png)||0||
|`strGameDay`|varchar(255)|![](./images/checked.png)||*empty*||
|`strOponentImage`|varchar(255)|![](./images/checked.png)||*empty*||
|`lStadiumID`|varchar(100)|![](./images/checked.png)||*null*||
|`strGameTime`|time|![](./images/checked.png)||*null*||
|`lID`|int|![](./images/unchecked.png)||0|internal ID / PK|
|`lCalendarID`|int|![](./images/checked.png)||*null*|FK to tCalendar|
|`lConfigID`|int|![](./images/checked.png)||*null*||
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
|`lNewsID`|int|![](./images/checked.png)||*null*||
|`strReturn`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strExtText`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strExtFile`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strVoucherInfoFile`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`strLogoImage`|varchar(255)|![](./images/unchecked.png)||*empty*||
|`tsModified`|timestamp|![](./images/unchecked.png)||CURRENT_TIMESTAMP||
|`strUserModified`|varchar(20)|![](./images/unchecked.png)||*empty*||
## View Create Statement: 

```SQL
CREATE ALGORITHM=UNDEFINED DEFINER=`stefanius`@`localhost` SQL SECURITY DEFINER VIEW `vJourneysFull` AS select cast(`tCalendar`.`dtBegin` as date) AS `dateGame`,`tCalendar`.`dtBegin` AS `dtBegin`,`tCalendar`.`dtEnd` AS `dtEnd`,if((`tCalendar`.`strOponent` <> ''),`tCalendar`.`strOponent`,`tCalendar`.`strSubject`) AS `strOponent`,if((`tCalendar`.`iType` = ' . CalendarItem::getGameEnum() . '),`tCalendar`.`bHome`,2) AS `iType`,`tCalendar`.`strOponent` AS `strOponentOrg`,`tCalendar`.`iType` AS `iContest`,`tCalendar`.`strSubject` AS `strGameDay`,`tCalendar`.`strOponentImage` AS `strOponentImage`,`tCalendar`.`strCustom1` AS `lStadiumID`,cast(`tCalendar`.`dtBegin` as time) AS `strGameTime`,`tJourneys`.`lID` AS `lID`,`tJourneys`.`lCalendarID` AS `lCalendarID`,`tJourneys`.`lConfigID` AS `lConfigID`,`tJourneys`.`iJourneyType` AS `iJourneyType`,`tJourneys`.`strExtPrice` AS `strExtPrice`,`tJourneys`.`dblPriceFG` AS `dblPriceFG`,`tJourneys`.`dblPriceAll` AS `dblPriceAll`,`tJourneys`.`dblPriceVoucher1` AS `dblPriceVoucher1`,`tJourneys`.`dblPriceVoucher2` AS `dblPriceVoucher2`,`tJourneys`.`dblPriceVoucher3` AS `dblPriceVoucher3`,`tJourneys`.`dblPriceVoucher4` AS `dblPriceVoucher4`,`tJourneys`.`dblPriceVoucher5` AS `dblPriceVoucher5`,`tJourneys`.`bVoucher1` AS `bVoucher1`,`tJourneys`.`bVoucher2` AS `bVoucher2`,`tJourneys`.`bVoucher3` AS `bVoucher3`,`tJourneys`.`bVoucher4` AS `bVoucher4`,`tJourneys`.`bVoucher5` AS `bVoucher5`,`tJourneys`.`strNoVouchersText` AS `strNoVouchersText`,`tJourneys`.`bTrain` AS `bTrain`,`tJourneys`.`strTimeFR` AS `strTimeFR`,`tJourneys`.`strTimeHB` AS `strTimeHB`,`tJourneys`.`strTimeGR` AS `strTimeGR`,`tJourneys`.`strTimeLR` AS `strTimeLR`,`tJourneys`.`strTimeOG` AS `strTimeOG`,`tJourneys`.`strTarget` AS `strTarget`,`tJourneys`.`strTimeTarget` AS `strTimeTarget`,`tJourneys`.`strTimeFRBack` AS `strTimeFRBack`,`tJourneys`.`strTimeHBBack` AS `strTimeHBBack`,`tJourneys`.`strTimeGRBack` AS `strTimeGRBack`,`tJourneys`.`strTimeLRBack` AS `strTimeLRBack`,`tJourneys`.`strTimeOGBack` AS `strTimeOGBack`,`tJourneys`.`strTimeTargetBack` AS `strTimeTargetBack`,`tJourneys`.`strDepartures` AS `strDepartures`,`tJourneys`.`strSelectText` AS `strSelectText`,`tJourneys`.`strSelectList` AS `strSelectList`,`tJourneys`.`strBusNames` AS `strBusNames`,`tJourneys`.`bOnline` AS `bOnline`,`tJourneys`.`bClosed` AS `bClosed`,`tJourneys`.`bCleared` AS `bCleared`,`tJourneys`.`bReservation` AS `bReservation`,`tJourneys`.`dateReservationFrom` AS `dateReservationFrom`,`tJourneys`.`dateReservationTo` AS `dateReservationTo`,`tJourneys`.`bInternalReservation` AS `bInternalReservation`,`tJourneys`.`bSoldOut` AS `bSoldOut`,`tJourneys`.`bTempSoldOut` AS `bTempSoldOut`,`tJourneys`.`bAcceptSCF` AS `bAcceptSCF`,`tJourneys`.`bPersonalized` AS `bPersonalized`,`tJourneys`.`bVoucherNeeded` AS `bVoucherNeeded`,`tJourneys`.`bVoucherOnly` AS `bVoucherOnly`,`tJourneys`.`bDelivery` AS `bDelivery`,`tJourneys`.`dblDelivery` AS `dblDelivery`,`tJourneys`.`iPersLimit` AS `iPersLimit`,`tJourneys`.`lNewsID` AS `lNewsID`,`tJourneys`.`strReturn` AS `strReturn`,`tJourneys`.`strExtText` AS `strExtText`,`tJourneys`.`strExtFile` AS `strExtFile`,`tJourneys`.`strVoucherInfoFile` AS `strVoucherInfoFile`,`tJourneys`.`strLogoImage` AS `strLogoImage`,`tJourneys`.`tsModified` AS `tsModified`,`tJourneys`.`strUserModified` AS `strUserModified` from (`tJourneys` left join `tCalendar` on((`tCalendar`.`lID` = `tJourneys`.`lCalendarID`)))
```
