In `keyHandler.ts` wordt bijgehouden wat er op het toetsenbord wordt ingedrukt.

## Variabelen
Variabele `keyPressed` wordt gebruikt om de ingedrukte toets in op te slaan.

## Constructor
De constructor is leeg.

## Functies
### `runKeyHandler()` (public)
Voegt een `eventListener` toe aan `window`. Bij het indrukken van een toets, wordt de functie `keyPressedHandler()` uitgevoerd en wordt variabele `keyPressed` op `null` gezet.

### `keyPressHandler()` (public)
Door middel van meerdere `if`-blokken wordt aan een toetsindruk de bijbehorende waarde gegeven aan `keyPressed`.

### `resetKeys()` (public)
Zet de waarde van `keyPressed` op `null`.