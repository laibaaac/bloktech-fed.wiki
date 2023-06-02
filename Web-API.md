# Uitleg
Een web API is als een ober die informatie en verzoeken doorgeeft tussen verschillende softwaretoepassingen, zodat ze met elkaar kunnen communiceren en gegevens kunnen uitwisselen via het web.
Voor het vak FED2 moesten wij web api's gebruiken en die kunnen aanpassen aan je concept. 

Ik heb de volgende web api's gebruikt
- clipboard api
- keyboard api
- window: online event
- window: offline event

# Toepassing clipboard api
Mijn concept gaat over het genereren van quotes van Kanye West. Stel je voor de gebruiker vindt het zo een geweldige quote, die wilt het kopieren. Hoe maak ik dit makkelijker?

Nou op mijn applicatie kan de gebruiker door middel van een button de quote makkelijker kunnen kopieren. 

```javascript
 const copyQuoteToClipboard = () => {
      const quote = quoteText.innerText;
      if (quote.trim() === '') {
        showMessage('Get a quote first!');
        return;
      }
  
      navigator.clipboard.writeText(quote)
        .then(() => {
          console.log('Quote copied to clipboard:', quote);
          showMessage('Quote copied!');
        })
        .catch(error => {
          console.log('Error copying quote to clipboard:', error);
        });
    }; 

```

# Toepassing Keyboard api
Wat als een gebruiker een lichamelijke beperking heeft of gewoon lui is, hoe kan de gebruiker makkelijk een quote kopieren?
Hiervoor gebruik ik mijn keyboard api. De quotes kunnen gekopieerd worden met ALLEEN de "c" toets. 

```javascript
 document.addEventListener('keydown', event => {
      if (event.key === 'c' || event.key === 'C') {
        copyQuoteToClipboard();
      }
    });
  
   
    copyBtn.addEventListener('click', copyQuoteToClipboard);


    });
```

# Toepassing window: online event
Wat als gebruiker in de trein zit en die onder tunnel gaat, dus het wordt steeds geswitch van online naar offline. 
Hierdoor kan de gebruiker geen quotes genereren, omdat ze geen verbinding hebben. Hoe geef ik dit weer aan de gebruiker (progressive enhancement)?

Hiervoor gebruik ik het window: online event, door dit kan ik vanuit mijn javascript bekijken als de gebruiker wel of geen verbinding heeft. 


```javascript

    // Function to handle online event
    const handleOnline = () => {
      offlineMessage.style.display = 'none'; // Hide the offline message when online
    };
 window.addEventListener('online', handleOnline);
```



# Toepassing window: offline event
Als de gebruiker offline is, zit de gebruiker dit bericht "You are offline" "Please check your internet connection."
Wanneer de gebruiker weer wifi heeft, verdwijnt dit bericht. 

```html
<div id="offlineMessage" style="display: none;">
        <h2>You are offline</h2>
        <p>Please check your internet connection.</p>
      </div>
```



```javascript

   const handleOffline = () => {
      offlineMessage.style.display = 'block'; // Show the offline message when offline
    };

    window.addEventListener('offline', handleOffline);
```




