Als een gebruiker interactie heeft met een website, moet je goede feedback tonen zodat een gebruiker weet of de actie gelukt is. 

Om een interactie te coderen gebruik je in javascript het 3 stappenplan. Eerst moet je het element in de DOM selecteren waar je iets mee wil, daarna koppel je daar een event aan, daarna kan je met een CSS class feedback tonen. 

### Aanpak
In deze workshop ga je eerst leren wat de _EventListener_ doet en voor _events_ er in javascript bestaan. Daarna ga je oefenen met het javascript 3 stappenplan in de deeltaak UI Events. 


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

### Eventtypes

### Mouse events

### Keyboard events





## Oefenen met UI Events

Om te oefenen met verschillende UI Events, animatie en feedback, hebben we de deeltaak "UI Events" voor je klaargemaakt. Alles wat je hierin leert, kun je daarna toepassen in deze leertaak, voor je opdrachtgever.

Voer de [UI Events deeltaak](https://github.com/fdnd-task/ui-events/) uit, en ga daarna door met de leertaak.



### Bronnen

- [If you only know one thing about JavaScript, this is what I would recommend](https://css-tricks.com/video-screencasts/150-hey-designers-know-one-thing-javascript-recommend/)
- [UI Events @ MDN](https://developer.mozilla.org/en-US/docs/Web/API/UI_Events)
