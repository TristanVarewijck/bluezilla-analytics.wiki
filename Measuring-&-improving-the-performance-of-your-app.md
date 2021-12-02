Day 8: 

Vandaag wilde ik graag mijn accordion afmaken zodat hij data weergeeft op basis van elke coin. 
Dit is aardig gelukt met gebruik van props. Ik heb de data zo doorgegeven dat wanneer de state een bepaalde id matched hij specifieke data haalt. 

De data van de accordion komt uit een locale dataset die nu dus samenwerkt met de externe dataset. 

Het ziet er nu zo uit: 

```jsx 
const InfoAccordion = ({ id, active }) => {
    return (
        <div className="accordion">
            <div className={(active === id ? "show" : "") + " accordionContent"}>
                <h3>{id}</h3>
                <p>{accordionData[id].text}</p>
                <a href={accordionData[id].url} target="_blank" rel="noreferrer" class="standard-btn-coloured btn-lg">Go to Website</a>

            </div>
        </div >
    )
}
```
- De data wordt doorgeven uit een andere component. 


Daarnaast gewoon verder gewerkt aan de app en vooral mooier maken. 