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

# Externe API's

Een externe API kiezen leek me wat makkelijker, omdat ik een specifiek concept heb en het daarbij moet passen.
* [Movie quote API](https://github.com/F4R4N/movie-quote/)
Ik wilde deze API gebruiken, en op de inlogpagina een random quote uit een film weergeven. Helaas staat de website en documentatie op Heroku, maar tegenwoordig moet je daarvoor betalen en is de website dus niet meer te zien. Ik heb geen idee hoe ik de API kan gebruiken zonder de website.
* [The Movie Database](https://developer.themoviedb.org/docs)
Ik heb deze API bekeken omdat het een "movie" database is, dat sluit dus perfect bij mijn concept aan. Er staan hier ook geen quotes in, dus ik weet niet zo goed hoe ik deze database zou gebruiken.
* [Breaking Bad Quotes API](https://breakingbadquotes.xyz/)
Naast de movie quote API wil ik deze het liefst gebruiken. Ik heb Breaking Bad de afgelopen tijd namelijk voor het eerst gekeken. Het past alleen niet bij mijn concept, Breaking Bad is een serie en mijn applicatie gaat over films.
* [Harry Potter API](https://hp-api.onrender.com/)
Harry Potter is mijn favoriete filmreeks, dus daarom zat ik hier ook al naar te kijken. Er staan helaas geen quotes in, dus weet ik niet hoeveel ik eraan heb.
* [Trakt API](https://trakt.docs.apiary.io/#reference/lists/list-comments/get-popular-movies)
Een API met film en TV data
* [Web Series Quotes](https://github.com/yogeshwaran01/web-series-quotes)
Nog een quote API maar weer alleen voor series!!
* [Joke API](https://sv443.net/jokeapi/v2/#wrappers)
Ook iets leuks, het hoort niet echt bij m'n concept maar het is wel leuk.

## Wat ik wil gebruiken

Ik heb er uiteindelijk voor gekozen om voor the Movie Database API te gaan. Er is veel documentatie, en er zijn veel tutorials. Ik wilde er graag voor zorgen dat, op de statische matcher pagina, je steeds een andere film te zien krijgt. Eerst standaard, en als er nog tijd is, wanneer je swiped.



### Bronnen
* [Introductions to web APIs](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction)
* [The Movie Database API](https://developer.themoviedb.org/docs)
* [TMDB API - Top rated movies](https://developer.themoviedb.org/reference/movie-top-rated-list)