## week_6

Week 6 stond in het teken van routes, maar eerst heb ik het quizvragen gedeelte geheel afgemaakt. Deze data wordt nu op de correcte manier (zoals ik het in ieder geval had bedacht) gestored in de userDB. Daarna heb ik een saaie spreadsheet gemaakt met welke keuzes van de quiz welke filters moet gaan callen, en of 2 van deze filters samen wel resultaten zouden tonen.

Daarna ben ik bezig geweest met het maken van een handige `server.js` structuur. In het begin van de week had ik al mijn routes gestored in de `server.js`. Maar omdat ik weet dat ik nog wat meer routes ga schrijven, zal het handig zijn om deze op te gaan slaan in een `routes` map, met daarin routes gesorteerd op requists. 

Als laatste heb ik de xss module geïnstalleerd heb dit toegepast, zodat de site nog meer secure is! 

### Product

#### In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?

Ik heb me verdiept in de collectie en filters van de RIJKS API en heb ik veel onderzoek gedaan naar welke filters met elkaar overeen konden en welke ik kon gebruiken om een mooie fetch met weinig, maar genoeg resultaten te kunnen maken. Dit heb ik in een spreadsheet geschreven en kan ik volgende week gebruiken in mijn part2 van de quiz > quizresultaten.

Verder heb ik me verdiept in routes in submappen plaatsen en deze vanuit de server.js oproepen. Dit was nog best lastig, want ik kreeg te maken met een aantal dingen die niet in de uitleg/Youtube tutorials beschreven stonden. Ik moest dus zelf dingen tweaken en onderzoeken om het allemaal een beetje industry-standard op te lossen. Uiteindelijk gelukt, hoewel ik eventueel later in het project nog ga kijken om een db.js aan te maken en om daar de values in te storen, omdat dit nog net een betere manier zou moeten zijn.

Dan heb ik nog wat onderzoekacties ondernomen om xss te laten werken in de code. En na wat puzzelen en experimenteren was dat vrij snel all set.

### Proces

#### Welke oplossingen kan ik gebruiken in mijn product?

Voor het eerst was niet veel "oplossing gebruiken" shizzle nodig. Het was gewoon one way or the highway.
Schets van vorige week over systeemwerking:
![filterfunction](https://github.com/Kimdekker/bloktech/assets/95023344/cbc99152-8f88-4af8-8b10-0c442e84aba1)

In de database choices stored:
<img width="326" alt="choices" src="https://github.com/Kimdekker/bloktech/assets/95023344/02b02120-8f5f-4792-961b-1a2385537eb2">


Resultaat spreadsheet:
<img width="549" alt="fetchURL" src="https://github.com/Kimdekker/bloktech/assets/95023344/de4abbb8-e36c-403e-afc8-d1f9cd66ee5f">


Voor het storen van data waren een paar iteraties op de code nodig, eerst maakte ik routes aan en plaatste daar de pure basics in. 
Vervolgens werktte er een aantal variables niet, waardoor ik die variables over ging plaatsen naar de route. Vervolgens werktte er meer niet, en voor ik het wist stond 2/3e van de server.js middleware in mijn route. Dat was niet helemaal de fantastische manier waar ik op had gehoopt. 

Toen heb ik veel onderzocht wat te doen en kwam ik op de final oplossing. Deze staat hieronder beschreven.

#### Welke is het meest geschikt en waarom?

**Voor het storen van routes in een routemap heb ik deze oplossing gekozen:**

Ik heb als eerst een Youtube video over routes storen gekeken, zodat ik het meteen mooi industrystandard in mijn branche heb staan. 
Daarna heb ik de routes aangemaakt > `dashboard.js`, `login.js` etc. Daarin heb ik de routes geplaatst die daarbij horen. 

Vervolgens heb ik in de server.js de routes gedefineerd op deze manier:
```
const dashboardRoutes = require('./routes/dashboard')(global);
const loginRoutes = require('./routes/login')(global);
const quizResultatenRoutes = require('./routes/quizResultaten')(global);
const vragenRoutes = require('./routes/vragen')(global);


app.use('/dashboard/:id', dashboardRoutes);
app.use('/login', loginRoutes);
app.use('/quizResultaten', quizResultatenRoutes);
app.use('/vragen', vragenRoutes);
```

Je ziet dat er een waarde `(global)` is meegegeven. Deze waarde geeft alle global variables mee aan de routes. 
Dit heb ik op deze manier gedaan:
```
// global constants
const db = client.db(process.env.DB_NAME);
const usersCollection = db.collection(process.env.DB_USER_COLLECTION);
const vragenCollection = db.collection(process.env.DB_VRAGEN_COLLECTION);

const global = { // vul lijst aan als er in de routes een object not defined is > zet daarna ook in route waar de bug zich bevind > const { ... } = global;
  client,
  ObjectId,
  db,
  usersCollection,
  vragenCollection,
};

// client en ObjectId staan in de middleware meer naar boven*
```

Dan in mijn routes wrap ik de totale code met die global array function en return ik de value:
```
module.exports = function(global) {

const express = require('express');
const router = express.Router();
const { usersCollection, vragenCollection, client, ObjectId} = global; 

// VRAGEN

router.get('/:number', async (req, res) => {
    const number = parseInt(req.params.number, 10);
    const vraag = await vragenCollection.findOne({ "number": number });
    res.render('vragen', { vraag: vraag, nextId: number + 1, prevId: number - 1}); //zorgt ervoor dat de http > vragen/ +1 worden of -1 bij navigeren van de knoppen
});


router.post('/', async (req, res) => {
    const questionNumber = req.body.questionNumber; //nummer van de vraag > nodig om de geantwoordde  vraag aan het juiste vraagnummer te koppelen
    const antwoord = req.body.answer; //een antwoord in de form
    const navigate = req.body.navigate; // navigate is de buttonnaam van de next en prev buttons > zodat ik elke waarde kan opslaan in de DB

    const user = req.session.user;

    if (user && client.topology.isConnected()) { //als de user is verbonden en ingelogd
        const result = await usersCollection.updateOne( //updat het volgende in de DB
            { _id: new ObjectId(user._id) }, //op het user id uit de session cookie
            { $set: { [`quizAntwoorden.${questionNumber}`]: antwoord } } // set > pas aan, of voeg toe > vraagnummer: [gegeven antwoord]
        );
        if (result.modifiedCount > 0) { // als er 1 o0f meer onderdelen zijn veranderd of aangepast...
            if (navigate) { //redirect naar het volgende vraagnummer
                res.redirect(`/vragen/${navigate}`); //vragen + het vraagnummer die ik uit de form haal
            } else {
                res.redirect(`/quizResultaten`); //anders, direct naar de quizResultaten
            }
        }
    } else { // als  hij niet ingelogd is, dan word doorgestuurd naar login
        res.redirect(`/login`);
    }
});

return router;

}
```

Zie in line 5 hoe ik de benodigde variables ophaal uit de server.js.

Dit allemaal omdat het het beste werkt voor mijn code, omdat ik het zo goed begrijp, praktisch is en een nette oplossing is, alhoewel het nog net beter kan met een db.js waar ik de waardes in kan storen, zal dat niet mega moeilijk zijn om nog toe te voegen. Komt goed!

**Edit 22 maart 2024 14:00**

Gefixt! er is nu een extre database.js waar alle mongoDB database stuff staat gestored.
Deze ziet er zo uit:
```
const { MongoClient, ServerApiVersion, ObjectId, CommandStartedEvent } = require('mongodb');

// MongoDB connection URI
const uri = `mongodb+srv://${process.env.DB_USERNAME}:${process.env.DB_PASSWORD}@${process.env.DB_HOST}/?retryWrites=true&w=majority`
const client = new MongoClient(uri, {
    serverApi: {
      version: ServerApiVersion.v1,
      strict: true,
      deprecationErrors: true,
    }
})

// Connect to MongoDB
const connectDB = async () => {
    try {
        await client.connect();
        console.log('Connected to MongoDB');
    } catch (err) {
        console.error('Error connecting to MongoDB:', err);
    }
};


// global constants
const db = client.db(process.env.DB_NAME);
const usersCollection = db.collection(process.env.DB_USER_COLLECTION);
const vragenCollection = db.collection(process.env.DB_VRAGEN_COLLECTION);

module.exports = {
  connectDB,
  client,
  ObjectId,
  db,
  usersCollection,
  vragenCollection,
};
```

De function in de routes is daarom ook iets veranderd en we hoeven ook niet meer te vewijzen code met een variable.
Voorbeeld login.js:

```
module.exports = function({ usersCollection }) {

const express = require('express');
const router = express.Router();

const bcrypt = require('bcrypt');
const xss = require('xss');

// Login

router.get('/', (req, res) => {
    // Check if user is already logged in
    if (req.session.user) {
        res.redirect(`/dashboard/${req.session.user._id}`);
    } else {
        res.render('login');
    }
});

router.post('/', async (req, res) => {
    const { username, password } = req.body;
    let sanatisedUsername = xss(username);
    let sanatisedPassword = xss(password);
    
    const user = await usersCollection.findOne({ username: sanatisedUsername });

    if (user) {
        bcrypt.compare(sanatisedPassword, user.password, (err, isMatch) => { //vergelijkt de het wachtwoord en het wachtwoord van de ingevulde user in de database
            if (err) { 
                console.log(err);
            } else if (isMatch) {
                req.session.user = user; // maak een session aan voor de  ingelogde gebruiker
                res.redirect(`/dashboard/${user._id}`);
            } else {
                res.render('login', { error: 'ongeldige gebruikersnaam of wachtwoord' });
            }
        });
    } else {
        res.render('login', { error: 'ongeldige gebruikersnaam of wachtwoord' });
    }
});

return router;

}
```

In het voorbeeld hierboven zie je tevens hoe ik xss toe heb gevoegd. Dit heb ik ook zo gedaan op de register page.

### Feedback vragen

Vragen aan mijn teamleden wat betreft het project:

- Zijn jullie fronties al goed aan het samenwerken en met elkaar bezig? Ik heb daar geen goeie view op
- Hoe ver zijn jullie met de taken? 

Vragen aan de docent(en):
- Geen

### Hulp vragen

- Danny vertelde dat ik op randje mongoose zit. Hoezo op het randje en welke voordelen bieden mongoose me precies?
- Voor het team: de login en registreer pagina's zijn inmiddels al een tijdje af, maar kan een van jullie fronties nog even de background goed stylen en eventueel de rest?