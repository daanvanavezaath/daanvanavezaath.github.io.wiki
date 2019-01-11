In deze klasse wordt het aantal levens bijgehouden die de speler nog heeft.

## Variabelen
Als eerste wordt het canvas waarop getekend moet worden gedefinieerd. Vervolgens volgen het aantal levens (3), de locatie van een 'transparant leven' en een 'ondoorzichtig leven'.

## Contructor
De constructor bevat geen functieaanroepen of dergelijke.

## Functies
### `return_life()` (public)
Hiermee wordt de waarde van variabele `lifes` geretourneerd.

### `subtract_life()` (public)
Wanneer deze functie aangeroepen wordt, wordt de waarde van `lifes` met één gereduceerd wanneer de waarde ervan >0 is. Als de waarde `0` is, wordt een timer gestart die na 3 seconden teruggaat naar de kaart van Europa.

### `draw_lifes()` (public)
Op basis van de waarde van variabele `lifes` worden er transparante en ondoorzichtige levens (kruizen) getekend. Als de speler nog drie pogingen/levens heeft, zijn alle kruizen transparant, bij twee zijn twee transparant en één ondoorzichtig, etc. etc.