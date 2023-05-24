Er zijn enorm veel code editors waar je in kunt werken. Zelf maak ik gebruik van Visual Studio Code, deze is me aan het begin van m'n opleiding aangeraden en sindsdien ben ik er bijna niet van af gestapt.
Tijdens mijn stageperiode heb ik met PHPStorm gewerkt. Ik was Visual Studio Code toen gewend, en moest opeens met een ander werken. Zoals de naam al zegt wordt het veel gebruikt voor PHP projecten en was het ook best fijn werken met PHP en de templating engine Twig.

# [PHPStorm](https://www.jetbrains.com/phpstorm/)
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/469cd980-8a79-4af4-8fad-077de4ad831d)

PHPStorm is perfect om met frameworks, zoals WordPress, en met PHP te werken. Het is geen gratis editor en het is zeker niet goedkoop, maar wanneer je een student bent kun je het wel gratis downloaden 😎
Wat ik persoonlijk fijn vond aan PHPStorm is de "ruimte". Het klinkt misschien gek, maar het lettertype is klein en daarom voelt het gewoon alsof er meer ruimte voor alles is en dat maakt bijvoorbeeld je mappenstructuur wat overzichtelijker.
Een voorbeeld van een (persoonlijk) project waar ik tijdens mijn stage aan heb gewerkt:
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/bed46e7d-59c8-44f0-9765-d426c3baa084)

Het nadeel aan PHPstorm vond ik dat je geen live server op kon zetten zoals in VSC. Je moest je browser steeds herladen om veranderingen te zien.

# [Sublime Text](https://www.sublimetext.com/)
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/255fbc25-5428-40b9-8952-eb3ca87bf71e)

Zelf heb ik nooit met Sublime Text gewerkt, dus ik kan over mijn persoonlijke ervaring niks zeggen.
Een voordeel aan Sublime Text is dat je hem helemaal op je eigen voorkeuren aan kunt passen. Ook is het gebruikersvriendelijk en intuïtief, je hoeft niet zoveel te leren om ermee aan de slag te gaan. Ook schijnt het heel goed te werken met Python. Verder zijn sommige dingen een beetje verwarrend, zoals het installeren van extensies.

# [Visual Studio Code](https://code.visualstudio.com/)
![image](https://user-images.githubusercontent.com/98404201/236811581-7336debe-7372-4bc7-b844-d9bb2bcb0eba.png)

Ik vind dat de code editor er heel netjes en aantrekkelijk uitziet en je kunt het zelfs nog aanpassen. Het is ook de meest populaire code editor op dit moment.
Er zijn genoeg extensions te downloaden zodat je het allemaal wat makkelijker voor jezelf kunt maken en je kunt je project via de editor zelf naar Github pushen, wat natuurlijk een stuk makkelijker is dan wanneer je dit via de command line moet doen.

# Vergelijken

| | PHPStorm | Sublime Text | Visual Studio Code |
|:-:|:-:|:-:|:-:|
| Gratis | Nee | Ja | Ja |
| Installatie | Makkelijk | Makkelijk | Makkelijk |
| Intuïtief | Redelijk | Ja | Ja |
| Aanpasbaar naar persoonlijke voorkeuren | Ja | Ja | Ja |
| Makkelijk werken met Git | Ja | Niet geweldig | Ja |
| Extensions installeren | Makkelijk | Makkelijk | Makkelijk |

Alle 3 de editors zijn goede editors. Ik kan bijna alleen maar positieve dingen vinden. Toch gaat mijn persoonlijke voorkeur uit naar Visual Studio Code, wellicht uit gemak, omdat het me aan het begin aangeraden is, maar ook vanwege de verschillende thema's, ingebouwde terminal en het makkelijk installeren van vele extensions.

## Mijn persoonlijke voorkeuren binnen VSC

### Thema
Ik wissel best vaak van thema, omdat er zoveel keuze is en ik het fijn vind als de editor er niet saai uit ziet. Momenteel maak ik gebruik van dit thema:
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/c13b5387-c31c-4e69-a692-a8ab9f59be16)

De achtergrond is grijs maar de kleuren van de code vallen heel goed op, waardoor het wat overzichtelijker is.
Het thema heet "Theme", en maakt gebruik van de [Theme](https://marketplace.visualstudio.com/items?itemName=tal7aouy.theme) extension.

### Extensions
Om mijn leven makkelijker te maken, heb ik een aantal extensions gedownload via de Visual Studio Code marketplace waar ik gebruik van maak. Ik had er al een aantal, maar ik heb er nog meer gezocht.
- [Bracket Pair Colorization Toggler](https://marketplace.visualstudio.com/items?itemName=dzhavat.bracket-pair-toggler) -> Met deze extension kun je matchende brackets makkelijker zien.
- [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) -> Deze extension is niet te gebruiken in dit project, omdat het project niet in de browser runt maar in node. Bij browser projecten is dit zeker een aanrader, wanneer je de veranderde code opslaat, past hij het gelijk aan in de browser, zonder dat je eerst hoeft te refreshen.
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) -> In [Linters and Standards](https://github.com/romyjkk/blok-tech-23/wiki/Linters-and-Standards) komt deze ook aan bod. Prettier is een code formatter die, wanneer je de code opslaat, alles formateerd.
- [ESlint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) -> In [Linters and Standards](https://github.com/romyjkk/blok-tech-23/wiki/Linters-and-Standards) komt deze ook aan bod. ESLint is een linter die kijkt of er errors of dingen die niet netjes zijn voorkomen in je code. Je kunt zelf instellen waar hij een error voor geeft, zoals bijvoorbeeld wel `;` gebruiken of niet.
- [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag) -> Deze extension zorgt ervoor dat, wanneer je een tag verandert, de closing tag gelijk mee verandert.
- [Bookmark](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks) -> Met deze extension is het makkelijker om in je code te navigeren.
- [Colorize](https://marketplace.visualstudio.com/items?itemName=kamikillerto.vscode-colorize) -> Colorize genereert een gekleurde achtergrond wanneer je een kleur gebruikt in je code.
- [CSS Peek](https://marketplace.visualstudio.com/items?itemName=pranaygp.vscode-css-peek) -> Deze extension werkt helaas niet met Handlebars, maar wel met HTML en EJs. Je kunt hiermee in je HTML code kijken welke CSS erbij hoort.
- [Regex Previewer](https://marketplace.visualstudio.com/items?itemName=chrmarti.regex) -> Deze extension laat een preview zien wanneer je regular expressions schrijft. Aangezien ik een formulier gebruik bij dit project, leek het mij handig om deze extension vast te installeren.
- [Turbo Console Log](https://marketplace.visualstudio.com/items?itemName=ChakrounAnas.turbo-console-log) -> Deze extension maakt debuggen een stuk makkelijker door het schrijven van waardevolle log berichten te automatiseren.
- [VSCode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons) -> Deze extension verandert de iconen binnen de code editor, van bestanden en mappen.

### Sources
* [Pros and Cons PHPStorm](https://www.trustradius.com/products/phpstorm/reviews?qs=pros-and-cons#reviews)
* [Pros and Cons Sublime Text](https://www.trustradius.com/products/sublime-text/reviews?qs=pros-and-cons#reviews)
* [Pros and Cons Visual Studio Code](https://www.trustradius.com/products/microsoft-visual-studio-code/reviews?qs=pros-and-cons#reviews)
* [VSC extensions](https://x-team.com/blog/best-vscode-extensions/)