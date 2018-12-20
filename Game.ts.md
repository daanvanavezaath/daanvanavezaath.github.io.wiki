# Beschrijving Game.ts

***

## Doel
Game.ts bevat de klasse Game. Deze klasse is verantwoordelijk voor de aansturing van de gehele game.

***

## Functies
### drawSouvenirs
Deze functie controleert de question-booleans uit de questionHandler. Wanneer er een vraag goed beantwoord is, wordt er een boolean true. Deze functie schrijft vervolgens een souvenir naar het gamescherm.
### gameScreen
Deze functie rendert de globale objecten voor de game.
### writeLevelAssets
Deze functie rendert de globale objecten voor een level.
### showQuestion
Deze functie toont de vraag op het scherm.
### showAnswers
Deze functie toont de beschikbare antwoorden onder de vraag op het scherm.
### resetLevel
Deze functie reset het gehele levelscherm.
### checkAnswer
Deze functie controleert het antwoord en onderneemt stappen op basis van het antwoord.
### levelScreen
Deze functie rendert het complete levelscreen. In deze functie worden bijna alle bovenstaande functies aangeroepen.
### createCookieInfo
Deze functie genereert alle informatie die met cookies te maken heeft. Tot nu toe is dat de datum wanneer de cookie vervalt (7 dagen na de aanmaakdatum)
### playedOutScreen
Deze functie genereert het scherm dat de speler te zien krijgt zodra het level is uitgespeeld.
### showVideo
Deze functie roept de functie videoScreen aan.
### videoScreen
Deze functie rendert het complete videoscherm.
