## Data verzamelen

In de eerste week heb ik gewerkt met de dataset die we hebben gekregen na het invullen van de enquête.

De tweede week moesten we een API gaan zoeken. Ik heb gekozen voor de API van Last.fm. Uit deze API kon verschillende data worden verzameld. Ik heb gekozen om de data van de populairste nummers van de laatste week in Nederland te gebruiken.

## Data opschonen

### Voor het opschonen van de data heb ik verschillende methodes gebruikt:

Uitleg over de methodes is terug te vinden in mijn [research](https://github.com/lottekoblens/functionalprogramming/wiki/Research).

* Fetch() voor het binnenhalen van de data.
* ForEach() om over verschillende arrays te loopen en daarmee dingen kunnen aanpassen, zoals een key. En ik heb bepaalde properties verwijdert met behulp van een forEach(). 
* Object.defineProperty() voor het aanpassen van een key.
* Sort() voor het sorteren van mijn data op basis van de duration van een nummer.
* Filter() om de objecten te verwijderen waarvan de duration gelijk is aan 0. Een nummer moet namelijk een duration heb die groter is dan 0, anders is er namelijk niks om af te spelen.

Verder heb ik de functie parseInt() gebruikt om strings die in mijn objecten stonden om te zetten naar Integers.