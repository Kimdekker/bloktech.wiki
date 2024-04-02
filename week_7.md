## week_7

Ik zou week 7 beschrijven als moeizaam. Er waren veel dingen die niet wilden werken zoals ik graag voor ogen had gezien, en er waren weinig dingen waarbij dat wel het geval was.

Samengevat heb ik deze week gewerkt met: implementeren van `mongoose` en mongoose-models, samenvoegen van de gekozen vraag > value ophalen uit de database > linken met de URL endpoint voor ophalen van de request, daarbij heb ik gewerkt aan een `utility` function die daarvoor zou moeten zorgen, heb ik gespeeld met data storen in een `session cookie` en heb ik een nieuwe module genaamd `axios` uitgeprobeerd om in de routers makkelijk een fetch te kunnen uitvoeren.

### Product

#### In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?

**Mongoose**:

Als eerst Mongoose. Omdat vorige week het concept Mongoose viel heb ik me toch verdiept in deze tool om met doel mijn code daarin naar om te zetten. Dit omdat ik graag wil leren hoe de industry standard werkt met MongoDB.

Dit bleek na tijd ploeteren, lezen, info verzamelen etc. best een twist te zijn binnen mijn code. Zo heb ik `models` gemaakt met de structuur van mijn `database-scheme`:

<img width="186" alt="111" src="https://github.com/Kimdekker/bloktech/assets/95023344/c9c4b58f-42b0-412c-a129-de0cd306ce75">

En heb ik wat gespeeld met simpelere routes in mijn /routes map.

Met Mongoose gebruiken kwam ik er daarentegen achter dat ik al zo ver in het coderen van de back-end was, dat Mongoose voor mij niet echt meer een voordelige toepassing was op het werk. Wat ik wel jammer vond, want ik lees/hoor veel over de voordelen die Mongoose kan bieden. Achteraf had ik al veel eerder over willen stappen op Mongoose, maar nu ik al een werkende structuur heb met een database.js, een routes map met routes etc. Is Mongoose dus niet echt meer een fantastische add-on...



**stringed Value uit form linken aan endpoint in vragenCollection**:

Ik wilde graag dat de value in de HTML > form iets zou zijn wat de gebruikers niet op het juiste spoor zou zetten wat betreft de onderliggende keuze. Dus dat ze de inspector konden openen en in de value konden lezen welke filter keys ik allemaal in de request aan zou gaan vragen. 

Hiervoor ben ik bezig geweest om een utility te maken, waarin we met Javascript de value string zou linken aan de vraag's endpoint.
Dus bijvoorbeeld: 
`user.quizVragen: 1: choice_2 === vragen.choice.endpoint: &f.dating.period=16`
Dus choice_2 wordt gelinked aan &f.dating.period=16, waardoor ik de juiste endpoint meeneem, zonder dat de gebruiker kan zien welke value welk filter heeft.

Zo heb ik een `utils` mapje aangemaakt en daarin een `getEndpoints.js` aangemaakt, waarin ik heb geprobeerd de code juist met elkaar overeen te laten komen.

<img width="194" alt="333" src="https://github.com/Kimdekker/bloktech/assets/95023344/48084562-cb27-43fd-8e0a-94b1f49033b9">

Helaas werd dat iets ingewikkelder dan ik dacht, want de eerste vraag telde niet mee, en heeft geen endpoint, dus die moeten we skippen. Vanaf daar werd het allemaal iets ingewikkelder. Ik besloot dat er een makkelijkere manier moest zijn.

Daarna ging ik dit probleem te solven met:

**Storen in de session cookie**

Wat ik namelijk ook kon doen is de endpoint waardes met de vraagobjects storen in de `session cookie`, waardoor de waardes die ik wil hebben benaderbaar zijn aan de `client-side`, maar niet zichtbaar zijn voor de gebruiker. Via de route kan ik de endpoints gewoon opvragen. Klinkt makkelijker. Right.

Nou dat bleek nogal een interessante foutmelding te weergeven, namelijk, dat de client-side nogal dwars was en mijn aanvraag om de vragen te storen in de session cookie op welke manier dan ook te rejecten. Nogal frustrerend, omdat dit op papier de fantastische manier bleek te zijn die zou gaan werken voor mij.

Nou niet dus, dus heb ik het probleem op de rookie-way opgelost.

Ik heb de value nu in de .ejs view veranderd naar het ophalen van de endpoint. Op deze manier komen de juiste endpoint strings in de userCollection terecht, en kan ik ze gaan fetchen. Het nadeel aan deze oplossing is dat de gebruiker de endpoint kan lezen in de inspector, omdat het in de HTML tags value omschreven staat...

<img width="433" alt="555" src="https://github.com/Kimdekker/bloktech/assets/95023344/619ae6ba-6da4-4806-8800-178563175087">

Jammer, maar de logistiek werkt nu tenminste, en kunnen we gaan fetchen. Wellicht als er tijd over blijkt te zijn kunnen we dit netter oplossen.


**Axios gebruiken om te fetchen**

Online las/zag ik veel over de module `Axios`. Met deze module zou je met onze techstack heel snel en handig fetches kunnen maken in de routes. Nou wilde ik dat wel eens proberen, nu ik het concept van fetchen in de vingers heb.

Axios biedt, tegenover de FetchAPI een makkelijke manier om binnen de serverside een fetch te maken in je route. Je zou hier volgens de documentatie veel flexibele opties hebben, maar die heb ik zelf niet echt gebruikt.

**Wat ik wil is als volgt:**
- 1. Verzamel de stukjes endpoint die we opgeslagen hebben in de userCollection
- 2. Skip de eerste key, voeg de volgende keys in 2-tallen samen in 1 request
- 3. Bouw de request URL op en fetch de data met de juiste parameters
- 4. laat de resultaten zien in de .EJS

We zijn uiteraard op de simpele manier gestart > skip de eerste key, en fetch de andere endpoints in de URL code.
Ik zorg er nu voor dat de pure basics moeten werken. 

Hier zaten al een aantal punten die ik moest oplossen, om de fetch te laten werken. Dit gaan we volgende week weer fixen, want we zitten dan inmiddels alweer op het eind van deze week.

<img width="246" alt="6" src="https://github.com/Kimdekker/bloktech/assets/95023344/3c4968f5-5f4f-4fca-8757-a9f5ef8c652d">
<img width="481" alt="4" src="https://github.com/Kimdekker/bloktech/assets/95023344/fb60fa18-479a-40f0-aa76-20b08187518a">



### Proces

#### Welke oplossingen kan ik gebruiken in mijn product?

Zoals hierboven te lezen is, heb ik meerdere manieren geprobeerd om uiteindelijk de fetch te kunnen maken, zo heb ik een utility aangemaakt, session storage uitgeprobeerd en de easy way gebruikt. 

Ook heb ik Mongoose uitgeprobeerd omdat dit de industry standard is voor werken met MongoDB.

En heb ik eens gebruik gemaakt van de axios module, die easy fetching zou moeten aanbieden.

#### Welke is het meest geschikt en waarom?

Voor het eerste punt bleek uit 'the hard way' dat voor nu, het op de makkelijke manier eerst werkend krijgen de weg naar succes bleek te zijn. En vanuit daar kunnen we het altijd mooier maken.

Mongoose is een framework die ik uiteindelijk niet ga gebruiken. Daar is het nu gewoon te laat voor.

Axios is handig, vind ik, in gebruik. Het fetchen was eigenlijk heel makkelijk. Would recommend. Niet perse nodig, maar het werkt nu in mijn code en ik vind het leuk dat dat zo werkt.

### Feedback vragen

Vragen aan mijn teamleden wat betreft het project:

- Welke html pagina's kan ik nou gaan .ejs'en?
- Hoever zijn jullie daarin?

Vragen aan de docent(en):
- x

### Hulp vragen

- x