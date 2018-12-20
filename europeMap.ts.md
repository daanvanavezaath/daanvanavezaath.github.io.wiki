Door middel van dit bestand wordt een SVG gemaakt van Europa. Verder worden de landen niet behorende bij het continent in het wit getekend.

## Benodigdheden
Het bestand is afhankelijk van [RaphaëlJS](http://dmitrybaranovskiy.github.io/raphael/) om de kaart te tekenen. Deze staat in de map `lib`.

## Beschrijving
Als eerste worden een aantal variabelen gedefinieerd. Hier vallen onder andere de hoogte en breedte van de kaart, animatiesnelheid en vaste stijlen voor de verschillende categorieën onder.

Vervolgens wordt de kaart getekend. Er wordt begonnen met de zeeën, daarna de landen van Europa, Rusland (door middel van een andere manier) en meren. Als laatste worden de landen buiten Europa getekend.

Als laatste worden de stijl en eventuele `eventListener`s toegepast.

## Overige
Bij het toekennen van de stijl en `eventListener`s, worden bij de Europese landen de animatie toegekend, evenals een `console.log()`. De functie die de console-uitvoer meegeeft aan een land, kan worden aangepast zodat deze een vragenscherm of iets dergelijks toont.
