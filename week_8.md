## week_8

...

### Product

#### In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?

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


### Proces

#### Welke oplossingen kan ik gebruiken in mijn product?


#### Welke is het meest geschikt en waarom?


### Feedback vragen

Vragen aan mijn teamleden wat betreft het project:

- Welke html pagina's kan ik nou gaan .ejs'en?
- Hoever zijn jullie daarin?

Vragen aan de docent(en):
- x

### Hulp vragen

- x