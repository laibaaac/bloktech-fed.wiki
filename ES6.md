ES6 is een coole update van JavaScript die allerlei handige features toevoegt om je code efficiënter en leesbaarder te maken. Hierbij geef ik een paar voorbeelden hoe ik ES6 in mijn code heb geinteregeerd. 

1. Variabele declaraties met "const" en "let":
   In mijn code zie je een paar variablen gedeclareerd met behulp van `const`. Dit is een ES6-functie waarmee je variabelen kunt declareren met meer precisie en flexibiliteit.

```javascript
const quoteBtn = document.getElementById('quoteBtn');
const quoteText = document.getElementById('quoteText');
const copyBtn = document.getElementById('copyBtn');
const message = document.getElementById('message');
const offlineMessage = document.getElementById('offlineMessage');

```

2. Arrow functions:
  Door middel van arrow functions kan je de syntax veel korter maken en geeft je de mogelijkheid om het `this`-context op een slimme manier te binden.
Ik heb ook de arrow function toegepast in mijn code, hier is een voorbeeld

```javascript
function showMessage(messageText) {
  message.innerText = messageText;

  message.classList.add('show');

  setTimeout(() => {
    message.classList.remove('show');
  }, 2000);
}

```


3. String interpolatie:

Hier maak ik gebruik van string interpolatie wanneer je de ontvangen quote bijwerkt in de `quoteText`-tekst. In plaats van omslachtig concatenatiegedoe, kun je gewoon de quote invoegen met behulp van `${data.quote}`. 

```javascript 
function showMessage(messageText) {
  message.innerText = messageText;

  message.classList.add('show');

  setTimeout(() => {
    message.classList.remove('show');
  }, 2000);
}

```



4. Async/await:
   Hier wordt het spannend! Je maakt gebruik van de moderne `async` en `await` keywords in de `getRandomQuote`-functie. Dit maakt het mogelijk om asynchrone code op een meer synchrone en begrijpelijke manier te schrijven. Je wacht gewoon op de voltooiing van de fetch-aanroep met `await`, en je krijgt het resultaat van de promise zonder gedoe met callbacks. 

```javascript 

async function getRandomQuote() {
  try {
    const response = await fetch('https://api.kanye.rest');
    const data = await response.json();
    quoteText.innerText = data.quote;
  } catch (error) {
    console.log('Error:', error);
  }
}

```




5. Fetch API:
   In plaats van ouderwetse XMLHttpRequests, maak ik gebruik van de  Fetch API om gegevens op te halen van de Kanye West API. Dit is een gestroomlijnde en moderne manier om HTTP-verzoeken te doen in JavaScript. Hier kan je in de fetch gewoon de URL van de API gooien en dan fetch je al de API. 
Voorbeeld 
```javascript 

async function getRandomQuote() {
  try {
    const response = await fetch('https://api.kanye.rest');
    const data = await response.json();
    quoteText.innerText = data.quote;
  } catch (error) {
    console.log('Error:', error);
  }
}

```

Dit zijn maar een paar voorbeelden van hoe je ES6 hebt geïntegreerd in je code. Er zijn nog veel meer coole features, zoals classes, modules, destructuring, en nog veel meer. Het gebruik van ES6 maakt je code niet alleen cooler, maar ook makkelijker te onderhouden en te begrijpen. Keep up the good work met het implementeren van ES6 in je code! 🚀