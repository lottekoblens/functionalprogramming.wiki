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