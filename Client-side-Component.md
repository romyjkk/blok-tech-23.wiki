# ES6

ES6 (ECMAScript 2015) is de nieuwste versie van JavaScript. Er zijn behoorlijk wat dingen aangepast. Hieronder heb ik er een aantal omschreven, waar ik ook gebruik van maak in dit project.

### Variables

**let** -> dit keyword zorgt ervoor dat je een variabele aan kunt maken binnen een block scope. Ook kun je dit variabele later weer veranderen als je wilt.
**const** -> dit keyword zorgt ervoor dat je een constant aan kunt maken. Deze kun je dus niet meer veranderen. Het zijn ook block scope variables.

### Arrow functions

Een arrow function ziet er, naar mijn mening, een stuk netter uit.

Oud:
```
var example = function(a, b) {
    return a * b;
}
```

Nieuw:
```
const example = (a, b) => a * b;
```

Zoals je kunt zien is het ook wat makkelijker om de code op 1 regel te schrijven. Dat zorgt natuurlijk voor minder regels aan code en het is leesbaarder.

### Promises

Een `Promise` object staat voor het uiteindelijke nakomen (of niet) van een asynchrone operatie en de resulterende waarde.

Voorbeeld vanuit de bron onderin:

```
const myPromise = new Promise(function (resolve, reject) {
// Producing code (kost wellicht wat tijd)

    resolve(); // als het succesvol is
    reject(); // als het niet succesvol is
});

// we wachten op een nagekomen Promise
myPromise.then(
    function(value) { // succesvol },
    function(error) { // error }
```

Ik gebruik dit zelf niet, omdat er een (voor mij) fijnere manier is:

### Async await

Dit is pas in een latere versie toegevoegd. `async` gebruik je om een asynchrone functie te declareren en `await` kan binnen de functie gebruikt worden om iets af te wachten. Het is promise-based, maar dan is het wat handiger te schrijven. Persoonlijk vind ik het ook een stuk makkelijker.

# Browser compatibility

Er zijn CSS regels die niet in alle browsers gebruikt kunnen worden.
Een handige website om te checken of, wat je toe wilt voegen, op alle browsers werkt is [Can I use](https://caniuse.com/).

Persoonlijk gebruik ik SCSS, maar dan bestaat er natuurlijk ook een CSS file, zodat de browser het kan lezen. Deze heb ik door [deze autoprefixer](https://autoprefixer.github.io/) gehaald, ik weet niet of dat de bedoeling is maar zo zou het voor meerdere browsers compatible moeten zijn. Een voorbeeld van een regel uit mijn CSS:

```
.matcher .matcher-slider figure {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  -webkit-box-orient: vertical;
  -webkit-box-direction: normal;
      -ms-flex-direction: column;
          flex-direction: column;
  -webkit-box-pack: center;
      -ms-flex-pack: center;
          justify-content: center;
  -webkit-box-align: center;
      -ms-flex-align: center;
          align-items: center;
  position: relative;
  width: 60%;
  max-width: 23rem;
  background: #000000;
  -webkit-box-shadow: 0px 4px 10px #000000;
          box-shadow: 0px 4px 10px #000000;
  border: none;
}
```

Wat een chaos!!!

Ik gebruik veel dingen die redelijk goed werken op veel browsers, zoals de Intersection Observer API, de Fetch API en flexbox.

# Wat heb ik beter gemaakt met CSS?

Ik heb ervoor gezorgd dat ik de applicatie zo toegankelijk mogelijk gemaakt.
Voor alle inputs en buttons die werken heb ik verschillende states toegevoegd, waaronder natuurlijk ook de `:focus` state.
Het ontwerp van de buttons zijn redelijk hetzelfde voor alle pagina's:

| Normaal | `:hover` | `:active` | `:focus` |
|:-------:|:--------:|:------:|:-----:|
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/cc13b6f3-1149-4c69-9883-7c9791b71e0a) | ![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/df95df44-818c-4f81-8175-383e6fd76eb7) | ![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/facd69dc-932c-4f6f-92aa-9fcb03d20af5) | ![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/be6c8f53-b889-4681-83df-c73bb07c737d)

Verder heb ik `alt` teksten toegevoegd bij plaatjes.

### Bronnen
* [ES6](https://www.w3schools.com/js/js_es6.asp)
* [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [Async Await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)