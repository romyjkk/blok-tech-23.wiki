Het meest uitdagende gedeelte van dit project is natuurlijk de code die server-side geschreven wordt.

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/0a542748-d7a9-49c5-9c90-1afa7503d238)

Zoals in het plaatje hierboven te zien is, zien de gebruikers hier niet van terug en is het behoorlijk veel werk. Als front-end developer is het fijn om kennis te hebben van wat er aan de achterkant gebeurt.

# Node.js

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/de774c0e-41ab-41b1-bef9-775bc56cdd4d)

Node.js is een open source, multi platform JavaScript omgeving. Het is mogelijk gemaakt om aan de client-side en de server-side dezelfde programmeer taal te gebruiken: JavaScript. Daarom is het heel toegankelijk voor front-end developers, je hoeft hier namelijk geen andere talen voor te leren.
Node.js draait buiten de browser.
Alle Node.js projecten hebben een `package.json` bestand. Dit is het bestand waar alles waar het project van afhankelijk is in staat. Zoals metadata, `dependencies` en `devDependencies`. `dependencies` zijn nodig voor productie en `devDependencies` voor development. Ook kun je in `package.json` run scripts aanmaken:

```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "nodemon-watch": "nodemon server.js",
    "sass-watch": "sass --no-source-map --watch styles/main.scss public/css/main.css",
    "dev": "npm-run-all --parallel sass-watch nodemon-watch",
    "lint": "npx eslint server.js"
  },
```

Hier zie je ook al een aantal pakketjes die je kunt downloaden, hieronder lees je daar meer over.

Node.js is [hier](https://nodejs.org/en/download) te downloaden.

# NPM

NPM (Node Package Manager) is, zoals de naam al suggereert, een package manager voor Node.js. Er zijn duizenden verschillende pakketjes te vinden voor jouw specifieke project. Met het simpele commando `npm install <package>`, installeer je een pakketje. Je kunt er ook voor kiezen om het als een `devDependency` te installeren (`npm install --save-dev`) of om het globaal te installeren (`npm install <package> -g`).

## Getting started

Het is belangrijk om Node.js geïnstalleerd te hebben. Ook moet het een `npm` project zijn, dit kun je doen door het `npm init` command te gebruiken. Er wordt dan ook gelijk een `package.json` bestand voor je aangemaakt. Vervolgens kun je alle pakketjes installeren die je maar wilt!

## Packages

Er zijn een aantal pakketjes die je nodig zult hebben binnen een Node.js project, en een aantal die je leven een stuk makkelijker kunnen maken.

### [`express`](https://www.npmjs.com/package/express)

`express` is een framework voor Node.js, die in dit project gebruikt wordt om de server op te zetten en de routes aan te maken.

### [`express-handlebars`](https://www.npmjs.com/package/express-handlebars)

`express-handlebars` is een view engine. Een view engine zorgt ervoor dat je code niet zoveel hoeft te herhalen, je kunt 1 header en footer aanmaken en die plak je dan makkelijk in elke pagina. Ook kun je dynamische data weergeven.
Een paar andere voorbeelden zijn 
[EJS](https://ejs.co/), [Pug](https://pugjs.org/api/getting-started.html), [Twig (voor PHP)](https://twig.symfony.com/) of [Django (voor Python)](https://www.djangoproject.com/).

### [`MongoDB`](https://www.mongodb.com/)

`MongoDB` is de database die voor dit project gebruikt wordt. Lees hier meer over in [Database Structure](https://github.com/romyjkk/blok-tech-23/wiki/Database-Structure).

### [`mongoose`](https://mongoosejs.com/)

`mongoose` maakt het makkelijker om met MongoDB te werken. Lees hier meer over in [Database Structure](https://github.com/romyjkk/blok-tech-23/wiki/Database-Structure).

### [`modemon`](https://www.npmjs.com/package/nodemon)

`nodemon` zorgt ervoor dat, wanneer je een bestand aanpast en opslaat, je niet de hele server opnieuw op hoeft te starten. Dat scheelt mega veel type werk!

Er zijn natuurlijk nog veel meer pakketten die gedownload kunnen worden. Ik raad je zeker aan om een kijkje te nemen op de [website](https://www.npmjs.com/) van NPM.

