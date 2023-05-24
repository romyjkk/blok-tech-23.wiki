Coding standards zijn best practices die gebruikt worden om consistente en goede kwaliteit code te schrijven. Je kunt het zien als regels en het zal voor alle developers een beetje anders zijn.

# Geïmplementeerde coding standards

## Variables

* Gebruik duidelijke namen voor je variabelen.
* Zorg ervoor dat gelijk duidelijk is waar het variabele voor is.
* Het variabele moet goed te vinden zijn.
* Gebruik overal dezelfde vocabulaire.
* Doe niet aan "mental mapping" (als je bijvoorbeeld een `n` gebruikt voor een variabele, weet je nu misschien dat het om het woord "nummer" gaat, maar na 100 regels code niet meer).
* Geen overbodige context.
* Gebruik "default parameters" (`name = "Romy"` in plaats van `name`, zodat, als er geen input is, er altijd iets te zien is).

## Functions

* Gebruik 2 of minder parameters per function.
* Beschrijvende function namen.
* Haal dubbele code weg! DRY!
* Gebruik geen negatieve conditionals (`!`) 
* Doe niet aan over-optimaliseren, vaak verspil je je tijd.
* Haal oude code weg.

## Error handling

* Negeer opgevangen errors niet.

## Formatting

* Gebruik hoofdletters consistent. In dit project gebruik ik camelCase.

## Comments

* Haal uit ge-comment-te code weg
* Gebruik geen "dagboek" comments, je hebt version control.
* Gebruik niet teveel random karakters:
```
///////////////////
// comment //
///////////////////
```

Er zijn nog veel meer code principles, maar die zijn allemaal niet relevant voor dit project, of gaan een beetje te ver de diepte in.


# Bronnen
* [coding standards & best practices](https://www.browserstack.com/guide/coding-standards-best-practices#:~:text=Coding%20standards%20are%20a%20set,efficient%20code%20with%20minimal%20errors.)
* [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript)