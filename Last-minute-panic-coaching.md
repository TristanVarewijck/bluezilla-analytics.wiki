Day 9: 

Op dag 9 was ik eigenlijk al klaar en ben ik vooral bezig geweest met het schrijven van mijn wiki en het maken van de READ.ME want die had ik nog niet. 

Ook heb ik me eigen code nog even doorgenomen om te kijken of alles een beetje snap en of het straks kan uitleggen in de assessment.

## REFACTOR

Ook ben ik erachter gekomen dat wat ik in de eerste weken heb geleerd niet overal heb toegepast, ik wilde dit graag herbekijken en zien of het nog nut heeft om dit om te zetten naar de code die hetzelfde zou moeten doen, maar zodat het meer semantische is.  

Van
```jsx
const Footer = () => {
    const currentYear = new Date().getFullYear()
    return (
        <footer>
            ©<span>{currentYear}</span> By Tristan Varewijck
        </footer>
    );
}
```

Naar
```jsx
const currentYear = new Date().getFullYear()

class Footer extends React.Component {
    render() {
        return (
            <footer>
                ©<span>{currentYear}</span> By Tristan Varewijck
            </footer>
        );
    }
}
```