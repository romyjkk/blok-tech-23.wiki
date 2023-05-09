# Linters

Een linter is een tool die je code analyseert en errors, bugs en styling errors opmerkt en aangeeft. Dit is handig om bugs te fixen en om ervoor te zorgen dat je code consistent blijft. Zo gebruiken sommigen `" "` voor strings, maar anderen `' '`. Dit is bij ESLint in te stellen, waardoor het gecheckt wordt en wanneer je de andere quotes gebruikt je een error krijgt. Het gaat dus vooral om de functionaliteit van de code.

## [ESLint](https://eslint.org/)
![image](https://user-images.githubusercontent.com/98404201/236820256-b037c301-9578-43dd-bc8a-2c73b41354e2.png)

ESLint is 1 van de beste linters op de markt. Je kunt het via de command line gebruiken, wat iets complexer is, maar ook als extension van Visual Studio Code. Ik heb het via de command line geïnstalleerd en daar kreeg ik verschillende vragen over hoe ik mijn code schrijf, wat voor tools ik gebruik, etc. waar de instellingen op aangepast worden. Een voorbeeld is de vraag of ik wel of geen semi-colons `;` gebruikte. Wanneer alle vragen gesteld zijn, maakt hij een bestand binnen je project aan, je kunt kiezen uit verschillende soorten, zelf heb ik voor `.json` gekozen. Dit bestand ziet er als volgt uit:
![image](https://user-images.githubusercontent.com/98404201/236820010-2e3f5c0a-181d-4992-a69f-192647f66588.png)

Er zijn nog veel meer instellingen die je toe kunt voegen, maar dit zijn de basics. Je kunt het zelf aanpassen in het bestand, wat heel fijn is, je hoeft het niet helemaal opnieuw te installeren.

## [JSLint](https://www.jslint.com/)
![image](https://user-images.githubusercontent.com/98404201/236820371-ad3e9d61-8dba-420d-a684-4657eb385cae.png)

Net zoals ESLint is JSLint op verschillende manieren te installeren. De makkelijkste manier is natuurlijk via de code editor zelf, als extension:
![image](https://user-images.githubusercontent.com/98404201/236820717-7be4a9b0-1d3e-4fc7-8aa8-c039d6b7ed75.png)

Helaas kun je met JSLint geen custom regels toevoegen en kun je ook niks verwijderen. Dat is jammer. Ook ziet de website er niet heel overzichtelijk uit, het was even zoeken waar ik moest zijn.

## [CSS Lint](http://csslint.net/)
CSS Lint is een andere linter dan de twee die ik hiervoor heb beschreven. De naam zegt het al, het is een CSS linter. Zelf wil ik dit graag in mijn project gebruiken, omdat mijn CSS vaak rommelig is.
Je hoeft niks te installeren om deze linter te gebruiken, het is gewoon een website waar je de code in kunt gooien:
| Plak hier je code | Hier zie je alle errors | Hier zie je alle errors maar dan visueel weergeven in je code |
|:--:|:--:|:--:|
| ![image](https://user-images.githubusercontent.com/98404201/236818749-75666821-4590-414c-bba6-f47621e92e0a.png) | ![image](https://user-images.githubusercontent.com/98404201/236818434-d1f57133-ea2a-4a03-9f00-6670c96cd382.png) | ![image](https://user-images.githubusercontent.com/98404201/236818515-baf409ca-dac2-434d-bfb0-10179b00df8f.png) |

Ik heb SCSS code in de tool geplakt, wat natuurlijk nog meer errors geeft omdat er normale CSS wordt verwacht.

### Vergelijken
Ik heb gekeken naar de drie verschillende linters, nu wil ik ze gaan vergelijken.
| | ESLint | JSLint | CSS Lint |
|:----|:------:|:------:|:--------:|
| Installatie |  Makkelijk | Te doen | N.v.t |
| Uitgebracht in | 2013 | 2013 | 2011 |
| Gebruik | Makkelijk | Makkelijk | Makkelijk |
| Customizable | Ja | Nee | Nee |

Ik heb uiteindelijk voor ESLint gekozen. Deze hebben we gezamenlijk geïnstalleerd in de les en het lijkt mij prima te werken. Het is vrij makkelijk om instellingen aan te passen of toe te voegen, zoals bijvoorbeeld het gebruik van `"` of `'`.
Om de linter te runnen, typ je `npx eslint yourfile.js`. Ik heb een run script gemaakt, genaamd `lint`, die mijn `server.js` bestand door de linter heen haalt. Dat is nu nog het enige JS bestand wat ik gebruik, dus werkt dat prima. Door nu `npm run lint` in mijn console te typen, haalt hij hem door de linter heen.

# Formatters

Een formatter zorgt ervoor dat je code netjes geformateerd is volgens de syntax van de taal. Zo wordt ervoor gezorgd dat de nesting klopt, waardoor het veel makkelijker te lezen is. Het gaat dus vooral om het uiterlijk van de code.
Er zijn formatters die veel verschillende talen formatteren, maar er zijn ook language specific formatters, die bijvoorbeeld alleen CSS formateren.

## [Prettier](https://prettier.io/)
Prettier is een code formatter voor veel verschillende talen, waaronder JavaScript, JSON, CSS, SCSS, HTML en nog veel meer. Met een simpele shortcut kun je je file laten formateren, je hoeft je bestand alleen maar op te slaan.

## [Unibeautify](https://unibeautify.com/)
Unibeautify is nog een formatter die voor verschillende talen geschikt is. Je kunt de formater activeren met een makkelijke shortcut.

Ik heb voor Prettier gekozen, omdat ik die al vaker voorbij heb zien komen. De meesten werken vrijwel hetzelfde, dus voor mij maakt het niet zoveel uit welke ik gebruik. Ik let er meestal zelf op dat de nesting klopt, maar het is wel handig om te hebben voor het geval ik het een keer vergeet/verkeerd doe.

### Sources
-  [Linters](https://en.wikipedia.org/wiki/Lint_(software))
- [Formatters](http://www.semdesigns.com/Products/Formatters/#:~:text=A%20source%20code%20formatter%20accepts,normalized%20case%20for%20identifiers%2C%20etc.)
- [Linting tools voor web development](https://www.uplers.com/blog/front-end-linting-tools-for-web-development/)
- [JSLint docs](https://github.com/jslint-org/jslint#directive-jslint)
- [Verschillende formatters](https://github.com/rishirdua/awesome-code-formatters)