# Uitleg
**Wat is een third party API precies?**
Een third-party API is een set van regels en functies die door een externe partij worden aangeboden om functionaliteit of gegevens te delen met andere applicaties. Het stelt ontwikkelaars in staat om gebruik te maken van de diensten of gegevens van een externe bron zonder zelf de volledige functionaliteit te hoeven ontwikkelen.

# Keuze
Voor de third party API heb ik voor de [Kanye West](https://kanye.rest/) gekozen. Ik vind sommige uitspraken/ quotes van Kanye West hilarisch, hij zegt echt soms bs 😂
Ik zag dat er een gratis API was van de Kanye West quotes, dus ik dacht dat dit perfect zou zijn om te implementeren in mijn applicatie voor FED-2

# Werking
Hoe werkt de Kanye West API precies? 
Zie hieronder hoe de API precies werkt:

Endpoint: Het belangrijkste eindpunt van de API is https://api.kanye.rest/. Door een HTTP GET-verzoek naar dit eindpunt te sturen, kun je een willekeurige Kanye West-quote ontvangen.

Verzoek verzenden: Om een quote op te halen, stuur je een HTTP GET-verzoek naar het eindpunt. Dit kan bijvoorbeeld gedaan worden met behulp van de fetch-functie in JavaScript, zoals te zien is in het codevoorbeeld dat je eerder hebt gedeeld.

Reactie ontvangen: De API stuurt een JSON-respons terug met de quote-informatie. De respons kan worden verwerkt in de then-callback van de fetch-functie, zoals te zien is in het codevoorbeeld.

Gegevens gebruiken: In de respons is het veld quote aanwezig, dat de willekeurige quote van Kanye West bevat. Je kunt deze quote gebruiken zoals je wilt in je applicatie, bijvoorbeeld door deze weer te geven aan de gebruiker.

# Implementatie
Zo heb ik de API in javascript geïmplementeerd:

```javascript
 const getRandomQuote = () => {
      fetch('https://api.kanye.rest')
        .then(response => response.json())
        .then(data => {
          quoteText.innerText = data.quote;
        })
        .catch(error => {
          console.log('Error:', error);
        });
    };

```
