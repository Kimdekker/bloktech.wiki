## week_8

In week 8 was er een hoop te doen, want alles moest nog samenkomen en ik moest een hoop `EJS` frameworks maken en daarbij een hoop routes coderen. Uiteindelijk is alles redelijk gelukt.

### Product

#### In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?

Ik startte de week met de endpoint strings die opgeslagen stonden in mn database mee te nemen jn m'n fetch URL:
Wat uiteindelijk was gelukt. Vanaf hier (zie afbeelding) zal thomas alles kunnen stylen en zo maken dat ik vervolgens de backend shizzle er weer op toe kan passen.
<img width="1194" alt="4444" src="https://github.com/Kimdekker/bloktech/assets/95023344/ba053067-3a5c-45b6-b7bc-a595d86712d7">


Verder moest ik me deze week verdiepen in veel dingen die te maken hebben met communiceren tussen een Data API en de eigen database. Was niet mega ingewikkeld,. maar vooral heel veel werk en trail en erroring.

Zo moest ik uitvinden hoe ik met 2 data API's van RIJKS, want ja het zijn er 2 > de collection en de details (waar je meer details van 1 werk kan krijgen). Hierin tussen kan je verbinding leggen met elkaar via de `objectNumber`. De objectNumber heb ik dan ook veel gebruikt in URL's zodat ik daar handig de params uit kan halen.


Dan heb ik heel veel dingen gedaan, zoals:

Hier was ik bezig om een object te posten naar de database, maar dat kostte een paar versies voor ik goed wist wat werkt en niet.

```
router.post('/addArtObject', (req, res) => {
    const artObjectNumber = req.session.artObjectNumber; // Vraag artObjectNumber op vanuit session
    const userId = req.session.user;
  
    User.updateOne(
      { _id: userId },
      { $push: { mijnArtObjecten: { objectNumber: artObjectNumber, objectFound: false } } }
    )
    // .then(() => res.redirect('/myArtworks')) // Redirect to the myArtworks page
    .catch(err => console.error(err)); // Handle errors
  });
```

Hieronder heb ik even wat gepuzzeld aan ajax, wat zou moeten zorgen dat iets eerst checkt of iets er al is voor hij het post, maar dat was ook niet helemaal wat ik zocht.

ajax
```
$.ajax({
    type: "POST",
    url: '/quizResultaten',
    data: jouwData,
    success: function(response) {
        if (response.status === 'success') {
            // Werk de pagina bij met de nieuwe gegevens
        } else {
            // Toon een foutmelding
        }
    },
    error: function(error) {
        // Behandel de fout
    }
});
```

En hier dacht ik dat ik geen goeie fetch uit kon voeren omdat iets niet compatible was in de URL, dus dacht ik, ik JSON'ify het stukje en dan wordt het een string...

```
    let element = document.getElementById("kunstwerkFoto");
    let className = element.className;

    fetch('/updateObject', {
      method: 'POST',
      headers: {
          'Content-Type': 'application/json',
      },

      body: JSON.stringify({ objectNumber: className }),
  })
  .then(response => response.json())
  .then(data => {
      console.log('Success:', data);
  })
  .catch((error) => {
      console.error('Error:', error);
  });
```

Dit hierboven waren allemaal failed attempts, maar ik heb allemaal betere opties gevonden die goed werkte, waardoor het allemaal best fijn werkt. Back-end is meer dan finished, zo in mn eentje vind ik dat er een hoop goed werkt.

Ook moest ik de final CSS ermee toevoegen, wat ervoor zorgte dat ik veel werk moest doen om het compatible te maken, en dat lukte niet zo lekker, omdat t allemaal een beetje door de war was aangeleverd (in verschillende repo's, verschillende soorten code opbouw, img'es verzamelen, scrip
![oo en info](https://github.com/Kimdekker/bloktech/assets/95023344/ff7b546f-43c8-4897-a696-50d05955b639)
![quiz](https://github.com/Kimdekker/bloktech/assets/95023344/09dc6f28-76ce-4e74-a0bf-e98b084ec599)
![quizresultaten](https://github.com/Kimdekker/bloktech/assets/95023344/e5a76cd9-7fc3-4ac6-83b5-23f50ce0d119)
t linken
![account](https://github.com/Kimdekker/bloktech/assets/95023344/a8709bca-e0d8-43bc-8cd1-9e295c5ee0be)
![favorites](https://github.com/Kimdekker/bloktech/assets/95023344/a2f4fe59-5636-4be2-9a13-a3c17397557e)
![index](https://github.com/Kimdekker/bloktech/assets/95023344/715d7c1e-1e18-41cf-bbcf-a303db640ccd)
 etc.). 
<img width="449" alt="rert" src="https://github.com/Kimdekker/bloktech/assets/95023344/02c388a3-0278-45e5-b111-f23aae1cf365">


Dat laatste heb ik uiteindelijk een beetje terug geschoven in mijn fronties, omdat die meer weten van hun stukken Front-End.
Daardoor moest ik de fronties ook nog vertellen hoe de dev-kim branche werkte en hoe ze de server konden laten draaien via terminal.

...Vervolgens heb ik alle CSS die niet goed was laten verbeteren, en heb daarna alle `EJS` aangepast zodat de classes overeen komen met elkaar. Vervolgens alles gepulled en gemerged met de main, eventuele merge conficts opgelost en nodige branches gemaakt om netjes te fixen.

Daarna heb ik nog routes gemaakt voor de zoek en resultaten pagina, zodat die ook lekker mee kan met de rest.

Ik heb deze week dus heel veel routes aangemaakt, nog veel nieuwe backend gemaakt, veel van geleerd ook weer, heb nu wel echt helemaal door wat er elke keer moet gebeuren om dingen te laten werken.

Als laatst heb ik ervoor gezorgd dat er op elke route een `if else` start met de vraag of er een user is ingelogd, zo ja start de code, zo nee, direct naar login.

### Proces

#### Welke oplossingen kan ik gebruiken in mijn product?

Uiteindelijk is alles gewoon gelukt op de manieren hoe ik het bijvoorbeeld vorige week ook deed. Fetchen met axios, MongoDB gebruiken. Heb nog een attempt gedaan om op 1 route wel mongoose te gebruiken, maar dat werkte natuurlijk alsnog niet, jammer...

Ik heb uiteindelijk gekozen om 2 routes wel in de `server.js` te zetten, omdat ze niet wilden meewerken in de /routes folder, omdat er een stukje middelware miste en die kon ik in a weird way niet in die route plaatsen. Het ging om de middleware om de URL te `parseren`.

Verder ging het proces gewoon als volgt: bouwen, bouwen, bouwen. Zoals ik zei, ook weer veel van geleerd.


#### Welke is het meest geschikt en waarom?

Uiteidelijk heb ik voor alles de meest effectieve en snelle manier gebruikt, wat betekende: veel herhalen en zorgen dat het een beetje 1 geheel wordt. Wat uiteindelijk prima is gelukt. 


### Wat had ik graag nog willen doen, maar niet aan toe gekomen:

- Zoek functie maken
- Mongoose toepassen
- Front end minder statisch maken
- React componenten toepassen
- Een pagina maken om de niet gevonden, maar wel opgeslagen objecten te kunnen verder zoeken. Dat kan nu niet.

Vragen aan de docent(en):
- x

### Hulp vragen

- x