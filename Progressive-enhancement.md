# Uitleg
Progressive enhancement is het stapsgewijs verbeteren van een website of applicatie, waarbij je begint met een basisversie die werkt op alle apparaten en browsers, en geleidelijk geavanceerdere functies toevoegt voor gebruikers met moderne browsers en apparaten.
Ook stel je voor dat de javascript uit staat, wat is precies de fallback in bijvoorbeeld html?
Om progressive enhancement toe te passen, wordt er ook rekening gehouden met verschillende fallbacks. 

# Enhancement in app

## Javascript disabled 
Wanneer een gebruiker javascript uit heeft staan, kan de gebruiker geen random quote genereren. De gebruiker krijgt dan vanuit de HTML het bericht "Your JavaScript is disabled. Without it, our web app won't be able to share Kanye West his wisdom."

### implementatie 
```html
    <!-- wanneer de javascript niet aan staat -->
    <noscript>
        <section>
           <p>
              Your JavaScript is disabled. Without it, our web app won't be able to share Kanye West his wisdom.
           </p>
        </section>
     </noscript>
```

## Offline support 
Wat als gebruiker in de trein zit en die onder tunnel gaat, dus het wordt steeds geswitch van online naar offline. Hierdoor kan de gebruiker geen quotes genereren, omdat ze geen verbinding hebben. Hoe weergeef ik dit  aan de gebruiker ?

Hiervoor gebruik ik het window:online event en window:offline, door dit kan ik vanuit mijn javascript bekijken als de gebruiker wel of geen verbinding heeft.

Zie meer voor implementatie bij [web api](https://github.com/laibaaac/bloktech-fed/wiki/Web-API#toepassing-window-online-event)

