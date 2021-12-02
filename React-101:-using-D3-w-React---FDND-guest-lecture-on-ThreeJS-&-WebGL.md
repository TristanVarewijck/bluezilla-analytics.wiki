Day 3: 

Vandaag heb ik besloten om gewoon maar te beginnen, ten allereerst met de layout van mijn app denk aan: <br> 
- header
- nav
- footer 

Ik wil dit graag doen om de basis die ik in de eerste dagen heb geleerd te kunnen toepassen. 

Voor de header heb ik een aparte component gemaakt waarin ik basis css heb toegepast dit was een goede test, ik kwam er hier eigenlijk al achter dat het "normaal" coderen in react niet veel verschilt als zonder een framework.

```jsx 
class Header extends React.Component {

    render() {
        return (
            <header className="mainHeader">
                <a href="/" ><img className="blueZilla" src={BlueZilla} alt="logo" /></a>
                <div>
                    <CurrencyChanger />
                    <Navbar />
                    <CurrentData />

                </div>

            </header>
        );
    }
}


export default Header;

```

Hetzelfde geld eigenlijk voor de footer en de NavBar. 

Naast het maken van de standaard layout wilde ik ook proberen om oud vertrouwde tools te kunnen integreren namelijk: <br> 
booststrap en scss, dit wilde ik heel graag doen omdat dit tools zijn waar ik erg graag mee werk. 
[https://getbootstrap.com/](https://getbootstrap.com/)
[https://sass-lang.com/](https://sass-lang.com/)

Uiteindelijk is dit ook gelukt en heb ik het goed weten te gebruiken )) 

Als van vandaag heb ik geprobeerd om mijn huidige d3 grafiek te gebruiken in react dit wilde helaas niet lukken, ik ben daarom ook van plan om hier morgen weer mee verder te gaan en te kijken of het dat wel lukt. 