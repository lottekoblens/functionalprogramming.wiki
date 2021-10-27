## Dag 1

Uitleg over tech track gehad, daarna enquête ingevuld. Daarvan kregen we een dataset en deze heb ik toen handmatig opgeschoond. Dit bleek alleen uiteindelijk niet helemaal de bedoeling te zijn geweest. 

## Dag 2
_Ochtend:_ We kregen eerst een recap van blok tech om hetgeen wat we daar hebben behandeld weer even op te frissen. 

_Middag:_ Werken aan het opschonen van de dataset, hierbij heb ik hulp gehad van Maylinn om de keys te veranderen.

## Dag 3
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
