Ik zal de grotere stappen in mijn proces hier uitlichten met uitleg waarom ik bepaalde stappen heb ondernomen.

### Start

We startten met een dataset van de enquête die we aan het begin van het vak moesten invullen. Deze dataset moesten we gaan opschonen met behulp van functional programming. Dit was voor mij volkomen nieuw en daarom zeker in het begin ook erg lastig. 

Om de data binnen te halen heb ik een fetch gebruikt. Toen dat was gelukt ben ik gaan kijken naar wat ik wilde gaan opschonen. Ik vond de keys erg onhandig om te gebruiken, omdat het een lange vraag was die spaties bevatte. Dus ik ben als eerst de key gaan veranderen. Met onderstaande code is dat toen gelukt. 

``` javascript
fetch("data.json")
  .then(response => response.json())
  .then(json => {
    console.log(json);

    // console.log(json[2]['Wat is je favoriete windrichting?']);

    const objecten = Object.keys(json);
    const old_key = 'Wat is je favoriete windrichting?';
    const new_key = 'windrichting';
    const windrichtingen = [];

    for (let i = 0; i < json.length; i++) {
      if (old_key !== new_key) {
        Object.defineProperty(
          json[i],
          new_key,
          Object.getOwnPropertyDescriptor(json[i], old_key)
        );
        delete json[i][old_key];
        console.log(json[i].windrichting);
      }
    }
    for (let i = 0; i < json.length; i++) {
      windrichtingen.push(json[i].windrichting)
    }

  })
```

Toen kregen we uitleg over functional programming en werd me duidelijk dat je alles dus in functies moet zetten die een input en output hebben. Daar ben ik me meer in gaan verdiepen, zie daarvoor mijn [research](https://github.com/lottekoblens/functionalprogramming/wiki/Research).

Ik ben de methodes split() en toLowerCase() gaan toepassen om mijn dataset verder te gaan opschonen. Met split() heb ik alles na een spatie verwijdert en met toLowerCase() heb ik alle values van de key 'huisdieren' naar lowercase verandert. 

```js
const new_huisdieren = [];
        for (let i = 0; i < json.length; i++) {
          const split = huisdieren[i].split(" ", 1);
          new_huisdieren.push(split[0]);
        }
        console.log(new_huisdieren);

const new_huisdieren_lowercase = [];
        for (let i = 0; i < json.length; i++) {
          const lowercase = new_huisdieren[i].toLowerCase();
          new_huisdieren_lowercase.push(lowercase);
        }
        console.log(new_huisdieren_lowercase);
```

### Chaining & cleaning

Ik had eerst drie functionaliteiten in één functie geplaatst en na de uitleg over chaining en cleaning besefte ik dat dit niet goed was. Daar ben ik toen mee aan de slag gegaan en ik heb alle functionaliteiten ook hun eigen functie gegeven. Uiteindelijk heb ik toen één array in de console kunnen loggen, waarin mijn data die ik wil gaan gebruiken opgeschoond is.

```js
function dataOpschonen() {
  fetch("data.json")
    .then(response => response.json())
    .then(data => {

      // functie waarmee de vraag wordt omgezet in alleen een woord 'huisdier'
      function changeQuestionToWord(str) {
        const new_key = 'huisdier';
        const huisdieren = [];

        for (let i = 0; i < data.length; i++) {
          if (str !== new_key) {
            Object.defineProperty(
              data[i],
              new_key,
              Object.getOwnPropertyDescriptor(data[i], str)
            );
            delete data[i][str];
            huisdieren.push(data[i].huisdier)
          }
        }
        return huisdieren
      }

      // split na of zodat wanneer er hond of hamster is ingevuld, er alleen hond over blijft
      function removeEverythingAfterOf(str, newData) {
        const new_huisdieren = [];
        for (let i = 0; i < newData.length; i++) {
          const split = newData[i].split("of ", 1);
          new_huisdieren.push(split[0]);
        }
        return new_huisdieren
      }

      // zet alle antwoorden om naar lowercase
      function changeToLowercase(str, newData) {
        let new_huisdieren_lowercase = [];
        for (let i = 0; i < newData.length; i++) {
          let lowercase = newData[i].toLowerCase();
          new_huisdieren_lowercase.push(lowercase);
        }
        return new_huisdieren_lowercase
      }

      let dataWord = changeQuestionToWord('Wat is je favoriete soort huisdier?');
      let removedOf = removeEverythingAfterOf('huisdier', dataWord);
      let lowerCase = changeToLowercase('huisdier', removedOf);

      let cleanedData = [];

      for (let i = 0; i < data.length; i++) {
        cleanedData.push({
          huisdier: lowerCase[i]
        })
      }

      console.log(cleanedData);

    })

}

dataOpschonen();
```

Met deze code staat nog steeds niet alles in een eigen functie. Ik moet bijvoorbeeld de fetch ook in een eigen functie zetten, zodat het echt functional programming wordt. Daar ben ik mee gaan oefenen en met de data van de enquête ben ik dan tot onderstaande code gekomen.

```js
function dataOphalen() {
    fetch("data.json")
        .then(response => response.json())
        .then(data => {
            changeQuestionToWord(data)
            changeKey(data);
            return data
        }).then(cleanedData => {
            console.log(cleanedData)
        })
}

function changeQuestionToWord(data) {
    for (let i = 0; i < data.length; i++) {
        data[i]['Wat is je favoriete soort huisdier?'] = data[i]['Wat is je favoriete soort huisdier?'].toLowerCase();
        console.log(data[i]['Wat is je favoriete soort huisdier?'])
    }
}
```

### API

Toen was het zover dat we een API moesten gaan gebruiken. Ik heb gekozen voor de API van Last FM. Uit deze API kan ik data halen over muziek. Ik ben de data gaan inladen met fetch. De code van week 1, heb ik in een folder 'week 1' geplaatst, zodat de code nog wel terug te vinden is.

```js
function dataOphalen() {
    fetch("http://ws.audioscrobbler.com/2.0/?method=geo.gettoptracks&country=netherlands&api_key=f2ab12a57fcca396592451123c0c3ba1&format=json")
        .then(response => response.json())
        .then(data => {
            EverythingToLowerCase(data)
            console.log(data)
            return data
        }).then(cleanedData => {
            console.log(cleanedData)
        })
}

dataOphalen();
```

Hierna ben ik data gaan verwijderen die ik niet ging gebruiken en ben ik een key aan gaan passen die voor mij niet duidelijk was. Er waren namelijk twee keys 'name'. Eentje was dan de naam van de artiest en de ander de naam van een nummer, dus ik ben de key van de naam van het nummer gaan aanpassen. Ik deed dit omdat ik een dataset wil hebben met alleen data die ik ga gebruiken en waarbij ik ook makkelijk kan begrijpen wat er in de dataset staat en er dus nergens verwarring kan ontstaan. Dit heb ik gedaan met onderstaande code:

```js
const deleteUnusedData = data => {
    // gebruik forEach om te loopen over array track. Vervolgens verwijder ik de keys met hun value die ik niet nodig heb
    data.tracks.track.forEach(track => {
        delete track.image;
        delete track.mbid;
        delete track.streamable;
    });
}

const changeKey = data => {
    // met behulp van een forEach verander ik de key van name in de array track naar nameSong
    data.tracks.track.forEach(track => {
       Object.defineProperty(track, 'nameSong', Object.getOwnPropertyDescriptor(track, 'name'));
        delete track.name;
    })
}
```

Hierna heb ik de values van duration en listeners van een string naar een Integer omgezet, zodat ik hier later eventueel berekeningen mee kan doen. En ik heb alle objecten uit m'n dataset gehaald waarbij de duration gelijk was aan 0. Een nummer heeft namelijk altijd een duration die groter is dan 0 dus door de nummers eruit te halen die een duration hebben van 0 heb ik mijn dataset een weer verder kunnen opschonen. 

### Code voor oplevering

Dit is uiteindelijk de code die ik heb opgeleverd. Ik heb de peer review die ik heb gehad hierin verwerkt en de dataset opgeschoond. 

```js
const getData = () => {
    // using fetch to get data from API
    // the fetch returns a promise, which consists of an object of the response
    fetch("http://ws.audioscrobbler.com/2.0/?method=geo.gettoptracks&country=netherlands&api_key=f2ab12a57fcca396592451123c0c3ba1&format=json")
        .then(response => response.json())
        .then(data => {
            // pass data to the functions
            deleteUnusedData(data);
            changeKey(data);
            stringToInteger(data);
            sortDuration(data);
            return data
            // return data so you can pass the data to the next then
        }).then(cleanedData => {
            let filteredData = filterDurationZero(cleanedData);
            console.table(filteredData);
        }).catch(err => {
            // if something goes wrong, the error is displayed in the console
            console.error(err);
        })
}

const deleteUnusedData = data => {
    // use forEach to loop over array track. Then I delete the properties that I don't need
    data.tracks.track.forEach(track => {
        delete track.image;
        delete track.mbid;
        delete track.streamable;
    });
}

const changeKey = data => {
    // using a forEach to change the key from 'name' in the array track to 'nameSong'
    data.tracks.track.forEach(track => {
        Object.defineProperty(track, 'nameSong', Object.getOwnPropertyDescriptor(track, 'name'));
        // with the Object.defineProperty() method you can define a 
        // new property on an object or you can change an existing property on an object
        delete track.name;
    })
}

const stringToInteger = data => {
    data.tracks.track.forEach(track => {
        // convert string to Integer for listeners and duration
        track.listeners = parseInt(track.listeners);
        track.duration = parseInt(track.duration);
    })
}

const sortDuration = data => {
    // using sort to display object from highest duration to lowest duration
    // Sam Boot helped me with this code, he explained to me how it works and how I could use it
    data.tracks.track.sort((low, high) => high.duration - low.duration);
}

const filterDurationZero = data => {
    // remove objects whose duration equals to 0
    return data.tracks.track.filter(track => {
           return track.duration > 0;
        })
}

getData();
```