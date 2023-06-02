# Wat is een API?

Een Application Programming Interface is een reeks aan regels en protocollen die ervoor zorgen dat developers makkelijker complexe functionaliteit kunnen bouwen. In plaats van dat je complexe code moet schrijven, wordt je voorzien van een makkelijkere syntax. Het is eigenlijk een soort brug, die ervoor zorgt dat je de functionaliteit van een bepaald systeem kunt gebruiken, zonder dat je alles moet begrijpen.

## API's in client-side JavaScript

Client-side API's zijn bovenop de taal gebouwd. Ze vallen meestal in één van twee categorieën:
* **Browser API's**: Deze API's zijn ingebouwde interfaces en functies die geleverd zijn door web browsers. Je hoeft een browser API niet eerst op te halen, je kunt het gelijk gebruiken om de webpagina bijvoorbeeld te manipuleren.  
* **Third-party API's**: Deze API's zijn niet standaard in de browser gebouwd, je moet het meestal ophalen, bijvoorbeeld met de Fetch API, wat een browser API is. Ze worden aangeboden door externe diensten. Zo kun je de gegevens en functionaliteiten makkelijk gebruiken in je eigen applicatie.

# Web API's

Het is de bedoeling dat ik voor dit project een Web API en een externe API gebruik. Ik begon met een Web API, omdat het me lastiger leek om er één te kiezen.
Een aantal API's die mij wel handig leken voor dit project:
* [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) -> laat een website wachtwoorden opslaan en ophalen.
* [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) -> Hiermee kun je asynchroon veranderingen in het kruispunt met een element of een element binnen een vieuwpoort observeren. Ik weet niet hoe ik het beter kan uitleggen maar je kunt er wel, bijvoorbeeld, mooie lijsten maken waarbij het scrollen er mooi uitziet.
* [Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API) -> Hiermee kun je fysieke feedback in de vorm van het laten trillen van de telefoon naar de gebruiker sturen. Leek me leuk om aan het formulier toe te voegen, maar omdat je er alleen op een laptop/computer naar kijkt heeft het niet zoveel zin.
* [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) -> Hiermee kun je key/value pairs opslaan, zoals in dit geval uit een formulier. Deze wilde ik eerst gebruiken, omdat ik er dan voor zou kunnen zorgen dat, wanneer je pagina herladen wordt omdat je een error message krijgt, de data in het formulier in het formulier blijft staan. Helaas is dit mij niet gelukt en heb ik toch voor een ander gekozen.

Na een hele lange avond waarin ik van alles met de Web Storage API geprobeerd heb, heb ik ervoor gekozen om voor de Intersection Observer API te gaan. Ik ben er niet zo blij mee als ik zou zijn met de Web Storage API, maar goed, ik moet het er maar mee doen.

Een voorbeeld van hoe je het gebruikt:
```
document.addEventListener("DOMContentLoaded", () => {
  const section = document.querySelector(".container");

  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("visible");
      } else {
        entry.target.classList.remove("visible");
      }
    });
  });
  observer.observe(section);
});
```

In dit voorbeeld wordt er, wanneer de DOM volledig geladen is, een nieuwe `IntersectionObserver` aangemaakt. Hij zorgt ervoor dat, wanneer het element in beeld komt, de class `visible` wordt toegevoegd. Dit is de class die al op het element zit:

```
 .animate {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 1s ease, transform 1s ease;
  }
```

En dit is de `visible` class in m'n CSS:

```
 .visible {
    opacity: 1;
    transform: translateY(0);
  }
```

Met deze code wordt er dus voor gezorgd dat het element op een mooie manier in beeld komt.
Het resultaat:

![intersectionobserver1](https://github.com/romyjkk/blok-tech-23/assets/98404201/5ca4a874-0637-4ab2-abdb-b7b88b4bc5ea)

Nog een ander voorbeeld, van een lijst. Naar boven is het mooier omdat naar beneden de navigatie in de weg zit:
![intersectionobserver2](https://github.com/romyjkk/blok-tech-23/assets/98404201/ca125a74-8e5c-4cc9-9411-b0b2c9ffd530)

# Externe API's

Een externe API kiezen leek me wat makkelijker, omdat ik een specifiek concept heb en het daarbij moet passen.
* [Movie quote API](https://github.com/F4R4N/movie-quote/) ->
Ik wilde deze API gebruiken, en op de inlogpagina een random quote uit een film weergeven. Helaas staat de website en documentatie op Heroku, maar tegenwoordig moet je daarvoor betalen en is de website dus niet meer te zien. Ik heb geen idee hoe ik de API kan gebruiken zonder de website.
* [Breaking Bad Quotes API](https://breakingbadquotes.xyz/) ->
Naast de movie quote API wil ik deze het liefst gebruiken. Ik heb Breaking Bad de afgelopen tijd namelijk voor het eerst gekeken. Het past alleen niet bij mijn concept, Breaking Bad is een serie en mijn applicatie gaat over films.
* [Dad joke API](https://icanhazdadjoke.com/) ->
Deze API spreekt voor zich, je krijgt een random dad joke. Er waren een aantal andere API's die grapjes genereerden, maar daar stonden meestal ook racistische en andere NSFW grapjes tussen, wat me niet zo heel gepast leek voor dit project.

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
* [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
* [Dad jokes](https://wesbos.com/javascript/13-ajax-and-fetching-data/76-dad-jokes)
* [ChatGPT](https://chat.openai.com/)