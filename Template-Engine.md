# Templating Engine 

Template engine wordt gebruikt voor server-side applicaties. Met behulp van template engines kun je dynamische HTML naar de client versturen. Wanneer er vanuit de klant een request wordt gedaan, wordt dit verstuurd naar de server. De server connect vervolgens met de database en haalt daar alle data op die er nodig is voor de request. Alle data wordt vervolgens terug gestuurd naar de server waardoor de server als een response de gewenste data kan tonen. 

In dit onderzoek wil ik drie verschillende template engines gaan onderzoeken. Ik zal de voordelen en nadelen per engine onderzoeken en benoemen. Vervolgens zal ik een van de drie kiezen om te gaan gebruiken voor mijn eigen applicatie. 

De drie die ik zal onderzoeken zijn Handlebars, EJS en Pug. 

## EJS

EJS wordt beschreven als een simpele templating taal die je als codeerder kan gebruiken om je HTML en JavaScript te scheiden van elkaar. 

| Voordelen| Nadelen |
|--------  | --------|  
|Het is makkelijk te beheren als je enige kennis hebt van JavaScript en CSS |Is niet te gebruiken als je    geen verstand hebt van JavaScript |
|EJS veranderd niks aan je code zelf nadat je je code hebt gerenderd. Het zal de fouten eruit halen en zelf markeren in je code zodat je het zelf kan aanpassen. |	EJS maakt geen gebruik van blocks. |
| Je wordt makkelijk genavigeerd naar de errors die in je code zit. Hierdoor kun je ze gemakkelijk fixen.|


## Pug 

Pug, die ook wel Jade genoemd wordt, is een node template engine. Het is vooral populair door het gebruik van een leesbare en geordende syntax. 

| Voordelen | Nadelen |
| --------- | --------- |
| Het is makkelijk leesbaar.| Je kan stukjes van internet niet copy/pasten door de syntax van Pug. |
| Je kan JavaScript direct in de code typen. |	Error gevoelig en moeilijk terug te vinden in de code.
| Met Pug kun je gebruik maken van markdown in de template zelf. Het zal uiteindelijk uitkomen als een verzorgde html pagina. | Pug vindt het niet fijn als je tabs en whitespace door elkaar gebruikt en zal je code niet omzetten naar HTML.|

## Handlebars 

Handlesbars beschrijft zichzelf als een krachtige en effectieve template engine die zonder enige frustratie te gebruiken is. 

| Voordelen | Nadelen |
| --------- | ------- | 
| Duidelijke en overzichtelijke syntax. | In Handlebars wordt er nog steeds gebruik gemaakt van   standaard HTML. Dit zal niks verbeteren qua leesbaarheid of snelheid. |
| Met handlebars kun je gemakkelijk connectie met variabelen maken die in je applicatie zitten. | 	Het wordt niet door veel editors ondersteund waardoor auto-complete en error checking niet ondersteund worden. |
| Kan gebruikt worden voormeerdere programmeertalen zoals Javascript. |	De documentatie is niet altijd duidelijk geschreven. |



De template engine die ik heb gekozen om te gebruiken is handlebars. De grootste reden waarom ik deze engine heb gekozen is omdat deze ons werd aangeraden door onze docent en grotendeels van de studenten deze engine gebruikt. Verder heeft het een duidelijke syntax, ik kan gemakkelijk het combineren met de rest van mijn code. Dat zal heel bruikbaar zijn aangezien ik data vanuit andere codes ophaal om vervolgens in de browser te implementeren. Als laatst werd er als nadeel benoemd dat er standaard HTML wordt gebruikt. Ik vind dit zelf niet zo’n punt aangezien ik coderen heb aangeleerd. Pug is een engine die ik niet zal gebruiken omdat error gevoelig is en niet makkelijk terug te vinden is. EJS is de engine die ik als tweede keus zou zetten maar ik zou die notaties in mijn code niet fijn vinden om mee te werken. 



## Bronnen:

-	https://stackoverflow.com/questions/16513168/what-are-the-pros-and-cons-of-both-jade-and-ejs-for-node-js-templating
-	https://www.slant.co/options/181/~handlebars-js-review
-	https://www.slant.co/options/184/~ejs-review
-	https://www.slant.co/options/185/~pug-jade-review
-	https://handlebarsjs.com
-	https://ppsakhadeo.com/the-good-the-bad-and-the-ugly-of-pug-template-engine/
