Day 6: 

Op dat 6 heb ik vooral verder gewerkt aan mijn app en liep ik nog niet echt tegen dingen aan. 
Ben bezig geweest met het maken van cards en het data inladen op verschillende plekken. 

Het laden van data het gebruiken in de component heb ik als volgt gedaan: 

```jsx
// compenent function
const PriceChangesList = () => {

    // status
    const statusPostive = {
        color: '#4DDAAD',
    }

    const statusNegative = {
        color: '#DE3E3D',
    }

    // states 
    const [active, setActive] = useState("");
    const [Coins, setCoins] = useState([]);

    // api request with interval
    useEffect(() => {
        const interval = setInterval(async () => {
            await axios('https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=ethpad%2C%20velas%2C%20adapad%2C%20gamezone%2C%20pulsepad%2C%20tronpad%2C%20nftlaunch%2C%20kccpad%2C%20bscpad&order=market_cap_desc%2C%20volume_desc&sparkline=false&price_change_percentage=1h')
                .then(res => {

                    let coinsArray = res.data;

                    // sort from high - low 
                    coinsArray = coinsArray.sort((a, b) => (a.current_price > b.current_price) ? -1 : ((b.current_price > a.current_price) ? 1 : 0))
                    setCoins(coinsArray)
                })
                .catch(err => {
                    console.log(err)
                })
            // interval of 1000ms
        }, 1000);
        return () => clearInterval(interval);
    }, [])
    // Inline Data cleaning SUPERHANDIG!
    return (
        <div className="pricesList">
            <ol className='list'>
                {/* for each coin i want you to do the following: */}
                {Coins.map((coin) => (
                    // unique list id
                    // Set active with a value 
                    <li key={coin.id} onClick={() => setActive(coin.id)}>
                        <Card>
                            <Card.Body>
                                <TokenIcon src={coin.image} alt="coin-icon" />
                                {/* Set every name to capitlize */}
                                < Card.Text className="group" >
                                    {coin.id.charAt(0).toUpperCase() + coin.id.slice(1)}
                                </Card.Text>

                                {/* Set decimals */}
                                <Card.Text>
                                    ${Math.round(coin.current_price * 100) / 100}
                                </Card.Text>

                                {/*  */}
                                {coin.price_change_percentage_1h_in_currency > 0 ?
                                    <Card.Text style={statusPostive}>
                                        {Math.round(coin.price_change_percentage_1h_in_currency * 100) / 100}%
                                    </Card.Text>
                                    :
                                    <Card.Text style={statusNegative}>
                                        {Math.round(coin.price_change_percentage_1h_in_currency * 100) / 100}%
                                    </Card.Text>
                                }

                                {coin.price_change_percentage_1h_in_currency > 0 ?
                                    <LineChart color={statusPostive.color} value={coin.id} trigger={coin.current_price} />
                                    :
                                    <LineChart color={statusNegative.color} value={coin.id} />
                                }
                            </Card.Body>
                        </Card >
                        <Accordion id={coin.id} active={active} />
                    </li >
                ))}
            </ol >
        </div >
    );
}

```

Een aantal opmerkingen: 

- Ik vind het super handig dat je, je data kan cleanen in de JSX zelf dit voorkomt gewoon heel veel functies en is ook nog is heel makkelijk
- Het ophalen van data heb ik op dezelfde manier gedaan als de vorige weken en dat werkte prima!

## DEPLOY

Ik heb gedeployed via de terminal, met gebruik van Heroku ik had dit als eens eerder gedaan dus dat ging best soepeltjes
[Heroku](https://www.heroku.com)