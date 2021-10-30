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

In de ochtend kregen we uitleg over chaining en cleaning. Dit ben ik toen zelf gaan toepassen in mijn eigen code. Ik had eerst drie functionaliteiten in één functie geplaatst en na de uitleg besefte ik dat dit niet goed was. Daar ben ik toen mee aan de slag gegaan en ik heb alle functionaliteiten ook hun eigen functie gegeven. Uiteindelijk heb ik toen één array in de console kunnen loggen, waarin mijn data die ik wil gaan gebruiken opgeschoond is.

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