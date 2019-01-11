In deze klasse staat functionaliteit om het spel te tonen.

## Variabelen
De variabelen `canvas` en `ctx` worden beide als _readonly_ gedefinieerd, met hun type erachter.

## Constructor
Wanneer de klasse wordt aangeroepen, moet in de klasseaanroep het canvaselement worden gespecificeerd, bijvoorbeeld met `document.getElementById("canvas")`.

Verder worden algemene canvaseigenschappen hier ook gedefinieerd.

## Functies
### `Clear()` (public)
Hiermee wordt het canvas gewist.

### `writeTextToCanvas(params)` (public)
Hiermee wordt text geschreven naar het canvas.

### `getWidth()` (public)
Retourneert de breedte van het canvas.

### `getHeight()` (public)
Retourneert de hoogte van het canvas.

### `writeImageFromFileToCanvas(params)` (public)
Tekent een afbeelding op het canvas wanneer deze geladen is.

### `drawRectangleToCanvas(params)` (public)
Tekent een rechthoek op het canvas.

### `writeNameToRectangle(params)` (public)
Schrijft de naam van het spel en de waarde uit de cookie `name` naar de rechthoek.

### `writeCountryToRectangle(params)` (public)
Schrijft de naam van het land naar de rechthoek. Tekst hiervoor wordt pas ingevuld in `Game.ts`.

### `writeCloseButtonToCanvas()` (public)
Schrijft de tekst om het hint- en videoscherm te sluiten naar het canvas.