## Week 1

### Dag 1

Uitleg over tech track gehad, daarna enquête ingevuld. Daarvan kregen we een dataset en deze heb ik toen handmatig opgeschoond. Dit bleek alleen uiteindelijk niet helemaal de bedoeling te zijn geweest. 

### Dag 2
We kregen eerst een recap van blok tech om hetgeen wat we daar hebben behandeld weer even op te frissen. 
Daarna zijn we gaan werken aan het opschonen van de dataset met behulp van functies in JavaScript. Ik liep tegen het probleem aan dat ik niet wist hoe ik de keys zou kunnen veranderen. Maylinn had dit wel voor elkaar gekregen en die heeft mij toen uitleg gegeven over hoe je het zou kunnen doen. Met onderstaande code heb ik het uiteindelijk voor elkaar gekregen:

```javascript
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
```

### Dag 3
Na dag 2 had ik deze code:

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

Toen kregen we uitleg over functional programming en werd me duidelijk dat je alles dus in functies moet zetten die een input en output hebben. En ik heb er toch voor gekozen om een visualisatie over favoriete huisdieren te maken in plaats van over de windrichtingen. Ik denk namelijk dat ik met de favoriete huisdieren meer ideeën voor een visualisatie kan bedenken.

Ik ben gaan kijken hoe .split() en .toLowerCase() werken en heb dit toegepast op mijn code.
Met .split kan je een string als het ware afbreken na bijvoorbeeld een spatie. Tussen de haakjes staan de seperator (in dit geval een spatie) en het limit (in dit geval 1). Hiermee geef ik aan dat de string moet worden gesplit, maar door het limit wordt alles wat na de spatie staat niet meer meegenomen. Dus niet meer opgeslagen in de nieuwe array.

``` javascript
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

### Dag 4

In de ochtend kregen we uitleg over chaining en cleaning. Dit ben ik toen zelf gaan toepassen in mijn eigen code. Ik had eerst drie functionaliteiten in één functie geplaatst en na de uitleg besefte ik dat dit niet goed was. Daar ben ik toen mee aan de slag gegaan en ik heb alle functionaliteiten ook hun eigen functie gegeven. Uiteindelijk heb ik toen één array in de console kunnen loggen, waarin mijn data die ik wil gaan gebruiken opgeschoond is. Ik heb wel veel moeite gehad om dit voor elkaar te krijgen en was op een gegeven moment even mijn motivatie kwijt om het te blijven proberen. Maar na even een rondje te hebben gelopen en te hebben overlegt met Suus over hoe ik het kon aanpakken, ben ik weer verder gegaan. Uiteindelijk is het dan ook gelukt. De tip die ik van Suus heb gekregen is dat ik hetgeen wat ik wil bereiken in allemaal kleine stapjes moet opdelen, zodat ik voor mezelf een duidelijk overzicht heb van welke functionaliteiten er moeten komen.

``` javascript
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

### Dag 5

Ik heb vandaag even met Suus gesproken en zei vertelde mij dat het beter was als ik alles echt in losse functies zou plaatsen. Hierdoor wordt de code echt modulair en dat is wat we voor elkaar moeten krijgen. Hier ben ik toen mee aan de slag gegaan. Ik heb de fetch in een eigen functie geplaatst in plaats van dat ik deze functie gebruikte om mijn andere functies in te plaatsen. Ook ben ik echt gaan kijken naar wat ik voor elkaar wil krijgen en in welke stappen ik dat kon opdelen. Zodat ik mijn functies echt maar één ding ga laten doen. 

``` javascript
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

## Week 2

### Dag 1

Ik ben op zoek gegaan naar een API. Er was een link gestuurd naar een website waarop populaire API's stonden, hierop heb ik gekeken en heb ik een API uitgezocht waar ik ook een leuke visualisatie mee kan maken. Ik heb de API 'Last FM' gekozen. Dit is een API waar er veel data over muziek beschikbaar is. Toen ben ik gaan kijken hoe ik de data kon gaan gebruiken, dus hoe haal ik de data binnen. Ik wilde dit weer met een fetch gaan doen, maar het werd mij vanuit de documentatie niet helemaal duidelijk hoe ik dit moest aanpakken. Suus heeft me toen even op weg geholpen door me een voorbeeld van haar te laten zien, zodat ik een beetje wist hoe ik het moest doen. Daar ben ik toen mee aan de slag gegaan en met de code die je hieronder ziet, heb ik de data kunnen inladen.

``` javascript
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

### Dag 2

Vandaag ben ik verder gegaan met de API data. Ik ben data gaan verwijderen wat ik niet nodig heb en ik ben een key gaan veranderen om mijn dataset voor mezelf overzichtelijker te maken. Ik heb me verdiept in een forEach en ben dit gaan toepassen in mijn functies. Verder ben ik ook gaan uitzoeken hoe ik een key kon gaan aanpassen. Dit moest met een Object.defineProperty. Ik begreep niet goed hoe dit werkt, dus ik ben daar [research](https://github.com/lottekoblens/functionalprogramming/wiki/Research) naar gaan doen. Ik merkte dat ik met Sam goed kon overleggen als ik ergens niet uitkwam en andersom was dat hetzelfde. Daarom zijn we bij elkaar gaan zitten. We hebben allebei nog weinig ervaring met JavaScript, maar kunnen elkaar soms wel helpen door gewoon even mee te kijken en te overleggen. 

``` javascript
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

### Dag 3

Vandaag ben ik verder gegaan met de API data. Ik heb de values van duration en listeners van een string naar een Integer omgezet. En heb alle objecten uit m'n dataset gehaald als de duration gelijk was aan 0. Een nummer heeft namelijk altijd een duration die groter is dan 0 dus door de nummers eruit te halen die een duration hebben van 0 heb ik mijn dataset een beetje kunnen opschonen. Verder ben ik veel bezig geweest met de documentatie en het in orde maken van m'n readme en wiki.

``` javascript 
const stringToInteger = data => {
    data.tracks.track.forEach(track => {
        // zet string om naar Integer voor listeners en duration
        track.listeners = parseInt(track.listeners);
        track.duration = parseInt(track.duration);
    })
}

const filterDurationZero = data => {
    // verwijder objecten waarvan de duration = 0
    return data.tracks.track.filter(track => {
           return track.duration > 0;
        })
}
```

### Dag 4

Vandaag heb ik de laatste dingen aan mijn code toegevoegd en aangepast. De code comments staan erbij en data is goed opgeschoond. Daarnaast heb ik mijn documentatie verder afgemaakt.
Uiteindelijk is dit mijn code geworden:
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

## Peer review

* Houdt Nederlands of engels aan in je code, op dit moment is het een combinatie. Liefst Engels
* Console.log in je productie code (haal deze weg voor de beoordeling).
* Je gebruikt camelCasing en underscores in je code. Probeer 1 stijl aan te houden.
* Probeer je code te moduleren (functions in een 'modules map'), als je daar nog de tijd voor hebt.
* README kan wat uitgebreider en meer specifiek.

### Aanpassingen naar aanleiding van feedback:
* Alles in Engels gezet.
* Console.log moet wel blijven staan, omdat daar mijn opgeschoonde data in getoond wordt.
* Ik gebruik alleen nog camelCase.
* Ik heb geen tijd gehad om mijn code te moduleren, dus dit heb ik niet toegepast.
* README heb ik nog uitgebreid.