# Database "fg-homepage" Overview

## Tables

|Name|Engine|Rows|updated|Comment|
|----|------|----|-------|-------|
|[tAddresses](./Table_tAddresses)|InnoDB|345|2023-03-22 14:19:22|Additional addresses (guests, press, ...) |
|[tAnnualFee](./Table_tAnnualFee)|InnoDB|1|2023-03-22 14:35:51|runs collecting the annual fee|
|[tAnnualFeeItem](./Table_tAnnualFeeItem)|InnoDB|526|2023-03-22 14:41:29|Annual fee payment item for a memebr|
|[tAnswerLog](./Table_tAnswerLog)|InnoDB|29739|2023-03-22 14:19:26|Answers for journey and voucher res.|
|[tCalendar](./Table_tCalendar)|InnoDB|1133|2023-03-22 14:19:27|Calendar (internal and external)|
|[tClubJourneyItem](./Table_tClubJourneyItem)|InnoDB|19|2023-03-22 14:19:27||
|[tClubJourneys](./Table_tClubJourneys)|InnoDB|25|2023-03-22 14:19:27||
|[tConfig](./Table_tConfig)|InnoDB|225|2023-03-22 14:19:27||
|[tCounter](./Table_tCounter)|InnoDB|1155|2023-03-22 15:31:14|Visitors counter|
|[tCountry](./Table_tCountry)|InnoDB|250|2023-03-22 14:19:28|Countries (alpha-2/alpha-3)|
|[tFAQ](./Table_tFAQ)|InnoDB|9|2023-03-22 14:19:28||
|[tFanclubs](./Table_tFanclubs)|InnoDB|123|2023-03-22 14:19:28||
|[tJourneyRegistration](./Table_tJourneyRegistration)|InnoDB|7737|2023-03-22 14:19:29||
|[tJourneys](./Table_tJourneys)|InnoDB|167|2023-03-22 14:19:29||
|[tMember](./Table_tMember)|InnoDB|5761|2023-03-22 14:19:31||
|[tNews](./Table_tNews)|InnoDB|650|2023-03-22 14:19:31||
|[tPages](./Table_tPages)|InnoDB|18|2023-03-22 14:19:31|Hompage Content|
|[tSchedule](./Table_tSchedule)|InnoDB|405|2023-03-22 14:19:31||
|[tScheduleItem](./Table_tScheduleItem)|InnoDB|3542|2023-03-22 14:19:32||
|[tScheduleRelay](./Table_tScheduleRelay)|InnoDB|1016|2023-03-22 14:19:32||
|[tSeasonTickets](./Table_tSeasonTickets)|InnoDB|593|2023-03-22 14:19:32||
|[tSeasonTicketsFG](./Table_tSeasonTicketsFG)|InnoDB|232|2023-03-22 14:19:32||
|[tSeasonTicketsItem](./Table_tSeasonTicketsItem)|InnoDB|12064|2023-03-22 14:19:34||
|[tSettings](./Table_tSettings)|InnoDB|6|2023-03-22 14:19:34||
|[tStadiums](./Table_tStadiums)|InnoDB|78|2023-03-22 14:19:34|Informations to the Football Stadiums|
|[tUser](./Table_tUser)|InnoDB|190|2023-03-22 15:31:18||
|[tUserSettings](./Table_tUserSettings)|InnoDB|495|2023-03-22 14:19:34||
|[tVoucherReservation](./Table_tVoucherReservation)|InnoDB|14170|2023-03-22 14:19:36||
|[tVouchers](./Table_tVouchers)|InnoDB|512|2023-03-22 14:19:36||
## Views

- [vJourneysFull](./View_vJourneysFull)


## Routines
|Name|Type|Comment|
|----|----|-------|
|[moveNewsItem](./Procedure_moveNewsItem)|PROCEDURE|move news item to top, up, down|
|[myFunction](./Function_myFunction)|FUNCTION|this is just a test of MD doc creator|
