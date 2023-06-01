# Wat is Progressive enhancement?

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/e5782aa6-fe93-401a-8fbd-ef162d8ba348)

Progressive enhancement is een strategie in webdesign waarbij je ervoor zorgt dat alles sowieso functioneel is op alle browsers en apparaten (HTML). Hierna kun je ervoor gaan zorgen dat alles er netjes uit ziet (CSS), en daarna voeg je extra functionaliteit toe (JS). Als je de JavaScript en CSS weghaalt, moet het dus alsnog leesbaar zijn en moet de functionaliteit werken. Natuurlijk is het lang niet altijd mogelijk om zonder JavaScript dingen te laten werken, maar als je in 2023 op een apparaat zit waar JavaScript niet werkt is het misschien tijd om te upgraden naar iets beters.

## Progressive enhancement in dit project

In dit project vul je een inlog/signup formulier in. Je wilt natuurlijk wel feedback krijgen wanneer je iets verkeerd invoert.
Ik heb een aantal verschillende criteria toegevoegd. De basics, dat je het formulier niet kunt versturen met lege inputvelden, maar ook customized, zoals een wachtwoord die minimaal 8 tekens, een hoofdletter, een kleine letter, een nummer en een speciaal karakter moet bevatten.

### Basics - HTML

HTML zelf heeft gelukkig al uitgebreide form elementen, waardoor je met HTML alleen al best veel kunt doen. Je krijgt standaard feedback, afhankelijk van wat er in het formulier ingevuld is. Als een input veld bijvoorbeeld `required` is en er niks ingevuld wordt, krijg je een popup (misschien lelijk, maar het werkt wel) die je verteld dat je iets in moet vullen.

De HTML form validation die ik toegevoegd heb is als volgt:
* Username -> min 3 en max 20 karakters, required
* Email -> email input, required
* Age -> number input, min 12 en max 120, required
* Password -> input password, min 8 en max 50 karakters, required

Dit zijn natuurlijk de basics van de basics, maar dan heb je in ieder geval een vorm van validatie waardoor je geen leeg formulier kunt versturen. Het is wel een stukje minder veilig, omdat je dan geen uitgebreide password validation hebt en het ook geen encrypted wachtwoord wordt.

Het ziet er als volgt uit:

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/54ce485a-205b-4c4a-8692-173a145c9b8f)

### Enhancement - CSS

Met CSS kun je het formulier en de pagina eromheen mooi stylen. Maar niet alleen dat, Je kunt namelijk styling geven aan het input field oid door middel van `input:valid` of `input:invalid`. Zo kun je op een betere manier feedback geven en hoef je niet af te hangen van HTML popups.
Het is ook mogelijk om te checken of JavaScript werkt op een pagina. Zo niet, kun je met een class dingen stylen zoals je wilt wanneer JavaScript uit staat. Als iets zonder JavaScript niet mogelijk is, kun je dat ook aangeven, met een popup oid.

| Invalid | Valid|
|:-----:|:------:|
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/d66d5d84-c3fa-4093-9474-c345dadbdc1c) | ![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/ba621d94-41dd-4219-9371-568222f39f03)


### Enhancement - JS

Met JavaScript kun je van alles doen, waaronder custom form validation. Je kunt de lengte valideren, functions toevoegen die ervoor zorgen dat alles kleine letters wordt, dat de eerste letter een hoofdletter wordt, dat er speciale tekens gebruikt worden in een wachtwoord etc. Ook kun je 'regular expressions' toevoegen, dat is manier om patronen te beschrijven die een computer kan lezen. Het is een reeks aan letters, cijfers en karakters. Zo kun je er bijvoorbeeld voor zorgen dat een email adres echt klopt, of dat er geen vreemde karakters gebruikt worden in een naam.