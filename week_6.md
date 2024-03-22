## week_6

In week 5 heb ik het login en registreren zo goed als afgemaakt. Het heeft alleen nog 1 extra safety handle die ik kan doen om het extra secure te maken. 

Daarbuiten ben ik me gaan storten op de Quizvragen back-end, sinds mijn back-end homie Thomas is gaan front-enden, heb ik deze challenge in ontvangst mogen nemen. 

### Product

#### In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?

Ik heb me deze week meer gefocust op de achterliggende logica van het beantwoorden van de quizvragen./ Antwoorden waar ik naar opzoek moest zijn:
- Hoe zorg je ervoor dat de user uiteindelijk een persoonlijk Rijks-werk voorgeschoteld krijgt met de filters die bestaan in de API?
- Hoe zorg je dat deze gegevens netjes in de database onder de user komen?
- Hoe wil ik dit stukje data in mijn database nesten?
- Hoe wil ik gaan filteren en welke filters passen goed op elkaar, zodat we zo meteen wel resultaten hebben?
- Welke HTTP requests heb ik nodig om te werken met de Rijks API?
- Hoe kan ik ervoor zorgen dat een keuze wordt gekoppeld aan een filter uit de API


Ook moest ik na gaan denken over hoe ik de 10 vragen wil gaan neerzetten in een dynamische template, zodat we geen 10 aparte statische vraagpagina's gaan maken, maar maar 1 nette dynamische pagina waar we verschillende vragen in kunnen sturen. Hierbij kwam kijken:
- Hoe maak je een pagina dynamisch voor 10 verschillende vragen en meer verschillende antwoorden
- Hoe zorg je ervoor dat een beantwoorde vraag wordt opgeslagen in de user database collection
- Het maken van een nieuwe database collection waar de vragen in worden gezet zodat we de template dynamische kunnen inladen.

### Proces

#### Welke oplossingen kan ik gebruiken in mijn product?

**Een oplossing voor het eerste deel vragen hierboven zijn als volgt:**

Omdat je niet 10 super variabele filters op de Rijks API kan zetten en er dan 100% vanuit kan gaan dat er een werk uit zal komen, is de oplossing die ik tot nu toe heb bedacht als volgt: 
- De vragen worden in de achterkant onderverdeelt in 4/5 groepen
- Vraag 1 en 2 horen dan bij elkaar, vraag 3 en 4, 5 en 6, etc. (in de achterkant)
- De antwoorden vormen samen 1 filter > Antwoord Q1 = A, Antwoord Q2 = B > filter op [Filter voor A] && [Filter voor B]. Op de manier krijg je uiteindelijk 4/5x een kleine hoeveelheid aan data uit de RIJKS API. 
- Deze kleine hoeveelheid zullen elk apart als groep door een randomizer gaan waardoor je 4/5 werken krijgt.
- Dan gooien we een randomizer op die 4/5 werken en krijg je 1 ultiem werk voorgeschoteld. De andere 3/4 worden opgeslagen in de user database, zodat we kunnen zeggen "hey ,misschien vind je deze ook leuk..."

Op deze manier slaan we genoeg data op om terug te laten komen en om genoeg te weten over de gegevens van de gebruiker. 
Op dit moment ben ik bezig om dit werkend te krijgen, samen met de dynamische template. Ik ben er nog niet 100% uit of dit de beste, slimste manier is, maar het is een manier. Ook heb ik nog geen officiële oplossing voor het koppelen van de antwoorden van de vragen aan een stukje HTTP request van de API, maar dat gaat goed komen.


**Oplossingen romdom dynamische vragen en antwoorden**

Voor dit deel heb ik een nieuwe database collection gemaakt waar de vragen in een slimme, nette structuur geplaatst zijn. Deze kan ik dat met een GET request ophalen uit de database en inladen in de dynamische .ejs template. Vervolgens hebben we een heen en een terug knmop, waarvan de terug-knop uit staat bij de eerste vraag ID, en de verder-knop uit staat bij de laatste vraag. Deze zal plaats maken voor de submit button. In de database heb ik de code zo gemaakt dat elke keer als je op deze knoppen klikt, zal de `URL /vragen/[number] +1` gaan, waardoor je naar volgende pagina's kan klikken zonder 10 HTML pagina's nodig te hebben. 

De antwoorden op de vragen kunnen dan in de usercollection, onder de juiste UerId worden gestored. Deze kan ik dan vervolgens weer ophalen om er een juiste filter aan te koppelen, zodat de gebruiker niet in de inspector kan zien welk filter aan welk antwoord gekoppeld is, want dat in natuurlijk niet mooi. Met dit ben ik nog niet begonnen, maar ga daar zeer binnenkort mee aan de slag. 

#### Welke is het meest geschikt en waarom?

Dit wat ik hierboven heb uitgedacht en tevens mee bezig ben is de beste manier, omdat het binnen dit specifieke project de meest haalbare, nette functionele manier is om alles op te lossen en ook nog eens fijn werkt en op de goede manier.

### Feedback vragen

Vragen aan mijn teamleden wat betreft het project:

- Ik heb deze week geen vragen guys, alles is goed overlegd en duidelijk deze week! GG

Vragen aan de docent(en):

- In deze specifieke case,wat denken jullie van mijn oplossing? Denken jullie dat er betere oplossingen zijn, of praktischere oplossingen?

### Hulp vragen

- Hoe kan ik een opgeslagen keuze die genest zit in de database (question1: "A") omzetten naar een stukje url voor de fetch?
- Hoe kan ik 2 of 3 url stukjes samenvoegen en de fetch maken zodra ze alle 3 complete zijn? Hoe kan ik dit en het punt hierboven het beste aanpakken?