# Wat is Progressive enhancement?

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/e5782aa6-fe93-401a-8fbd-ef162d8ba348)

Progressive enhancement is een strategie in webdesign waarbij je ervoor zorgt dat alles sowieso functioneel is op alle browsers en apparaten (HTML). Hierna kun je ervoor gaan zorgen dat alles er netjes uit ziet (CSS), en daarna voeg je extra functionaliteit toe (JS). Als je de JavaScript en CSS weghaalt, moet het dus alsnog leesbaar zijn en moet de functionaliteit werken. Natuurlijk is het lang niet altijd mogelijk om zonder JavaScript dingen te laten werken, maar als je in 2023 op een apparaat zit waar JavaScript niet werkt is het misschien tijd om te upgraden naar iets beters.

## Voorbeelden van progressive enhancement

### Github
Zonder CSS:
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/0e0c9dfd-4b6a-4c75-8388-07592bce2d65)

Het ziet er niet uit, maar het inlog formulier is makkelijk te vinden.

Zonder JS, wanneer je ingelogd bent:
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/ff8aecc5-5b54-4e6b-9806-432f6caff5e2)

Het inloggen werkt, maar deze pagina blijft laden.

### Whatsapp
Zonder JS:

| GIFs | Stickers |
|:----:|:--------:|
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/cb4966c2-c79a-4856-93b1-1fde6ee02a14) | ![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/40b28681-896e-40f1-a27d-6fce26c3c61b)

Verder werkt alles zonder JS!

Zonder CSS:

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/882540de-a985-4d4b-a7bd-b0421029b99a)

Het ziet er niet uit, maar het werkt!

Deze applicaties hebben het dus goed gedaan, (bijna) alles werkt nog gewoon!

## Progressive enhancement in dit project

In dit project vul je een inlog/signup formulier in. Je wilt natuurlijk wel feedback krijgen wanneer je iets verkeerd invoert.
Ik heb een aantal verschillende criteria toegevoegd. De basics, dat je het formulier niet kunt versturen met lege inputvelden, maar ook customized, zoals een wachtwoord die minimaal 8 tekens, een hoofdletter, een kleine letter, een nummer en een speciaal karakter moet bevatten.

### Basics - HTML

HTML zelf heeft gelukkig al uitgebreide form elementen, waardoor je met HTML alleen al best veel kunt doen. Je krijgt standaard feedback, afhankelijk van wat er in het formulier ingevuld is. Als een input veld bijvoorbeeld `required` is en er niks ingevuld wordt, krijg je een popup (misschien lelijk, maar het werkt wel) die je verteld dat je iets in moet vullen.

De HTML form validation die ik toegevoegd heb is als volgt:
* Username -> min 3 en max 20 karakters, required
* Email -> email input, moet overeen komen met het email `regex`, required
* Age -> number input, min 12 en max 120, required
* Password -> password input, `regex` (min 8 en max 50 karakters, een kleine en een hoofdletter, een nummer en een speciaal karakter), required

Een `regex` (regular expression) is een patroon waar de input aan moet voldoen. Ik heb de volgende gebruikt:
* email -> "^[-!#$%&'*+/0-9=?A-Z^_a-z{|}~](.?[-!#$%&'*+/0-9=?A-Z^_a-z`{|}~])*@[a-zA-Z0-9](-*.?[a-zA-Z0-9])*.[a-zA-Z](-?[a-zA-Z0-9])+$". (markdown vindt de ``` in het midden niet zo leuk)
Deze regex zorgt ervoor dat het alleen maar email adressen accepteert. `^` geeft het begin aan, `$` het einde. Een deel van deze regex, `[-!#$%&'*+/0-9=?A-Z^_a-z{|}~]`, is het eerste karakter van het email adress. Je kunt eigenlijk alles invullen, zoals letters (klein en groot), cijfers en speciale karakters.
* password -> `^(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])(?=.*?[#?!@$%^&*-]).{8,50}$`.
Deze is gelukkig een stuk korter. Een voorbeeld hieruit, `.{8,50}`, betekent dat het minimaal 8 en maximaal 50 karakters moeten zijn. Verder staat er dat er een hoofd en kleine letter in moet staan, een nummer en een speciaal karakter.

Dit is natuurlijk mega lelijk, maar dan heb je in ieder geval validatie. Het is een stukje minder veilig, omdat geen encrypted wachtwoord wordt.

Het ziet er als volgt uit:

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/54ce485a-205b-4c4a-8692-173a145c9b8f)

### Enhancement - CSS

Met CSS kun je het formulier en de pagina eromheen mooi stylen. Maar niet alleen dat, Je kunt namelijk styling geven aan het input field oid door middel van `input:valid` of `input:invalid`. Zo kun je op een betere manier feedback geven en hoef je niet af te hangen van HTML popups.
Het is ook mogelijk om te checken of JavaScript werkt op een pagina. Zo niet, kun je met een class dingen stylen zoals je wilt wanneer JavaScript uit staat. Als iets zonder JavaScript niet mogelijk is, kun je dat ook aangeven, met een popup oid. Voor dit project leek mij dit niet nodig, het is wel fijn om live feedback te krijgen in de vorm van een border die met CSS is toegevoegd, ook wanneer je met JavaScript validation te zien krijgt.

| Invalid | Valid|
|:-----:|:------:|
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/d66d5d84-c3fa-4093-9474-c345dadbdc1c) | ![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/ba621d94-41dd-4219-9371-568222f39f03)

Toch is dit niet het verste wat je kunt gaan. Het is gebaseerd op de HTML validation, dus je kunt er niet voor zorgen dat het wachtwoord een aantal speciale karakters moet bevatten. Daar heb je natuurlijk JavaScript voor nodig!

### Enhancement - JS

Met JavaScript kun je van alles doen, waaronder custom form validation. Je kunt de lengte valideren, functions toevoegen die ervoor zorgen dat alles kleine letters wordt, dat de eerste letter een hoofdletter wordt, dat er speciale tekens gebruikt worden in een wachtwoord etc. Ook kun je 'regular expressions' toevoegen.

Voordat ik form validation heb toegevoegd met JavaScript, heb ik ervoor gezorgd dat het `novalidate` attribuut op mijn formulieren stond. Dit heb ik uiteindelijk op de volgende manier gedaan:

```
window.addEventListener("DOMContentLoaded", () => {
  const signupForm = document.getElementById("signup");

  signupForm.setAttribute("novalidate", true);
});

window.addEventListener("DOMContentLoaded", () => {
  const loginForm = document.getElementById("login");

  loginForm.setAttribute("novalidate", true);
});

```

Nu wordt de HTML form validation niet gebruikt. Wanneer JavaScript uitgeschakeld is, werken deze functies niet en doet de HTML form validation het dus wel.

De reden dat er twee `DOMContentLoaded` functies zijn, komt omdat het niet werkte wanneer ik de code in één functie zette. Geen idee waarom, maar dit lost het wel op :)

En dat heb ik ook zeker gedaan. Ik heb de volgende validations toegevoegd:
* Username -> min 3 en max 20 karakters, required
* Email -> moet overeen komen met het email `regex`, required
* Age -> number input, min 12 en max 120, required
* Password -> moet overeen komen met het password `regex` (min 8 en max 50 karakters, een kleine en een hoofdletter, een nummer en een speciaal karakter), required

Verder checked hij nog in de database of gebruiker of het email adres al bestaat. Zo ja, geeft hij een error.
Bij de inlogpagina hoef je alleen de gebruikersnaam en het wachtwoord in te voeren en als dit niet overeenkomt met de data uit de database, geeft hij een error. Dit is natuurlijk niet mogelijk zonder JavaScript.

Het bovenstaande lijstje komt overeen met het lijstje bij de HTML form validation. Dat komt omdat ik vrijwel dezelfde validations heb toegevoegd, maar de errors nu zelf kan stylen :)
Hoe laat ik de errors zien? Met een `if` statement in m'n handlebars.
```
{{#if error}}
    <div class="error-container">
        <p class="error-message">{{ error }}</p>
    </div>
{{/if}}
```

De errors worden in de back-end meegegeven, op de volgende manier:

```
app.get("/login", checkLogin, (req, res) => {
  const error = req.session.error;
  req.session.error = "";
  res.render("login", { title: "Login", error: error });
});
```

Hier wordt het `error` variabele aangemaakt, en binnen het object die naar de pagina gestuurd wordt meegegeven. Het is een lege string, zodat er nog geen error te zien is wanneer je de pagina net laadt.

De errors zijn als volgt gestyled:

```
.error-container {
      @include boxshadow(0px 5px 10px);
      width: 100%;
      background: $primaryErrorColor;
      border-radius: 20px;
      margin-bottom: 1.5rem;
      padding: 0.5rem 0 0.5rem;
      display: flex;
      justify-content: center;
      .error-message {
        margin: 0;
        width: 90%;
      }
    }
```

En het ziet er zo uit:

| Lege input | Wachtwoord is niet sterk genoeg |
|:----:|:-----:|
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/cce1e081-790a-4c0f-bdc6-1f21e44e19a7) | ![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/37c796f0-8500-4180-8b5e-6092ba0fb016)

### Bronnen
* [Progressive Enhancement](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
* [Github]()
* [Whatsapp]()