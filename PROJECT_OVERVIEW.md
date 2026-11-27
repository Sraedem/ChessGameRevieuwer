# Chess Game Reviewer

## Doel
Een schaakpartij plakken en per zet zien hoe sterk die was, wat de beste zet was en waarom die zet beter is. Zo kan een speler leren van eigen zetten en die van de tegenstander.

## Doelgroep
De maker van deze app, om eigen gespeelde partijen te begrijpen en te verbeteren.

## Eerste versie
- Een partij plakken in PGN-formaat.
- Een Chess.com-gebruikersnaam ingeven en een recente, publieke partij uit de lijst kiezen.
- Aanduiden of de maker met wit of zwart speelde.
- De zetten op volgorde doorlopen, voor wit en zwart.
- Per zet een beoordeling, de beste zet en een korte uitleg tonen.
- De Elo-ratings van beide spelers tonen wanneer ze in de geplakte partij staan.
- Een schaakbord en de belangrijkste vervolgzetten van de analyse tonen.

## Nog niet
- Accounts en partijen online bewaren of delen.
- Een Elo-rating uit één partij berekenen.
- Elo-ratings handmatig invoeren als ze niet in de partij staan.
- AI-gesprekken of uitgebreide persoonlijke trainingsplannen.

## Platform
Een persoonlijke webapp die lokaal in een moderne browser werkt. De partij wordt in de browser geanalyseerd en wordt niet online gepubliceerd.

## Frameworks en bouwstenen
React met Vite. De app is vooral één interactief scherm; React helpt de zetten, het bord en de uitleg samen bij te werken. De schermen worden opgebouwd met HTML, CSS en JavaScript. De app gebruikt de openbare Chess.com-koppeling om publieke partijen op te halen. Een schaakengine in de browser beoordeelt de zetten en zoekt een betere zet; de app vertaalt die analyse naar korte, begrijpelijke uitleg.

## Opslag
Geen permanente opslag in de eerste versie. Een geplakte of via Chess.com opgehaalde partij wordt alleen tijdens het gebruik geanalyseerd. De app leest Elo-ratings alleen uit de partij.

## Vormgeving
Gebruikt het design system in `design-system/`.

## Publicatie
De app blijft voorlopig lokaal op de eigen computer en wordt niet online gepubliceerd.
