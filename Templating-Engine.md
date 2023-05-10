# Wat is een templating engine?

**Templating engines** worden gebruikt wanneer je snel web applicaties die opgesplitst zijn in verschillende componenten wilt bouwen.
Het is ook mogelijk om server-side data snel te renderen.
Een paar voorbeelden van componenten zijn `body`, `navigation` en `footer`.
Ze worden vooral gebruikt voor server-side applications die op 1 server runnen.

## Hoe werkt een templating engine?

Wanneer je een server-side webapplicatie met een templating engine bouwt, vervangt de template engine de waardes met echte waardes en laat deze zien aan de client. Het is gemakkelijk te downloaden, vooral als je met npm en Express werkt. Het enige wat je hoeft te doen is `npm install 'engine'` te typen in je command line.

# Verschillende templating engines

Voor mijn project moest ik een templating engine gaan kiezen. Ik heb wat research naar een aantal verschillende opties gedaan en ze met elkaar vergeleken, zodat ik de beste kon kiezen.

## [Handlebars](https://handlebarsjs.com/)

Handlebars is vrij simpel om te gebruiken. Ze gebruiken namelijk veel curly brackets.
Het is mogelijk om `if` statements te gebruiken, maar er zijn ook andere helpers, zoals `with` en `each`.

## [EJs](https://ejs.co/#promo)

Ik zou EJs persoonlijk minder snel gebruiken, door de syntax. Ze gebruiken namelijk `<?= %>`, wat best veel is om in te typen iedere keer. Het doet me een beetje denken aan PHP, maar zelfs dat heb je sneller uitgetypt: `<?php ?>`.
Bij EJs maken ze ook gebruik van helpers, dus wat dat betreft lijkt het best op Handlebars.

## [Pug (formerly Jade)](https://pugjs.org/api/getting-started.html)

De syntax ziet er vrij ingewikkeld uit:

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/3fe1b4ee-8fc0-4175-9742-2a3fb0d732e0)

Er zijn geen brackets en haakjes te zien, wat het een beetje gek maakt om naar te kijken. Pug kan ook voor andere talen gebruikt worden, dan wordt er soortgelijke syntax gebruikt.
Zoals in de screenshot hierboven te zien is, wordt er ook gebruik gemaakt van helpers, zoals `if` statements. Die komen volgens mij bij alle templating engines wel terug.

### Vergelijken

| | Handlebars| EJs | Pug |
|:----|:------:|:------:|:--------:|
| Installatie |  Makkelijk | Makkelijk | Makkelijk |
| Uitgebracht in | 2013 | 2015 | 2015 |
| Gebruik | Makkelijk | Makkelijk | Moeilijk |
| Te gebruiken voor andere talen | Nee | Nee | Ja |
| Populariteit | 1 | 2 | 3 |


### Sources

- [Lijst met templating engines](https://expressjs.com/en/resources/template-engines.html)