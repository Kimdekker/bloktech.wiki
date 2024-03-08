# Blok Tech

## Inleiding

Welkom in mijn wiki, waar ik jullie watchers zal vertellen over de voorgang van dit project en mijn opgedane kennis. Elke week zal ik een persoonlijk verslag schrijven, waaraan ik heb gewerkt, wat ik heb geleerd, waar ik mee geëxperimenteerd heb en wat ik zowel heb onderzocht die week. 

Nou.. Ga er lekker voor zitten, neem een thee'tje, snackie erbij, lets go!

## Inhoudsopgave

1. [Week 1 tot 3](#week_1_tot_3)
2. [Week 4](#week_4)
3. [Week 5](#week_5)
4. [Week 6](#week_6)
etc.

Elke week is opgedeelt als volgt:

- Product > Wat heb ik onderzocht/mee geëxperimenteerd
- Proces > welke keuzes heb ik gemaakt en waarom
- Feedback vragen > vragen aan teamleden/docenten mbt. mijn werk/functioneren
- Hulpvragen > waar had/heb ik hulp bij nodig


## week_1_tot_3

Week 1 tot 3 was gevuld met heel veel nieuwe informatie. Alle tools waren allemaal nieuw voor mij, wat ik alleen maar leuk vind, want zo'n nieuwsgierig persoon ben ik wel. Ik kon de nieuwe stof over het algemeen goed onder de knie krijgen en ben al lekker aan de slag gegaan met dat wat we al geleerd hebben.



### Product

#### In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?

Deze weken heb ik me verdiept in de Back-end en het agemene code schrijven in een team.
De volgende tools heb ik in deze eerste weken onderzocht en mee getinkerd:

- Fetch API
- MongoDB
- EJS
- Express
- Node.JS
- Git en de terminal

Met al deze tools heb ik nog niet/bijna nooit mee hoeven werken. Ik had `NPM` en `Node.js` al wel een keer eerder geinstalleerd, maar verder was alles nog een raadsel. Ik ben buiten de lessen om veel gaan verdiepen om de stof zo snel mogelijk tot mij te kunnen nemen. Dat is iets wat ik eigenlijk altijd doe omdat ik te nieuwsgierig ben het niet te doen.

Zo heb ik cheatsheets gemaakt in notion voor `Mongo`, `Node`, `EJS` en `Express`, inclusief voorbeelden, best practices etc. 
Dit heeft me goed geholpen om meteen de juiste weg in te duiken en beter te visualiseren waar ik me aankomende weken precies mee bezig ga houden. Ook lees/bekijk ik veel info over de modules. Zo weet ik dat de meeste dev's `Express`, `node` en `mongo` het vaakst gebruiken met `React.JS`.

Verder heb ik me een beetje buiten mijn `Back-end` specialisatie ook nog een beetje verdiept in wat nieuwe front-end dingetjes, zoals `GSAP` en `SASS` effectjes die ik tegen kwam in codepen, gewoon omdat ik dat leuk vind.



### Proces

In het proces ga ik verder in op welke keuzes ik en mijn team hebben gemaakt deze weken en waarom we waarvoor hebben gekozen.

Voor dit project heb ik ervoor gekozen om `Back-end` te gaan doen, omdat ik vind dat ik mezelf hier het meest bij uitdaag. Front-end is voor mij dit project denk ik te makkelijk en ben klaar voor meer uitdagingen.

#### Welke oplossingen kan ik gebruiken in mijn product?

We hebben als team een concept bedacht en een uitgaansrichting. Ook hebben we nagedacht over de doelgroep en hebben groepsgenootjes al wat schetsen gemaakt van het idee. We zijn als team een teamverdeling gaan maken en hebben een overzicht gemaakt in Trello, waar we van elkaar kunnen zien waar we mee bezig zijn + wat er nog gedaan moet worden. Vanuit hier kunnen we verder werken.

Voor het eindproduct gaan we als team een eigen database moeten maken en structureren die gaat samenwerken met de API van het [rijksmuseum](https://data.rijksmuseum.nl/object-metadata/api/). Deze 2 zullen er samen voor gaan zorgen dat onze gebruikers bij hun perfecte schilderij gaan komen.

Binnen de database zullen we niet kunnen ontkomen aan het gebruiken van `GET` en `POST` requests. Een `DELETE` request wellicht ook maar zal niet het belangrijkste zijn. Een `PATCH` request zal misschien ook nodig kunnen zijn als een gebruiker een keuze wilt aanpassen.
Verder zullen we veel error handling gaan doen > `if else` statements, `async` functions etc.

#### Welke is het meest geschikt en waarom?

Tot nu toe is alles nog relevant en geschikt. Dit zijn de basistechnieken waar we ons tenslotte heel het project mee bezig zullen houden.

#### Dingen die ik  heb geleerd in het proces

In het proces heb ik al een aantal dingen geleerd over `express` `node` `mongo` en `EJS`. Zo ben ik al bezig geweest met het opzetten van de database in atlas > mongoDB. Heb ik al wat `GET` en `POST` requests gedaan en ben bezig geweest met het maken van een login + registreer functie. Deze werkt al redelijk goed en heb al nagedacht over wat een logische url structuur is. Zo is het dashboard al voorzien van een `Object _id` inplaats van een username.

In EJS heb ik een juiste mapjes structuur gemaakt, met `.ejs` files, waarin ik gebruik maak van `data renderen` en dynamische content inladen via `<% include file.ejs %>`.



### Feedback vragen

Vragen die ik heb over het project aan mijn teamleden en de docenten ver de samenwerking/functioneren

Vragen aan mijn teamleden wat betreft het project:

- Welke dingen vinden jullie het leukste om te (willen) maken
- Welke dingen vinden jullie het leukste om te doen
- Hoe kunnen we elkaar goed aanvullen op onze skills

Vragen aan de docent(en):

- Is er binnen de opdracht ruimte voor experimentele technieken/tools
- Wat verwachten jullie uiteindelijk als uitgewerkt product





### Hulp vragen

Vragen over specifieke punten binnen het project:

1. Hoe zouden jullie als team samenwerken in een opdracht/team samenstelling als dit
2. Hoe kan je het beste je Git branches opdelen






## week_4

In week 4 heb ik mij volledig gestort in het maken van de login en registreer functies in de backend. Ik ben begonnen met het maken van de simpele functie om form gegevens op te slaan in de database en deze vervolgens bij de login op te halen uit de database.

Vervolgens hoorde daar een stukje validatie bij, kwam daarna op het gebruiken van sessions en heb aandacht besteed aan de security van het inloggen door het wachtwoord te hashen.

### Product

#### In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?

Deze weken heb ik me verdiept in het maken van de login en registeer Back-end.
Ndat de basics werkten moest ik mij verder verdiepen in het hashen van wachtwoorden en sessions.

Het hashen van wachtwoorden heb ik laten werken met Bcrypt.  Bcript zorgt ervoor dat het wachtwoord dat je origneel hebt bedacht en gaat opslaan in de database een soort incryptie krijgt, waardoor het wachtwoord in de database visueel niet hetzelfde is als het wachtwoord dat je gebruikt. Hij husselt tekens door elkaar en voegt via `salt` tekens hieraantoe, waardoor het wachtwoord onkraakbaar wordt en tevens een stuk veiliger werkt. Hiervoor heb ik een aantal bronnen gelezen en video's op Youtube gekeken. Een video die me bijvoorbeeld goed op weg heeft geholpen: [Youtube video over Bcrypt](https://www.youtube.com/watch?v=3l_CpD-IaJE&t=421s)

Sessions zorgen ervoor dat je  ingelogd blijft en je niet hoeft te herinloggen bij ieder bezocht pagina. Sessions werken via express en zorgen ervoor dat je user een cookie meekrijgt. Een cookie is een soort pas die je je gebruiker meegeeft, waamee die voor een bepaalde tijd, die je zelf in kan stellen in de backend, in een sessie kan blijven op de client side. Veel video's over dit onderwerp heb ik gekeken over hoe dit allemaal in de achterkant werkt en draait, zoals deze: [Youtube video over Sessions P1](https://www.youtube.com/watch?v=oExWh86IgHA), [Youtube video over Sessions P2](https://www.youtube.com/watch?v=9J3UQYcro-U), [Youtube video over onderstanding Sessions](https://www.youtube.com/watch?v=TDe7DRYK8vU&t=2s)

Verder heb ik me verdiept in de Rijks Data API en heb daarmee gefetched. Om die goed te begrijpen heb ik eerst wat dingen uitgeprobeerd met de Amiibo API en veel documentatie daarover gelezen, zodat ik het concept goed kon begrijpen. Daarna heb ik die brainwaves over laten vloeien op de Rijks API en is het me gelukt om de Img url's te fetchen en in de DOM structuur te zetten en te laten werken met een math.random functie.
Tevens heb ik er ook voor gezorgt dat die img url die random wordt toegevoegd aan het formulier wordt meegenomen in de usercollection database. Hiervoor heb ik ook nog veel moeten zoeken/experimenteren etc.

Ook heb ik me verdiept in het maken van een `<canvas>` om daar een draw functie mee te maken. Daar heb ik een aantal opties voor bekeken en ontdekt dat er letterlijk een draw functie is in javascript. De draw functie heb ik verder wat uitgebreid.

### Proces

Ik heb ervoor gekozen om Bcrypt te gebruiken in plaats van BcryptJS, omdat ik hier meer beginnerfriendly code uitleg over kon vinden. 
Verder heb ik gekozen om ook wat fancy front end technieken uit te voeren, omdat ik merk dat ik dat vooral heel leuk vind.

#### Welke oplossingen kan ik gebruiken in mijn product?

Ik ben begonnen met het gebruik van bcrypt om hashes te genereren van wachtwoorden. Deze oplossing zorgt ervoor dat de password data veilig gestored kan worden. 

Verder heb ik sessions gekozen om de mogelijkheid tot ingelogd blijven te kunnen pakken en draw gebruikt om de gebruiker creatief te laten interacten en ze het idee te geven dat ze zelf kunst maken.

#### Welke is het meest geschikt en waarom?

Bcrypt was het beste, omdat hier het meest online over te vinden was, anders dan BcryptJS. Voor de rest waren de andere technieken het meest geschikt omdat deze logisch zijn in onze techstack.

#### Dingen die ik  heb geleerd in het proces

Ik heb veel geleerd over  het hashen van wachtwoorden, hoe men data kan opslaan in databases en ik heb veel geleerd over sessions, hoe dat werkt en hoe ik dat kan implementeren. Verder heb ik wat geleerd over fetchen met de Rijks Data API en hoe dat systeem precies werkt.

### Feedback vragen

Vragen aan mijn teamleden wat betreft het project:

- Welke codeway zullen we gebruiken om consistent te blijven
- Wie wilt verantwoordelijk worden voor de wiki onderhouden

Vragen aan de docent(en):
Ik heb deze week even geen vragen, of heb deze al gesteld

### Hulp vragen

- Hoezo als ik op mijn .fetchData button klik in de form, wilt hij de form al posten, terwijl dat pas moet gebeuren bij de submit knop. Daar is een submit knop toch voor?