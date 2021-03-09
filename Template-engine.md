
# Wat is een template engine
JavaScript template engines worden gebruikt bij het schrijven van grote js-clients of als template engine bij Javascript aan de serverzijde zoals Node.js waar ik het bijvoorbeeld voor gebruik. In plaats van de code rommelig te maken door HTML string concatenating gebruik je een template om de variabelen erin te plaatsen. Hieronder een voorbeeld hiervan:
```
<table>
 <tr>
   for each variable data in foo
    <td>${data}</td>
   end
 <tr>
</table>
```

## Handlebars
Handlebars heeft wat mindere editor support. Je kan bijvoorbeeld mindersnel dingen zoals auto-complete,syntax highlighting of error checking hebben. De syntax is er heel simpel en leesbaar.  

Voorbeeld van Handlebars:
```
<ExamplePart examplePage="/examples/builtin-helper-each-block" show="template"/>
```
Wordt dit:
```
<ul class="people_list">
  {{#each people}}
    <li>{{this}}</li>
  {{/each}}
</ul>
```
## Pug
Pug is heel open source en schijnt ook wel lekker te zijn. Maar mensen zeggen dat EJS wel beter is voor beginners dus daarom heb ik niet voor pug gekozen.

Voorbeeld van pug:
```
const pug = require('pug');

// Compile the source code
const compiledFunction = pug.compileFile('template.pug');

// Render a set of data
console.log(compiledFunction({
  name: 'Timothy'
}));
```

## EJS
Ik heb EJS gekozen omdat het best simpel is in omgang. Het opzetten ging me best gemakkelijk af en de templates linken in je bestand is ook niet moeilijk. Je typt de code in <% blablabla %>

https://stackoverflow.com/questions/9547028/what-is-a-template-engine