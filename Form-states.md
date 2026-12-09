Feedback en feedforward leren ontwerpen en bouwen voor formulieren.

In Sprint 4 ben je begonnen met het maken van formulierelementen. Misschien heb je er ook al een paar toegepast voor je opdrachtgever: filters, een contactformulier, een zoekveld, een chatformulier of een reactieformulier. Met een goede basis in HTML maak je formulieren toegankelijk en bruikbaar. Met CSS geef je de verschillende *states* vorm in de huisstijl van de opdrachtgever.

<!--In HTML kun je extra regels meegeven als attribuut. Met `required` geef je bijvoorbeeld aan dat een invoerveld verplicht is. Zulke regels vormen een basis voor formuliervalidatie. Browsers bieden daarnaast mogelijkheden in CSS en JavaScript om validatie en feedback verder vorm te geven.-->


### Aanpak

In deze workshop leer je hoe ingebouwde HTML-validatie werkt en welke rol het `invalid` event en CSS-pseudo-classes spelen. Daarna maak je drie demo’s. Je onderzoekt eerst de standaard feedback van de browser,  daarna geef je de verschillende form states vorm met CSS en ten slotte pas je de standaard error melding aan met JavaScript. 

Probeer na deze workshop de nieuwe kennis over formuliervalidatie toe te passen in je huidige project.

## Form States

Een form state is de toestand waarin een formulierveld zich bevindt. Een veld kan bijvoorbeeld verplicht en nog leeg zijn, of juist een geldige invoer bevatten. Duidelijke feedback helpt gebruikers te begrijpen wat er aan de hand is en wat ze kunnen doen.

## Ingebouwde formuliervalidatie per browser

Om de ingebouwde formuliervalidatie van een browser te gebruiken, heb je een `<form>`-element nodig. Met attributen zoals `required` geef je validatieregels mee aan een veld. Als een gebruiker het formulier probeert te versturen terwijl de invoer niet aan die regels voldoet, blokkeert de browser de verzending en toont feedback.

De standaardmelding en de vormgeving ervan kunnen per browser verschillen: 
<!-- De styling maakt voor de eerste demo niet uit.-->

![Voorbeeld van standaardfeedback bij formuliervalidatie](https://github.com/user-attachments/assets/e36a5dcd-26e0-4641-b855-2c72f4b38070)

![Nog een voorbeeld van feedback bij formuliervalidatie](https://github.com/user-attachments/assets/e5500678-6211-4e97-b5a1-77b66d8a78da)


### 🛠️ Demo Ingebouwde formuliervalidatie testen

Als frontender is het verstandig om je werk in verschillende browsers te testen. Eindgebruikers gebruiken mogelijk een andere browser dan jij. Test waar mogelijk ook op een telefoon.

<!-- ![Voorbeeld van verschillende browsers](https://github.com/user-attachments/assets/4c98475b-1769-4585-a0b1-b4acf2884d48) -->

Maak in je `i-love-web`-repo een nieuw HTML-bestand met de naam `validatie.html`. Voeg een formulier toe met een label, een zoekveld en een verzendknop. Maak het zoekveld verplicht met het `required`-attribuut.

Sla het bestand op en probeer het formulier te versturen zonder een zoekterm in te vullen. Vul het daarna wel in en verstuur het opnieuw. Let op wat de browser doet en welke melding wordt getoond.

Test het formulier in verschillende browsers, bijvoorbeeld op je computer en telefoon. Vergelijk de feedback die je ziet. Schrijf met je tafel op het whiteboard welke browsers jullie hebben geïnstalleerd en uitgeprobeerd. 
De tafel met de meeste browsers heeft gewonnen!

Je kunt bijvoorbeeld testen met [Firefox](https://www.firefox.com/), [Chrome](https://www.google.com/chrome/), [Arc](https://arc.net/download), [Edge](https://www.microsoft.com/edge/), [Vivaldi](https://vivaldi.com/download/), [Brave](https://brave.com/download/), [Ladybird](https://ladybird.org), [Samsung Internet](https://www.samsung.com/nl/apps/samsung-internet/), [Polypane](https://polypane.app/), [Orion](https://orionbrowser.com/), [Dolphin](https://dolphin.com/), [Zen Browser](https://zen-browser.app/), [LibreWolf](https://librewolf.net/) en [Servo](https://servo.org/download/). Voor het uitproberen van nieuwe frontendtechnieken bestaan ook testversies, zoals [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/) voor Mac, [Firefox Nightly](https://www.firefox.com/channel/desktop/), [Chrome Canary](https://www.google.com/chrome/canary/), [Edge Canary](https://www.microsoft.com/edge/download/insider), [Vivaldi Snapshot](https://vivaldi.com/blog/desktop/snapshots/) en [Brave Nightly](https://brave.com/download-nightly/).

### Bronnen

- [Client-side form validation: Using built-in form validation — MDN](https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation#using_built-in_form_validation)
<!-- [Form Validation Part 1: Constraint Validation in HTML — CSS-Tricks](https://css-tricks.com/form-validation-part-1-constraint-validation-html/)-->



## Form states vormgeven met CSS

Met CSS kun je formuliervelden vormgeven op basis van hun state. Hiervoor gebruik je pseudo-classes. Je kent al meerdere pseudo-classe, zoals `:hover` voor feedback als je de pointer over een interactief element beweegt, en `:focus` als een element focus krijgt door er naar toe te tabben. 

Pseudo-klassen zijn CSS-selectors die een element stijlen op basis van een bepaalde state of positie.
Hier staan ze allemaal: 
https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-classes

De pseudo-classes `:user-valid` en `:user-invalid`  kan je gebruiken om states van het formulier vorm te geven. 

Hieronder een voorbeeld die een goede invoer groen maakt, en voor een foutieve invoer rode feedback geeft:

```css

input:user-invalid{
  border: 2px solid red;
}

input:user-valid {
  border: 2px solid green;
}

input:user-valid + span::before {
  content: "✓";
  color: green;
}

```



Maar test deze mogelijkheden altijd in verschillende browsers. De ondersteuning en details van form states kunnen per browser verschillen.


### 🛠️ Demo user-valid en user-invalid

Voeg nu CSS toe aan het `validatie.html` bestand. 

Gebruik de pseudo-classes `:user-valid` en `:user-invalid` om de states van het input element te stylen. 

Probeer het formulier te versturen zonder een zoekterm in te vullen. Vul het daarna in en kijk hoe de weergave verandert. Test de CSS ook in de browsers die je bij de eerste demo hebt gebruikt.

Lukt het je ook om feedback te geven als er minimaal 3 karakters moeten worden ingevuld? Tip gebruik het `min-length` attribuut. 

Voeg onder het zoekformulier een tweede formulier toe met een `fieldset`, een `legend` en drie radio-opties. Geef de radio-inputs dezelfde `name` en maak de keuze verplicht. Voeg een verzendknop toe. Test de standaardvalidatie van de browser en kijk hoe de CSS op de states reageert.

💡 Wist je dat checkboxen en radio-elementen al meer dan dertig jaar ongeveer dezelfde vorm hebben? Veel mensen zijn daardoor gewend aan de feedforward die vierkantjes en rondjes in formulieren bieden.


💪 **Extra uitdaging:** :invalid en :valid pseudo-classes kan je ook gebruiken op `fieldset` en `form` elementen. Probeer deze states te stylen als de betreffende inputs goed of fout zijn ingevuld.


💪 **Extra uitdaging:** Met de selector `:has()` kun je ook een element vormgeven op basis van een element dat erin staat, bijvoorbeeld een formulier dat een ongeldig veld bevat. gebruik `:has()` om het formulier een aangepaste achtergrond te geven zodra het een ongeldig veld bevat.

### Bronnen
- [`:user-invalid` — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid)
- [`:user-valid` — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:user-valid)

<!-- 
[Form design: Best practice, research insights and examples](https://web.archive.org/web/20250219081734/https://gerireid.com/forms.html)
- [Styling web forms — MDN](https://developer.mozilla.org/en-US/docs/Learn/Forms/Styling_web_forms)
- [UI pseudo-classes — MDN](https://developer.mozilla.org/en-US/docs/Learn/Forms/UI_pseudo-classes)
- [`:has()` — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
- [Advanced form styling — MDN](https://developer.mozilla.org/en-US/docs/Learn/Forms/Advanced_form_styling)
- [In Loving Memory of Square Checkbox](https://tonsky.me/blog/checkbox/)
-->



## Aangepaste feedback met JavaScript


Formuliervelden kunnen een `invalid` event afvuren wanneer de browser vaststelt dat een veld niet aan de validatieregels voldoet.  

### 3 stappenplan in Javascript
Heeee, dus je kan dit met het 3 stappenplan van javascript gebruiken ?!?

Stap 1: Query de input waar je iets mee wil doen. 

Stap 2: Met een `EventListener` kun je naar het `invalid` event luisteren. 

Stap 3: Vervolgens kun je daar iets mee doen, in plaats van de `classList` kan je met de `setCustomValidity()` een eigen melding instellen.

Dat ziet er bijvoorbeeld zo uit: 

```js

//Stap 3:

input.setCustomValidity("Sorry, maar dit veld mag niet leeg zijn.. Echt niet hoor..");

```
![Voorbeeld custom feedback met javascript](https://github.com/user-attachments/assets/079cbe2f-30cb-49ef-892b-da46cfd97920)

<!-- Een eigen melding blijft actief totdat je die wist. Daarvoor roep je `setCustomValidity('')` aan, bijvoorbeeld zodra de gebruiker het veld aanpast.-->

<!-- <img width="961" height="301" alt="image" src="https://github.com/user-attachments/assets/eb4ef840-a669-401c-b245-0c0ca9b212f3" /> -->




### 🛠️ Demo feedback met JavaScript

Pas in je demo de standaard feedback van de browser aan wanneer het `invalid` event wordt afgevuurd.

Voeg een JavaScript bestand toe aan `validatie.html`. Selecteer daarin het verplichte zoekveld. Koppel een EventListener aan het `invalid` event en stel daarin met `setCustomValidity()` een zelfgekozen melding in. Koppel ook een EventListener aan het `input` event, zodat je de zelf gekozen melding wist zodra de gebruiker het veld aanpast.

Probeer het formulier opnieuw te versturen zonder iets in te vullen. De browser gebruikt nu de zelfgekozen melding. Typ daarna iets in het veld en verstuur het formulier opnieuw. `setCustomValidity('')` wist een eerder ingestelde melding. Als je die melding niet wist, blijft het veld ongeldig, ook wanneer de gebruiker de invoer heeft aangepast.

Pas de melding aan naar een tekst die duidelijk uitlegt wat de gebruiker moet doen. Test de melding daarna in verschillende browsers.


💪 **Extra uitdaging:** met `min-length` kan je aangeven hoeveel karakters minimaal in een input moeten worden ingevoerd, probeer dit eens zelf te maken met JavaScript! 

💪 **Extra uitdaging:** probeer ook voor de radiogroep een eigen validatiemelding met JavaScript te maken. Wis een ingestelde melding met `setCustomValidity('')` zodra de gebruiker een keuze maakt.

### Bronnen
- [`invalid` event — MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/invalid_event)
- [`setCustomValidity()` — MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/setCustomValidity)

<!-- [`input.validity` — MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/validity)
- [`ValidityState` — MDN](https://developer.mozilla.org/en-US/docs/Web/API/ValidityState)
- [Form Validation Part 2: The Constraint Validation API (JavaScript) — CSS-Tricks](https://css-tricks.com/form-validation-part-2-constraint-validation-api-javascript/)-->


## Oefenen met Form States

Pas de kennis over formuliervalidatie, feedback en feedforward toe in je huidige project. Bedenk welke invoer vereist is, welke feedback de gebruiker nodig heeft en hoe de verschillende states passen bij de huisstijl van je opdrachtgever.
