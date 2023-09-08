# Funktioner

### Kontroller Kode
### ON Load
## InitApp()
# FetchLocationData()
Find personens lokation
Hvis lokation ikke kan findes => error()
Hvis person siger nej til popup => error()
Default lokation (Kbh)

# Fetch Data
Fetch fra vejrAPI, og brug den specifikke lokation (Hvis vi kan få personens lokation, bruger vi den. Hvis ikke bruger vi KBH)
Hent vejr for hver time, og hver dag(7 dage)
Hent temparatur, generalt og for hver time.
Hent vind styrke og retning, generalt og for hver time.
Hvis den ikke kan finde dataen => error()

# DataConversion()
Hent alt data oppe fra fetch
Send dataen videre til forskellige funktioner =>
MakeWeekData()
TimeTableFunction()
DailyView()
SpecificDayView()
SpecificDayViewTimeTable()

#Error Handling
Hvis der er en error, lav en error(), som bliver vist.





## BuildFirstView()

Bygger Firstview udfra currentViewTime, dayData, Weekdata og design oplæg fra XD handoff.
Skal bruge understøttende CSS classes.

viser disse data i disse komponenter:
Dag og dato komponentet

Sol op/ned-komponentet

Vejrtype komponentet med swipe-mulighed

Temperatur-komponentet

Vind-komponentet

Vejret de næste dage komponentet

location-komponentet med søgemulighed.

## SwipeDetection()

Et system af event handlers der kan detektere swipe og retning. 
Skal undersøges hvordan man gør.

## BuildLoadingScreen()

byg et view der fortæller brugeren at vi loader data

## InitApp()

Kalder buildLoadingScreen(), opdaterer myApp med dom elementet med id "myApp" og kalder MakeLocationData().

## MakeLocationData
opsnapper location og kalder FetchData().