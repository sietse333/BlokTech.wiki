## Progressive Enhancement
Progressive Enhancement is beginnen met een sterke kern en daar verbeteringen op blijven toepassen. Je moet met Progressive Enhancement beginnen met een functioneel systeem die alleen de basis web technologie gebruikt. Dit doe je omdat je dan altijd ergens hebt om op terug te vallen wanneer je project te complex wordt. Ook is dit goed voor oudere basis aangezien die altijd wel de meest basis web technologie bezitten.

![cake](https://github.com/sietse333/blokweb/blob/master/images/cake.png)

### Het bestaat uit 3 lagen. 
De eerste laag is semantisch correcte HTML. Dit zorgt ervoor dat alle browser dus ook de oude je site kunnen gebruiken. Verder zorgt het ervoor dat screenreaders de pagina goed kunnen scannen waardoor slecht ziende mensen ook je pagina kunnen gebruiken.

De tweede laag is net geschreven CSS. Met CSS style je je pagina om je het er netter uit te laten zien zodat mensen het fijner vinden om te gebruiken. 

De derde laag is JavaScript. Javascript zorgt ervoor dat functionaliteiten werken op je pagina. Dit is de final touch die je pagina perfect maakt voor je gebruiker.


## Context

Context is gerelateerd aan objecten. Het verwijst naar het object waartoe een functie behoort. Wanneer je in javascript "This" gebruikt, verwijst het naar het object waartoe de functie behoort. Deze functie werkt daarom wat anders dan de meeste in JavaScript.
 
Als je bijvoorbeeld binnen een functie zegt: "this.wheeltype", verwijs je naar de eigenschap "wheeltype", die behoort tot het object waartoe die functie behoort. Als het object "rim" een methode heeft die "bar" wordt genoemd en het vervolgens "This" wordt gebruikt in "bar", verwijst het naar "rim". Als de functie "bar" is uitgevoerd in het globale bereik, verwijst "This" naar het windowobject. Aangezien het windowobject het startpunt is van alle code.

`const ding = {`
  `naam = 'ding',`
  `sayName : function(){`
    `alert(this.name);`
  `}`
`}`

En wanneer je deze code zal runnen krijg je als antwoord 'ding'. Aangezien in de context van deze functie is dat waar this aan gelinked zal worden.



## Scope

## Hoisting

## Closure


## Bronnen
https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/