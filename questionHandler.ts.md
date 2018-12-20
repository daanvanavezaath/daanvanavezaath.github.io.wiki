# Beschrijving questionHandler.ts

***

## Doel
questionHandler.ts bevat de klasse questionHandler. Deze klasse is verantwoordelijk voor het inladen van de goede vragen voor ieder land door middel van arrays, het aanpassen en resetten van de questionCounter (dit is een counter die bijhoudt bij welke vraag de speler is) en het aanpassen van de question-variabelen zodat kan worden bijgehouden welke vragen wel of niet goed beantwoord zijn. 

***

## Functies
### increaseQuestionCounter 
Deze functie telt 1 bij de questionCounter wanneer deze wordt uitgevoerd.
### resetQuestionCounter
Deze functie zet de questionCounter terug naar 0. Dit is bijvoorbeeld wanneer een level is gehaald en het volgende level weer met de eerste vraag moet beginnen.
### setQuestionBooleans
Deze functie zet de question-variabelen om wanneer er een vraag goed is beantwoord.