`Game.ts` is de hoofdklasse van het spel. Niet verrassend is deze klasse ook zeer groot (wellicht te groot?).

## Variabelen
In de variabelen worden verschillende standaardwaarden en dergelijke gedefinieerd, waaronder de video-url voor de video, het land, achtergrondmuziek, etc.

## Constructor
In de constructor wordt het land, het canvas, vragensysteem en dergelijke aangeroepen wanneer de klasse zelf aangeroepen wordt.

## Functies
### `pauseBackgroundMusic()` (private)
Pauzeert de achtergrondmuziek. Toont dit ook op het scherm.

### `drawSouvernirs()` (private)
Tekent de verschillende souvenirs op het scherm. Op basis van bij welke vraag de speler is, worden de souvenirs transparant of ondoorzichtig getekend.

### `gameScreen()` (private)
Tekent de blauwe rechthoeken op het scherm (één voor spelnaam, naam, geluidsstatus en land en één voor de vragen en antwoorden).

### `writeLevelAssets()` (private)
Op basis van in welk land de speler is, wordt de achtergrond gewijzigd en het poppetje getoond.

### `showQuestion()` (private)
Toont de vragen in het blauwe vragenrechthoek. Verder wordt ook getoond dat men de toets van het antwoord moet indrukken en de toetsen voor hints en video.

### `storeHint()` (private)
Slaat de hint van de vraag op.

### `showAnswers()` (private)
Toont de mogelijke antwoorden.

### `resetLevel()` (private)
Wanneer deze functie aangeroepen wordt, wordt het level opnieuw getekend.

### `checkForMute()` (private)
Controleert of de achtergrondmuziek aan of uit staat. Op basis daarvan wordt op het canvas gezet of de muziek aan of uit staat.

### `hideVideo()` (private)
Verbergt en pauzeert de video.

### `checkAnswer()` (private)
Op basis van de ingedrukte toets wordt een serie aan functies uitgevoerd in `if`-blokken.

Wanneer het totaalaantal beantwoorde vragen meer dan twee is, wordt het spel afgerond en wordt aan de cookie `passed` het land toegevoegd als dit land er nog niet aan toegevoegd is. Vervolgens wordt de speler doorverwezen naar `index.html`.

Mocht het aantal kruizen drie/levens nul zijn, wordt het spel ook beëindigd, maar wordt het land niet aan de cookie toegevoegd.

### `levelScreen()` (public)
Door het aanroepen van deze functie, worden de functies `canvas.Clear()` ([Canvas.ts](Canvas.ts)), `writeLevelAssets()`, `drawSouvenirs()`, `gameScreen()`, `showQuestion()`, `keyHandler.runKeyHandler()` ([keyHandler.ts](keyHandler.ts)), `showAnswers()`, `canvas.writeNameToRectangle()`, `canvas.writeCountryToRectangle()` en `life_handler.draw_lifes()` ([LifeHandler.ts](LifeHandler.ts)) uitgevoerd.

### `playedOutScreen()` (public)
Door het aanroepen van deze functie, worden de functies `canvas.Clear()` ([Canvas.ts](Canvas.ts)), `gameScreen()`, `writeLevelAssets()`, `drawSouvenirs()`, `canvas.writeImageFromFileToCanvas()`, `canvas.writeTextToCanvas()` en `life_handler.draw_lifes()` ([LifeHandler.ts](LifeHandler.ts)) uitgevoerd.

Verder wordt het geluid afgespeeld dat aangeeft dat het level behaald is en de achtergrondmuziek gestopt.

### `showVideo()` (public)
Toont de video.

### `videoScreen()` (public)
Toont het videoscherm. Hierin wordt ook de functie `showVideo()` aangeroepen.

### `hintScreen()` (public)
Toont het hintscherm.

### `video_source()` (public)
Retourneert de URL van de video.

## Overige
Buiten de klasse is een `eventListener` toegevoegd. Deze start de functie `init()` wanneer de pagina geladen is.

### `init()`
Deze functie start het spel, maar alleen als in de URL `index.html` _niet_ voorkomt.

Wanneer aan die voorwaarde voldaan is, wordt het spel gestart.