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
```
const ding = {
  naam = 'ding',
  sayName : function(){
    alert(this.name);
  }
}
```
En wanneer je deze code zal runnen krijg je als antwoord 'ding'. Aangezien in de context van deze functie is dat waar this aan gelinked zal worden.


## Scope
Scope heeft alles te maken met het zien van variabelen. In JavaScript gebeurd scope wanneer je functions gebruikt. Wanneer je bijvoorbeeld een const aanmaakt in een functie zal die const alleen zichtbaar zijn voor die functie en niet daar buiten. Maar wanneer je een functie in een functie hebt kunnen die de const wel zien en dit heet een Inscope. Functions kunnen variabelen zien die zijn gedeclared buiten hun en ze kunnen variabelen zien die zijn gedeclared in hun. Maar nooit degene die zijn gedeclared in andere functies. 

Je hebt twee verschillende soorten scopes in Javascript:

* Global scope
* Local scope

**Global scope**

```
// Code buiten de function kan yoMan OOK gebruiken

const TEST = "yo";

function testFunctie() {
 // Code hier kan TEST gebruiken
}
```
**Local scope**

```
// Code buiten de function kan yoMan NIET gebruiken`

function testFunctie() {
  const TEST = "yo";
// Code hier kan TEST gebruiken
}
 // Code hier kan niet TEST gebruiken
```
## Hoisting
Hoisting betekend in het nederlands letterlijk getakeld of omhoog gehesen. Dit is precies wat er gebeurd met hoisting in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden. Dit betekent dat men een functie of een variabele kan gebruiken vooraleer ze gedeclareerd is. Met andere woorden: een functie of een variabele kan geclareerd worden nadat ze al is gebruikt.

Hier een voorbeeld hoe dit werkt.
```
console.log(yo);
const yo = "hallo"
```
en als antwoord krijg je dan hallo. Maar dit hoort niet te werken want de variabele staat onder de log dus hij is nog niet aangemaakt. Maar dat is dus wat hoisting doet. Het gebruikt te variabele voordat hij gedeclareerd is. Dit werkt ook met functions. Hieronder een voorbeeld hoe ditzelfde principe bij een function wordt toegepast.
```
yo(); 

function yo() {
  console.log("hallo");
}
```
Als antwoord krijg je nu hallo ook al roep je de functie aan voordat hij gemaakt is.

## Closure
Eerder werd al met scope gezegd dat inner functions wel toegang hebben tot variabelen in een function. Dit heet closure. Closure zorgt ervoor dat inner functions toegang hebben tot de variablen van outerfunctions. Hier onder een voorbeeld van Lexical scoping.
```
function grootteFunction() {
  const name = 'Test';
  function kleineFunction() { 
    alert(name); // 
  }
  kleineFunction();
}
grootteFunction();
```
Hier zie je dat er een variabele wordt aangemaakt in de outer function genaamd 'grootteFunction'. Maar hij wordt gebruikt in de innerfunction genaamd 'kleineFunction'. 

### closure voorbeeld
```
function grootteFunction() {
  const name = 'Test';
 function kleineFunction() {
    alert(name);
  }
  return kleineFunction;
}

const grootteF  = grootteFunction();
grootteF ()
```
Deze code zal precies hetzelfde werken als het voorbeeld hiervoor. Het verschil is dat de inner function 'kleineFunction' wordt geretourneerd uit de buitenste functie voordat deze wordt uitgevoerd.

## Bronnen

Progressive Enhancement: What It Is, And How To Use It? (z.d.). Smashing Magazine. Geraadpleegd op 9 maart 2021, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

What is Progressive Enhancement, and why it matters. (z.d.). freeCodeCamp.org. Geraadpleegd op 9 maart 2021, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

this - JavaScript | MDN. (z.d.). mozilla. Geraadpleegd op 9 maart 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this

What is the difference between scope and context in JavaScript. (z.d.). Kevin Chisholm - Blog. Geraadpleegd op 9 maart 2021, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Hoisting - Woordenlijst | MDN. (z.d.). mozilla. Geraadpleegd op 9 maart 2021, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting

Closures - JavaScript | MDN. (z.d.). mozilla. Geraadpleegd op 9 maart 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures