In deze klasse worden de vragen opgeslagen van landen.

## Variabelen
In de variabelen wordt bijgehouden welke vragen correct zijn beantwoord. Daarnaast wordt onder andere ook bijgehouden bij welke vraag de speler nu is.

## Constructor
Aan `countryController` wordt 'gevraagd' in welk land de speler is. Op basis daarvan worden de correcte vragen en hints gekozen, die ook in de contructor zitten.

## Functies
### `increaseQuestionCounter()` (public)
Verhoogd de waarde van variabele `questionCounter` wanneer de functie aangeroepen wordt.

### `resetQuestionCounter()` (public)
Zet de waarde van `questionCounter` op `0`.

### `setQuestionBooleans()` (public)
Op basis van de `questionCounter`, worden de variabelen `question0`, `question1` en `question2` op `true` of `false` gezet.