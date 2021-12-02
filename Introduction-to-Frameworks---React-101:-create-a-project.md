Day 1: 

Create React App: 

Voordat ik ging beginnen met coderen, was ik op de eerste dag vooral van plan om de react documentatie te lezen om de officiele website van react (getting started) [https://reactjs.org/docs/getting-started.html#try-react](https://reactjs.org/docs/getting-started.html#try-react)

Het eerste wat ik ging doen is mijn eerste react app maken dit heb ik gedaan volgens een stappenplan die op de react site staan uitgeschreven. 

1. Create React App

```jsx
npx create-react-app my-app

cd crypto-dashboard
```

Na het runnen van de eerste command installeerd node alle benodigde files en folders die nodig zijn om react te gebruiken, volgens  zorg ik ervoor dat ik in mijn app zit en heb ik de onnodige spullen uit de src folder verwijderd. 

2. npm run start

```jsx 
npm run start
```
Nu ik in de juiste folder zit (in mijn project folder) kan ik de ```npm run start``` in de terminal runnen zodat er een localhost opent waarin ik mijn project in de browser kan zien / dit wordt mijn developer environment. 

3. What is React? 

Na het runnen van de app besloot ik om niet gelijk te coderen maar om toch nog even door te lezen. Hier heb ik voor gekozen, omdat ik gelijk iets las over components hier heb ik wel is wat over gelezen maar nog nooit zelf toegepast. 

"React is a declarative, efficient, and flexible JavaScript library for building user interfaces. It lets you compose complex UIs from small and isolated pieces of code called “components” - React tutorial

Het komt er op neer dat de hele structuur van react bestaat uit components die visueel op het scherm gerenderd wordt, wat hier zo krachtig aan is, is dat react kiest welke components die wil laten zien op welk moment, als de data bijvoorbeeld veranderd dat re-renderd hij de components die moeten worden updated opnieuw dit gaat allemaal automatisch. 

Een voorbeeld van een react component is: 

```jsx 
class ShoppingList extends React.Component {
  render() {
    return (
      <div className="shopping-list">
        <h1>Shopping List for {this.props.name}</h1>
        <ul>
          <li>Instagram</li>
          <li>WhatsApp</li>
          <li>Oculus</li>
        </ul>
      </div>
    );
  }
}
```

De code in de render() functie lijkt om HTML maar is een speciele syntax genaamd jsx, jsx veranderd de code op de achtergrond naar een syntax die kan worden gelezen door javascript. 

JSX:
```jsx
render() {
    return (
      <div className="shopping-list">
        <h1>Shopping List for {this.props.name}</h1>
```

Maar wat er op de achtergrond gebeurt ziet er zo uit: 

```jsx
return React.createElement('div', {className: 'shopping-list'},
  React.createElement('h1', /* ... h1 children ... */),
  React.createElement('ul', /* ... ul children ... */)
);
```

Zoals je ziet is het veel makkelijker, om jsx te gebruiken doordat het zoveel op plain html lijkt, daarnaast is de superpower dat je gewoon javascript kan gebruiken in html/jsx, omdat het eigenlijk gewoon javascript is.

Het plan voor morgen is, om verder te gaan met het lezen van van de react documentatie en daarna het zelf uit te proberen. 


