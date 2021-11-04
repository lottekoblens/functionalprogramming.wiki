## Functional programming

Functional programming is een programmeer paradigma, een coding style, een mindset en een trend.
In functional programming wil je alles met functies doen. Deze functies hebben een input en een output. Het is belangrijk om side effects te vermijden, dit houdt in dat de functie niet iets anders doet dan wat je met de input van die functie kan bereiken. Dus je gebruikt geen globale variabele, dan is de output van de functie afhankelijk van iets van buiten de functie. De functie is dan niet pure. Je wilt ervoor zorgen dat je functie alleen de input neemt om een output te genereren en die te returnen.

## .map
Met de methode map() wordt er een nieuwe array gemaakt. Deze array wordt gevuld met de resultaten van het aanroepen van een opgegeven functie voor elk element in de aanroepende array. Map verandert overigens niet de originele array.

## Object.defineProperty
Met de methode Object.defineProperty() kan je een nieuwe eigenschap definiëren op een object of je kan een bestaande eigenschap op een object wijzigen. Hierbij wordt het object dan geretourneerd. De methode Object.defineProperty() heeft drie parameters: object, property en descriptor. Object is het object waarvan je een eigenschap wilt wijzigen. Property is de naam van de eigenschap waarin het moet worden verandert. En de desciptor is als het ware de key die verandert moet worden. In het geval van mijn code, zoals hieronder te zien.

``` javascript
function changeKey(data) {
    // met behulp van een forEach verander ik de key van name in de array track naar nameSong
    data.tracks.track.forEach(track => {
       Object.defineProperty(track, 'nameSong', Object.getOwnPropertyDescriptor(track, 'name'));
        delete track.name;
    })
    console.log(data.tracks.track)
}
```

## Hoisting

Functies en variabelen zijn hoisted. Hoisted houdt in dat de declaratie van een variabele of functie naar het begin van de scope verplaatst wordt. Hierdoor wordt het mogelijk om een functie of variabele te gebruiken voordat deze gedeclareerd is. Het maakt dan niet uit of het gaat om een globale of lokale scope, bij beide wordt het naar de top van de scope verplaatst.

``` javascript
x = 10; 

elem = document.getElementById(“element”); 
elem.innerHTML = x;                     

var x; 
```

Zoals in de code te zien is, wordt de var pas onderaan de code gedeclareerd, maar wordt er bovenaan al een waarde aan meegegeven. De variabele wordt pas gedeclareerd nadat het al gebruikt is. Dit wordt dus mogelijk door hoisting.

Met let en const werkt het anders, ze worden als het ware wel naar de bovenkant van het blok verplaatst, maar ze worden nog niet geïnitialiseerd.

``` javascript

fiets = “Driewieler”;
let fiets;
```

Wanneer we bovenstaande code uitvoeren, krijg je een resultaat ReferenceError. Hoisting werkt hier dus niet.

Bij const gebeurt het volgende:

``` javascript
fiets = “Driewieler”; 
const fiets;
``` 

Wanneer deze code wordt gerund, vindt er een syntax error plaats waardoor de code simpelweg niet zal runnen. Bij const werkt hoisting dus ook niet.

## .filter

Met de methode filter() wordt een nieuwe array gemaakt met alle elementen die voldoen aan de voorwaarden van de geleverde functie. Dus alle elementen waarbij de functie true returned worden in de nieuwe array opgenomen. Met de methode filter() pas je dus de originele array niet aan, maar je stopt alles in een nieuwe array. 

## Return 

Ik heb nog om extra uitleg gevraagd over wanneer er een return wordt gebruikt. Robert heeft het me uitgelegd met een voorbeeld in codepen. Met return geef je iets mee. Dus als je de methode map() gebruikt, moet je een return gebruiken omdat er met map() een nieuwe array wordt aangemaakt. Hetgeen wat in die array komt moet dus worden meegegeven en dat doe je met een return.

```js
let random = 5;
let random2 = 5;

function randomFunctie (int) {
  return int * 2;
}

function randomFunctie2 () {
  random2 = random2 * 2;
}

random = randomFunctie(random);

console.log(random);


let array = [1,2,3,4,5];

let newArray = array.map(item => {
  return item * 2;
})

let newArray2 = array.forEach(item => {
  console.log(item);
})
```

## **Bronnen:**
* Recio, S. (2019, 21 augustus). Functional Programming in JavaScript: How and Why - Bits and Pieces. Medium. Geraadpleegd op 28 oktober 2021, van https://blog.bitsrc.io/functional-programming-in-javascript-how-and-why-94e7a97343b
* JSConf. (2016, 14 juni). Learning Functional Programming with JavaScript - Anjana Vakil - JSUnconf [Video]. YouTube. https://www.youtube.com/watch?v=e-5obm1G_FY
* MDN Web Docs. (2021, 13 september). Array.prototype.map() - JavaScript | MDN. Geraadpleegd op 2 november 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map?retiredLocale=nl
* W3Schools. (z.d.). JavaScript Array map() Method. Geraadpleegd op 2 november 2021, van https://www.w3schools.com/jsref/jsref_map.asp
* W3 cub Docs. (z.d.). Object.defineProperty - JavaScript - W3cubDocs. Geraadpleegd op 2 november 2021, van https://docs.w3cub.com/javascript/global_objects/object/defineproperty
* MDN. (2021, 28 maart). Hoisting - Woordenlijst | MDN. Geraadpleegd op 02 november 2021, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting
* w3schools. (z.d.). JavaScript Hoisting. Geraadpleegd op 02 november 2021, van https://www.w3schools.com/js/js_hoisting.asp
* Javascript return statement inside filter function, get uniques. Why code works? (2017, 30 maart). Stack Overflow. Geraadpleegd op 3 november 2021, van https://stackoverflow.com/questions/43114079/javascript-return-statement-inside-filter-function-get-uniques-why-code-works
* MDN Web Docs. (2021b, november 1). Array.prototype.filter() - JavaScript | MDN. Geraadpleegd op 3 november 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter?retiredLocale=nl