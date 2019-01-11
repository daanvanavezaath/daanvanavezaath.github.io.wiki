In dit bestand wordt om de naam van de speler gevraagd.

## Variabelen
Het bestand heeft geen variabelen boven de constructor staan.

## Constructor
Wanneer de klasse `AskName` wordt aangeroepen, wordt de functie `save_name()` uitgevoerd.

## Functies
### `save_name()` (public)
Als eerste wordt de lokale variabele `name` gedefinieerd.

Hierna komt een `if`-blok. Als de cookie `name` niet gevonden kan worden, wordt er een invulveld getoond in een pop-up, waarna de cookie `name` wordt gemaakt met als waarde de tekst die is ingevuld in het invoerveld en met verlopingsdatum de huidige datum plus 366 dagen.

Wanneer de cookie wel gevonden kan worden, wordt er niets gedaan.