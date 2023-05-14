# Wat is Progressive enhancement?

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/e5782aa6-fe93-401a-8fbd-ef162d8ba348)

Progressive enhancement is een strategie in webdesign waarbij je ervoor zorgt dat alles sowieso functioneel is op alle browsers en apparaten (HTML). Hierna kun je ervoor gaan zorgen dat alles er netjes uit ziet (CSS), en daarna voeg je extra functionaliteit toe (JS). Als je de JavaScript en CSS weghaalt, moet het dus alsnog leesbaar zijn en moet de functionaliteit werken. Natuurlijk is het lang niet altijd mogelijk om zonder JavaScript dingen te laten werken, maar als je in 2023 op een apparaat zit waar JavaScript niet werkt is het misschien tijd om te upgraden naar iets beters.

## Progressive enhancement in dit project

In dit project vul je een inlog/signup formulier in. Je wilt natuurlijk wel feedback krijgen.

### Basics - HTML

HTML zelf heeft gelukkig al uitgebreide form elementen, waardoor je met HTML alleen al best veel kunt doen. Je krijgt standaard feedback, afhankelijk van wat er in het formulier ingevuld is. Als een input veld bijvoorbeeld `required` is en er niks ingevuld wordt, krijg je een popup (misschien lelijk, maar het werkt wel) die je verteld dat je iets in moet vullen.

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/290c3983-2432-4574-a162-b5dda4988b4d)

Er zijn natuurlijk nog veel meer mogelijkheden.

### Enhancement - CSS

Met CSS kun je het formulier en de pagina eromheen mooi stylen. Maar niet alleen dat, Je kunt namelijk styling geven aan het input field oid door middel van `input:valid` of `input:invalid`. Zo kun je op een betere manier feedback geven en hoef je niet af te hangen van HTML popups.
Het is ook mogelijk om te checken of JavaScript werkt op een pagina. Zo niet, kun je met een class dingen stylen zoals je wilt wanneer JavaScript uit staat. Als iets zonder JavaScript niet mogelijk is, kun je dat ook aangeven, met een popup oid.

### Enhancement - JS

Met JavaScript kun je van alles doen, waaronder custom form validation. Je kunt de lengte valideren, functions toevoegen die ervoor zorgen dat alles kleine letters wordt, dat de eerste letter een hoofdletter wordt, dat er speciale tekens gebruikt worden in een wachtwoord etc. Ook kun je 'regular expressions' toevoegen, dat is manier om patronen te beschrijven die een computer kan lezen. Het is een reeks aan letters, cijfers en karakters. Zo kun je er bijvoorbeeld voor zorgen dat een email adres echt klopt, of dat er geen vreemde karakters gebruikt worden in een naam.