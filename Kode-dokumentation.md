# Funktioner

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