# Wat is een API?

Een Application Programming Interface is een reeks aan regels en protocollen die ervoor zorgen dat developers makkelijker complexe functionaliteit kunnen bouwen. In plaats van dat je complexe code moet schrijven, wordt je voorzien van een makkelijkere syntax. Het is eigenlijk een soort brug, die ervoor zorgt dat je de functionaliteit van een bepaald systeem kunt gebruiken, zonder dat je alles moet begrijpen.

## API's in client-side JavaScript

Client-side API's zijn bovenop de taal gebouwd. Ze vallen meestal in één van twee categorieën:
* **Browser API's**: Deze API's zijn ingebouwde interfaces en functies die geleverd zijn door web browsers. Je hoeft een browser API niet eerst op te halen, je kunt het gelijk gebruiken om de webpagina bijvoorbeeld te manipuleren.  
* **Third-party API's**: Deze API's zijn niet standaard in de browser gebouwd, je moet het meestal ophalen, bijvoorbeeld met de Fetch API, wat een browser API is. Ze worden aangeboden door externe diensten. Zo kun je de gegevens en functionaliteiten makkelijk gebruiken in je eigen applicatie.

# Web API's

Het is de bedoeling dat ik voor dit project een Web API en een externe API gebruik. Ik begon met een Web API, omdat het me lastiger leek om er één te kiezen.
Een aantal API's die mij wel handig leken voor dit project:
* [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API)
* [Fullscreen API](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API)
* [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
* [Pointer Events API](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)
* [Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API)
* [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)

Iets wat heel vervelend aan de signup/inlog formulieren is, is dat wanneer de gebruiker iets invult wat niet aan de criteria voldoet, de pagina opnieuw geladen wordt met een error message. Hierdoor wordt alle form data gewist, wat super vervelend is. Online had ik wat gevonden over de Web Storage API, en nadat m'n klasgenootje hem toegevoegd had en dit probleem bij haar gefixt was, besloot ik me er ook maar in te verdiepen.

De Web Storage API doet wat de naam al zegt, data wordt opgeslagen.
Dit kan op twee manieren:
* `sessionStorage` -> De data word topgeslagen tot de session af is, bijvoorbeeld wanneer het tabblad gesloten wordt. De data gaat niet naar de server toe,
* `localStorage` -> Doet precies hetzelfde als `sessionStorage`, maar de data blijft opgeslagen wanneer het tabblad gesloten en later weer geopend wordt.

Ik heb besloten om voor de `sessionStorage` te gaan. Om de data nou voor altijd op te slaan lijkt me een beetje onnodig.

# Externe API's

Een externe API kiezen leek me wat makkelijker, omdat ik een specifiek concept heb en het daarbij moet passen.
* [Movie quote API](https://github.com/F4R4N/movie-quote/) ->
Ik wilde deze API gebruiken, en op de inlogpagina een random quote uit een film weergeven. Helaas staat de website en documentatie op Heroku, maar tegenwoordig moet je daarvoor betalen en is de website dus niet meer te zien. Ik heb geen idee hoe ik de API kan gebruiken zonder de website.
* [Breaking Bad Quotes API](https://breakingbadquotes.xyz/) ->
Naast de movie quote API wil ik deze het liefst gebruiken. Ik heb Breaking Bad de afgelopen tijd namelijk voor het eerst gekeken. Het past alleen niet bij mijn concept, Breaking Bad is een serie en mijn applicatie gaat over films.
* [Dad joke API](https://icanhazdadjoke.com/) ->
Deze API spreekt voor zich, je krijgt een random dad joke. Er waren een aantal andere API's die grapjes genereerden, maar daar stonden meestal ook racistische en andere NSFW grapjes tussen, wat me niet zo heel gepast leek voor dit project.

## Wat ik wil gebruiken

Mijn idee was eerst om, op de inlog pagina, quotes uit films neer te zetten. Helaas is de API die hiervoor zorgt, zoals ik hierboven heb toegelicht, niet meer te gebruiken, dus moest ik dit plan schrappen. Ik dacht ook nog aan een API die quotes uit series (zoals bijvoorbeeld de Breaking Bad Quotes API) zou genereren, maar aangezien dit project over FILMS gaan kan dat niet echt.

Dus kwam ik bij het volgende idee: een grap genereren. Dit heb ik weleens eerder bij anderen voorbij zien komen, en het leek mij wel leuk om dit aan mijn project toe te voegen.
Een deel van mijn feature is het verwijderen van je account. Daar wil je natuurlijk wel iets van een warning voor krijgen, zodat je niet zomaar je account verwijdert. Dus heb ik dat toegevoegd.

Ik had een handige tutorial gevonden van Wes Bos, en heb het op een simpele manier weten te doen. Ik had namelijk eerder ook al wat dingen geprobeerd met andere API's, maar het wilde gewoon niet echt lukken omdat ik geen duidelijke documentatie kon vinden.

Dit is hoe ik de API fetch:

```
async function fetchTheJoke() {
  const response = await fetch("https://icanhazdadjoke.com", {
    headers: {
      Accept: "application/json",
    },
  });
  return response.json();
}
```

Hier zorg ik ervoor dat er een variabele aangemaakt wordt die een joke bevat, en die wordt vervolgens aan het `theJoke` element toegevoegd, wat een `<p>` element is.

```
async function generateJoke() {
  const { joke } = await fetchTheJoke();
  theJoke.textContent = joke;
}
```

En als laatste wordt er een `eventListener` aan het knopje toegevoegd

```
getJoke.addEventListener("click", generateJoke);
```

Et voilà:

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/ad912924-794e-4fa4-b501-afbaeebd6c9b)

### Bronnen
* [Introductions to web APIs](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction)
* [Dad jokes](https://wesbos.com/javascript/13-ajax-and-fetching-data/76-dad-jokes)