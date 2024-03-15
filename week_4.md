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