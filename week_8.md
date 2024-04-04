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