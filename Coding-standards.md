Om ervoor te zorgen dat je netjes code schrijft en niet domme fouten maakt heb ik een coding plan opgesteld. Dit zorgt er ook voor dat andere mensen beter je code kunnen lezen.

## HTML
-Semantisch coderen en divs alleen gebruiken vormgeving

-Duidelijke benaming voor classes etc om het begrijpelijker te maken

## CSS
-Dezelfde color codes gebruiken

-Spaties neerzetten na :

-Code zoveel mogelijk in volgorde zetten van header naar footer

-Zoveel mogelijk gebruik maken van EM

-Fallback properties voor oude browsers

## JAVASCRIPT
-Schrijven in single quotes niet dubbel quotes

-Alleen const of var gebruiken niet beide

-Kleine letters declerations

-Of overal ; aan het einde of nergens

## Refractoring

**Om de namen wat duidelijker te maken heb ik const percentage veranderd naar percentageLikes zodat mensen weten dat het over de like ratio gaat.**

```
const percentageLikes = (likes / total) * 100;
```
naar
```
const percentageLikes = (likes / total) * 100;
```


**Om consistent te zijn heb ik de 'var' veranderd naar een 'const' aangezien ik overal const gebruik. Dit komt wat netter over voor de lezer.**

```
var bar = document.getElementById('bar');
```
naar
```
const bar = document.getElementById('bar');
```

**Ik had nog wat onduidelijke code staan dus dat heb ik ook aangespast**

```
const cursor = db.collection('likesdislikes').find().toArray(function (err, results) {
console.log(results);
```
naar
```
cursor = db.collection('likesdislikes').find().toArray(function (err, results) {
```

**Ik heb de naam van mijn function verbeterd aangezien deze een beetje obscuur is al heb je niet eerder in dit bestand gewerkt. Ik heb de naam duidelijker gemaakt.**

```
function bar()
```
naar
```
function calculateBar()
```

**Ik had nog wat dubbele code staan op een plek die ik weggehaald hebt.**

```
let likes = 0,
        dislikes = 0;
        const total = likes + dislikes;

 const total = likes + dislikes;
```
naar
```
let likes = 0,
        dislikes = 0;

 const total = likes + dislikes;
```