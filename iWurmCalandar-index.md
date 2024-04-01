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
and check if we are under 29 Days, when we reach 29 Days
trigger the function _nextWurmMonth() and set the Days to 1.

**_nextWurmDayinWeek()**
If this Function is triggered, the Calendar calculate:
current WeekDay= last WeekDay +1
            
and check if we are under 7 WeekDays, when we reach 7 WeekDays
trigger the function _nextWurmWeekInMonth() and _nextWurmWeekInYear() and set the WeekDays to 0. 
Notice: 7 WeekDays means real 8 WeekDays, its for TextArrays handle better.

**_nextWurmWeekInMonth()**
If this Function is triggered, the Calendar calculate:
current WeekinMoth= last WeekinMonth +1
            
and check if we are under 5 WeekinMonth, when we reach 5 WeekinMonth
set the WeekInMonth to 1.

**_nextWurmWeekInYear()**
If this Function is triggered, the Calendar calculate:
current WeekinYear= last WeekinYear +1
            
and check if we are under 49 WeekinYear, when we reach 49 WeekinYear
set the WeekInYear to 1.


**_nextWurmMonth()**
If this Function is triggered, the Calendar calculate:
current Month= last Month +1
and check if we are under 13 Month, when we reach 13 Month
trigger the function _nextYear() and set the Month to 0.

**_nextWurmYear()**
If this Function is triggered, the Calendar calculate:
current Year= last Year +1

** _nextOverall(what) **
internal Controller for doing some CalendarWorks
controlls some internal Calculations by an External Function


It follows the external Functions...


**realToWurm(rs)**
rs means realseconds,
can also handle all other time-related values
used to calculate RealSeconds in Wurmseconds
and give the (float) WurmSeconds back;

**wurmToReal(ws)**
ws means wurmseconds,
can also handle all other time-related values
used to calculate WurmSeconds in Realseconds
and give the  RealSeconds back;

**getApiName()**
Returns a String: the api Name

**getApiVersion()**
Returns a String: the api Version


**getWurmDay()**
returns a Integer: The current WurmDay in Month.
values 1-28


**getWurmDayofYear()** 
returns a Integer: The current WurmDay in Year.
Values 1-??

**getWurmTimeString()**
returns a String: The content of Stats-XML getted Wurmtime-Tag.

**getWeekDay()**
returns a Integer: The current Day of Week.
Values (0-6)


**getWeekDayName()**
returns a String: The Name of current Day of Week.


**getTime()**
returns a String: HH:MM - the current Hours and Minutes of the current WurmDay.
like 1:1 or 1:12

**getWurmMonth()**
returns a Integer: the current Month Number (1-12)

**getStarfall(month=0)**
returns the MonthName (Starfall) of a Wurm Month, given by month-variable
the parameter should be a valid month between 1-12.

**getYear()**
returns the internal integer for current Wurm Year.


**getYearWeek()**
returns the internal integer for current week  of Wurm Year.


**getMonthWeek()**
returns the internal integer for current week  of Wurm Month.


**getMonthWeek()**
returns the internal integer for current week  of Wurm Month.


**setWurmDateFromServerParsed(dn,w, sf,y)**
set the internal Date. (void)
dn=Day Name, should be a String. The DayName of the CurrentDay
w =week, should be a integer (1-4) of the current WurmWeek.
sf =Starfall, should be a valid Starfall Name current WurmMonth.
y =Year, should be a valid Year current WurmDate.

getTickTime() 