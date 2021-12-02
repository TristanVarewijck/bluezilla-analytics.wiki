Day 2: 

Ik had gister al besloten om verder te gaan met de react documentatie te onderwerpen die ik graag wil aankaarten zijn: props, states en lifecycle na deze onderwerpen wil ik aan mijn eigen project beginnen :)) 

## Props

Bij het gebruiken van components komt een heel handige tool genaamd props. Props zijn eigenlijk variabelen die dynamische data kunnen bevatten. Als een prop bijvoorbeeld veranderd, dan wordt de component geupdated en de prop juist ingevuld. Een voorbeeld van een prop zie je hieronder: 

```  
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Sara" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);

```

Wat hierboven gebeurt is het volgende: <br> 

1. In de Welcome components wordt er een h1 returned met een prop value die op dit moment nog geen value heeft. 
2. Daarna wordt er een element gemaakt die wordt gekoppeld aan de component <Welcome/> in de tag wordt de prop value meegeven <Welcome name="Sara" />
3. Vervolgens wordt het element gerenderd en in de root geplaatst, in de root zal komen te staan: 
"Hello, Sara" 

## States

Dit onderwerp vond ik zelf heel lastig, tijdens het typen begreep ik het ook nog niet zo goed, toch begrijp ik er wel meer van dat hiervoor dus wil ik het wel even aankaarten. 

### Local state 

Als je bijvoorbeeld een clock hebt waarin de datum telkens moet veranderen voor die specifieke component dat is het belangrijk dat dit ook gebeurt. Dit kan je bereiken met het gebruik van een state je gebruikt een local state wanneer je methods gaan binden die moeten worden upgedate zoals het verkrijgen van een nieuwe data in een clock. Dit gaat als volgt in zijn werking:

```jsx 
class Clock extends React.Component {
  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```
1. Hierboven zie je een component die een clock presenteert. In de h2 moet een tijd komen die in de clock wordt gepresenteerd, dit werkt maar is niet dynamisch. 

```jsx 
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```
2. Hierboven wordt constructor(props) aangeroepen dit is vereist om een class state te maken oftwel local state. Hetzelfde geld voor super(props). 
Vervolgens wordt deze de waarde van state (this.state) gekoppeld aan een object die data: met de huidige datum bevat. 

Nu heb je een local state en hoef je deze dus niet aan een waarde te geven in de root, zoals we eerder hadden gedaan op deze manier: 

```jsx 
ReactDOM.render(
  <Clock date="new Date()"/>,
  document.getElementById('root')
);
```


NOTE: Conclusion: If you are writing a presentational component which doesn't have its own state or needs to access a lifecycle hook,use functional components otherwise use class components / voor de rest doet het beide hetzelfde.  

## Lifecycle 

"We want to set up a timer whenever the Clock is rendered to the DOM for the first time. This is called “mounting” in React.

We also want to clear that timer whenever the DOM produced by the Clock is removed. This is called “unmounting” in React."

```jsx
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }

  componentDidMount() {
    this.timerID = setInterval(
      () => this.tick(),
      1000
    );
  }

  componentWillUnmount() {
    clearInterval(this.timerID);
  }

  tick() {
    this.setState({
      date: new Date()
    });
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}

```

- De componentDidMount() functie runed wanneer de code erbinnen is gerenderd naar de DOM
- De componentWillUnmount() endigt de lifecycle van de componentDidMount() 
- Als laatst veranderen we de waarde van de state met setState als de ticker zodat de lifecycle van state weer opnieuw moet beginnen, omdat we interval gebruiken gebeurd dit proces om de 1 seconden. 



