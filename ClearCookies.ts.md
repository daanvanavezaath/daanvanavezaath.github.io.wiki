In dit bestand wordt functionaliteit toegevoegd om cookies te wissen.

## Variabelen
Dit bestand kent één variabele, genaamd `cookie_id`. Dit is een ID van een element op de pagina `index.html`.

## Contructor
In de contructor wordt de functie `clear_cookies()` aangeroepen.

## Functies
### `clear_cookies()` (public)
Aan het element gevonden door `cookie_id` wordt een `eventListener` toegevoegd. Als er op het element geklikt wordt, wordt om bevestiging gevraagd voor het wissen van de cookies `passed` en `name`.

Wanneer er bevestiging wordt gegeven, wordt de cookie `name` verwijderd en `passed` wordt geleegd, maar niet verwijderd. De verlopingsdatum is 366 dagen vanaf het moment dat de cookie gezet werd. Vervolgens wordt de pagina na 100 milliseconden herladen.

Wanneer er geen toestemming wordt gegeven, wordt er niets gedaan.