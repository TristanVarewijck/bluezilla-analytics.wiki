Day 4: 

Voordat ik met d3 ging beginnen ben ik toch bezig geweest met het maken van mijn routes omdat dit best te doen leek. 

Ik heb zelf opgezocht hoe dit in zijn werking gaat en ik vind het heel goed hoe react dit doet. Ik heb zelf met express.js gewerkt en dat is een stuk ingewikkelder dat react. Dus dat is eigenlijk wat mij direct opviel. Mijn routes heb ik als volgt neergezet: 

## Routes

```jsx 
function App() {
  return (
    <Router>
      < div className="App" >
        <Header />
        <div className='content'>
          <Routes>
            <Route className='homeRoute' path="/" element={<Home />} />
            <Route className='marketRoute' path="/market" element={<Market />} />
          </Routes>
        </div>
        <Footer />
      </div>
    </Router>
  );
}

```

Ik heb in mijn app.js waar al mijn content ligt gebruik gemaakt van speciale methods/properties of functies die ingebouwd zitten in react. 

1. Eerst maak ik een router. 
2. En in de router maak ik twee routes die naar de pagina's leid, deze routes pakken eigenlijk een soort van properties die mijn home-pagina bevat en de tweede pagina genaamd: Market. 

Vervolgens heb ik nogmaals geprobeerd om mijn d3 chart in te laden dit wilde helaas nog steeds niet lukken, daarom heb besloten om vandaag mij hierin te verdiepen en het morgen weer eens te proberen. 

Wel heb ik nog aan styling gewerkt en me verder verdiept in react. 

