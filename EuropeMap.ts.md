Door middel van dit TypeScript-bestand wordt de kaart van Europa getekend met behulp van de library [RaphaëlJS](http://dmitrybaranovskiy.github.io/raphael/) en een [group-plugin](https://github.com/george-i/RaphaelJS.group).

## Variabelen
Als eerste worden de variabelen gedefinieerd. Hieronder valt ook de initialisator van de kaart onder de noemer `new Raphael`.

## Constructor
Vervolgens wordt de constructor gedefinieerd. Hierin staat al het essentiële om de kaart te laten werken. Verder wordt ook de klasse `ClearCookies` aangeroepen. Hiermee worden cookies verwijderd als de speler opnieuw wilt beginnen.

## Functies
### `assign_countries()` (private)
Door middel van deze functie wordt aan de bij variabelen gedefinieerde objecten `european_countries`, `water` en `outside_europe` waarden toegevoegd. Deze worden later gebruikt om de kaart te tonen.

Alle waarden voor de sleutels bestaan uit SVG-paden. Hierdoor is de regellengte zeer lang.

### `draw_map()` (public)
In deze functie wordt de stijl van verschillende landengroepen als eerste gedefinieerd. Dit komt omdat blijkbaar de `for`-loop geen variabelen wilt die buiten de functie staan.

Vervolgens wordt de functie `assign_countries()` aangeroepen. Hierdoor worden de objecten gevuld die daarna gebruikt worden in de loop.

Onder de functieaanroep staat een array met landen die toegevoegd zijn (`added_countries`). Deze worden ook in de loop gebruikt.

In de `for`-loop die volgt, wordt als eerste bepaald of het land dat 'aan de beurt is', in `added_countries` staat. Wanneer dit zo is, wordt de variabele `added` op `true` gezet, anders op `false`. In het `if`-blok dat volgt, wordt, op basis van de waarde van `added`, het land grijs of wit ingekleurd.

Wanneer het land grijs moet worden ingekleurd, worden er een aantal `eventListener`s toegevoegd. Hierdoor kan er onder andere op geklikt worden en kan het van kleur veranderen als de muis erop staat. Verder wordt het attribuut `name` toegevoegd. Dit wordt later gebruikt bij `color_countries()`.

Omdat het origineel van de SVG Rusland op een andere manier heeft gedaan, wordt die ook op een andere manier toegevoegd.

Vervolgens komen de watermassa's en de landen buiten Europa. De landen buiten Europa worden ook wit ingekleurd.

### `color_countries()` (public)
Om de landen in te kleuren die al behaald zijn, worden cookies gebruikt. De cookies worden gezet door middel van een library genaamd [cookie.js](https://github.com/florian/cookie.js/blob/master/cookie.js).

Wanneer de cookie `passed` niet bestaat, wordt de cookie aangemaakt, maar zonder waarde. Verder vervalt de cookie over 366 dagen (en niet 365 vanwege schrikkeljaren). Vervolgens wordt de cookie gesplitst bij komma's.

Hierna wordt de variabele `country_color_passed` gedefinieerd als een variabele in de klasse. Hier geldt hetzelfde verhaal in `draw_map()`.

Vervolgens wordt er iedere 100 milliseconden alle landen ingekleurd die in de array `countries_passed` staan. Om te bepalen welk land welke kleur krijgt, wordt het attribuut `name` gebruikt. Vervolgens wordt het land ingekleurd wanneer het `fill`-attribuut de waarde `#cccccc` heeft (of hoofdletters veranderd naar kleine letters). Wanneer dit zo is, wordt het land ingekleurd op basis van de waarde beschreven in `country_color_passed`.

## Overige
Nadat de klasse gesloten wordt, wordt een `eventListener` gehangen aan `window`. Pas wanneer de pagina geladen is, wordt de functie `init()` uitgevoerd.

### `init()`
In deze functie wordt de klasse geladen. Echter, als eerste wordt gecontroleerd of `/game.html` in de URL staat. Wanneer dit zo is, wordt de kaart niet getekend, anders wel.

Wanneer de kaart getekend mag worden, wordt eerst door middel van de klasse `AskName` gecontroleerd of een cookie genaamd `name` bestaat. Daarna wordt wederom bepaald of de cookie `passed` bestaat (dit is een veiligheidsmaatregel). Als de cookie niet bestaat, wordt die gezet, waarna pas de kaart geladen wordt.

Als die cookie wél bestaat, wordt de kaart gewoon geladen.