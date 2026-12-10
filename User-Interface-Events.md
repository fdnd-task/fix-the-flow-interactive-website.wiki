Als een gebruiker interactie heeft met een website, moet je goede feedback tonen zodat een gebruiker weet of de actie gelukt is. 

Om een interactie te coderen gebruik je in javascript het 3 stappenplan. Eerst moet je het element in de DOM selecteren waar je iets mee wil, daarna koppel je daar een event aan, daarna kan je met een CSS class feedback tonen. 

### Aanpak
In deze workshop ga je eerst leren wat de _EventListener_ doet en welke _events_ er zoal in javascript bestaan. Daarna ga je oefenen met het javascript 3 stappenplan in de deeltaak UI Events, die gaan we woensdag in de workshop bespreken. 


## User Interface Events

In een browser zijn veel verschillende vormen van interactie mogelijk. Deze worden User Interface Events (UI Events) genoemd.

Met _UI Events_ kan je met javascript gebruikersinteractie afhandelen, zoals muis, touch en toetsenbord.

Zo kan je bijvoorbeeld iets doen als een gebruiker op een button klikt:

```html
<button class="show-more">Toon meer</button>
```

```js
let showMoreButton = document.querySelector('.show-more');

showMoreButton.addEventListener('click', function(){
    //feedback tonen   
});
```


### De anatomie van de EventListener
De `EventListener` in javascript 'luistert' naar wat een gebruiker doet op de website. MDN schrijft 
> ”An EventListener is a function that is called whenever an event of the specified type occurs.”

De EventListener werkt als volgt:

<img width="640" alt="" src="https://github.com/user-attachments/assets/87cd8e17-bcdd-4fe2-8399-7a760fdbbff7" />

Aan een DOM element wordt een _event handler_ gekoppeld. Het _event type_ bepaalt welke interactie wordt opgevangen. De _callback function_ wordt uitgevoerd als het event plaatsvindt. Aan deze functie wordt een _event object_ meegegeven met informatie. 

### Event types
Het _event type_ bepaalt welke interactie wordt opgevangen. Je kent de "click" en de "mouseover", maar er zijn er nog veel meer die ja kan gebruiken. 

#### Opdracht
Bekijk de verschillende events die elementen kunnen afvuren op [https://developer.mozilla.org/docs/Web/API/Element#events](https://developer.mozilla.org/docs/Web/API/Element)

Schrijf met je tafel 5 events op het whiteboard, die je denkt te kunnen gaan gebruiken in je werk en schets er ook een voorbeeld bij.


### Event properties

De meeste _events_ hebben standaard _properties_ als ze worden uitgevoerd. Zoals een _type_, _target_ en _timeStamp_

```js
button.addEventListener("click", function(event) {
  console.log(event.type);      // "click"
  console.log(event.target);    // element clicked
  console.log(event.timeStamp); // when element was created
});
```

### 🛠️ Demo Event Properties loggen

Om te leren wat voor properties events hebben ga je een demo maken en de event properties loggen in de console. 

`Console.log()` is je vriend…

Open je code editor en maak een blanco HTML pagina met de naam `event-properties.html`, en sla deze op in jouw i-love-web repo. 
Voeg een button element aan de HTML toe.    
Voeg een `<script>` en `</script>` tag onderaan de `<body>` van de HTML pagina.    

Gebruik de `querySelector` om het button element op te zoeken in de DOM, en bewaar het in een variabele.    
Gebruik bovenstaand JavaScript snippet om te loggen wat de verschillende event properties doen. 


### 🛠️ Demo Mouse events

Voor deze demo ga je loggen wat voor properties van het _mouse events_ je zou kunnen gebruiken. 

Lees eerst de uitleg over [Mouse events op MDN](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent).   
Voeg aan je demo meerdere `console.log()` toe met verschillende properties. 
Schrijf per log een comment met uitleg.    
Bijvoorbeeld:
```js
  console.log(event.screenX) //horizontale positie van de pointer
```

Tip: Je kan ook het Event object zelf loggen en bekijken wat voor properties er allemaal beschikbaar zijn in de console. 

💪 Advanced: log de positie van de pointer als die over het scherm beweegt. Onderzoek welke EventListener je daarvoor kan gebruiken. 


### 🛠️ Demo Keyboard events

Voor deze demo ga je proberen toetsen te loggen met het _keydown event_.

Lees eerst de uitleg over [Keyboard events op MDN](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) en klik door naar de pagina over het _keydown event_. 

Maak een nieuwe EventListener aan voor het keydown event.   
En probeer verschillende toetsen te loggen.    
Probeer je naam te schrijven in de console ...    

Om te checken welke properties allemaal beschikbaar zijn op het _keydown event_ kan je het Event object zelf ook loggen...

💪 Advanced: Sla de letters die worden getypt op in een variabele en log ze als er op enter toets wordt gedrukt.


## Oefenen met UI Events

Om te oefenen met verschillende UI Events, animatie en feedback, hebben we de deeltaak "UI Events" voor je klaargemaakt. Alles wat je hierin leert, kun je daarna toepassen in deze leertaak, voor je opdrachtgever.

Voer de [UI Events deeltaak](https://github.com/fdnd-task/ui-events/) uit, en ga daarna door met de leertaak.



### Bronnen

- [Introduction to events, MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Events)
- [UI Events, MDN](https://developer.mozilla.org/en-US/docs/Web/API/UI_Events)

