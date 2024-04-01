# iWurmCalendar API
Documentation for the Developers

This Api works in to Ways: internal and external.
**Internal**, the Calendar works like as an Loop.
Started with a Second he counts the Data up to an Full Year and above.

**External**, the Calendar awaits Information from an external Source, for Sync the Time. WurmAbot used the Stats.xml of each Server therfore.

let us look the Functions:
## Functions
**_nextWurmSecond()**
If this Function used to trigger, the Calendar calculate:
current second= last second +1
and check if we are under 60 seconds, when we reach 60 seconds
he trigger the function _nextWurmMinute() and set the seconds back to 0.

**_nextWurmMinute()**
If this Function used to trigger, the Calendar calculate:
current minute= last minute +1
and check if we are under 60 Minutes, when we reach 60 Minutes
trigger the function _nextWurmHour() and set the Minutes back to 0.

**_nextWurmHour()**
If this Function is triggered, the Calendar calculate:
current hour= last hour +1
and check if we are under 24 Hours, when we reach 24 Hours
trigger the function _nextWurmDay() and set the Hours to 0.
and also triggger the function _nextWurmDayInWeek() for 
count handle the WurmWeekDays.

**_nextWurmDay()**
If this Function is triggered, the Calendar calculate:
current Day= last Day +1
and check if we are under 28 Days, when we reach 28 Days
trigger the function _nextWurmMonth() and set the Days to 0.

**_nextWurmDayinWeek()**
If this Function is triggered, the Calendar calculate:
current WeekDay= last WeekDay +1
            
and check if we are under 7 WeekDays, when we reach 7 WeekDays
trigger the function _nextWurmWeekInMonth() and _nextWurmWeekInYear() and set the WeekDays to 0.

**_nextWurmWeekInMonth()**
If this Function is triggered, the Calendar calculate:
current WeekinMoth= last WeekinMonth +1
            
and check if we are under 4 WeekinMonth, when we reach 4 WeekinMonth
set the WeekInMonth to 0.

**_nextWurmWeekInYear()**
If this Function is triggered, the Calendar calculate:
current WeekinYear= last WeekinYear +1
            
and check if we are under 48 WeekinYear, when we reach 48 WeekinYear
set the WeekInYear to 0.


**_nextWurmMonth()**
If this Function is triggered, the Calendar calculate:
current Month= last Month +1
and check if we are under 12 Month, when we reach 12 Month
trigger the function _nextYear() and set the Month to 0.

**_nextWurmYear()**
If this Function is triggered, the Calendar calculate:
current Year= last Year +1

