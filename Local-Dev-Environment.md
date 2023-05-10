Er zijn enorm veel code editors waar je in kunt werken. Zelf maak ik gebruik van Visual Studio Code, deze is me aan het begin van m'n opleiding aangeraden en sindsdien ben ik er bijna niet van af gestapt.
Tijdens mijn stageperiode heb ik met PHPStorm gewerkt. Ik was Visual Studio Code toen gewend, en moest opeens met een ander werken. Zoals de naam al zegt wordt het veel gebruikt voor PHP projecten en was het ook best fijn werken met PHP en de templating engine Twig.

# Visual Studio Code
![image](https://user-images.githubusercontent.com/98404201/236811581-7336debe-7372-4bc7-b844-d9bb2bcb0eba.png)

Ik vind dat de code editor er heel netjes en aantrekkelijk uitziet en je kunt het zelfs nog aanpassen. Het is ook de meest populaire code editor op dit moment.
Er zijn genoeg extensions te downloaden zodat je het allemaal wat makkelijker voor jezelf kunt maken en je kunt je project via de editor zelf naar Github pushen, wat natuurlijk een stuk makkelijker is dan wanneer je dit via de command line moet doen.

## Mijn persoonlijke voorkeuren

### Thema
Ik wissel best vaak van thema, omdat er zoveel keuze is en ik het fijn vind als de editor er niet saai uit ziet. Momenteel maak ik gebruik van dit thema:
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/c13b5387-c31c-4e69-a692-a8ab9f59be16)

De achtergrond is grijs maar de kleuren van de code vallen heel goed op, waardoor het wat overzichtelijker is.
Het thema heet "Theme", en maakt gebruik van de [Theme](https://marketplace.visualstudio.com/items?itemName=tal7aouy.theme) extension.

### Extensions
Om mijn leven makkelijker te maken, heb ik een aantal extensions gedownload via de Visual Studio Code marketplace waar ik gebruik van maak.
- [Bracket Pair Colorization Toggler](https://marketplace.visualstudio.com/items?itemName=dzhavat.bracket-pair-toggler) -> Met deze extension kun je matchende brackets makkelijker zien.
- [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) -> Deze extension is niet te gebruiken in dit project, omdat het project niet in de browser runt maar in node. Bij browser projecten is dit zeker een aanrader, wanneer je de veranderde code opslaat, past hij het gelijk aan in de browser, zonder dat je eerst hoeft te refreshen.
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) -> In [Linters and Standards](https://github.com/romyjkk/blok-tech-23/wiki/Linters-and-Standards) komt deze ook aan bod. Prettier is een code formatter die, wanneer je de code opslaat, alles formateerd.
- [ESlint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) -> In [Linters and Standards](https://github.com/romyjkk/blok-tech-23/wiki/Linters-and-Standards) komt deze ook aan bod. ESLint is een linter die kijkt of er errors of dingen die niet netjes zijn voorkomen in je code. Je kunt zelf instellen waar hij een error voor geeft, zoals bijvoorbeeld wel `;` gebruiken of niet.
- [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag) -> Deze extension zorgt ervoor dat, wanneer je een tag verandert, de closing tag gelijk mee verandert.

### Sources
- [VSC extensions](https://x-team.com/blog/best-vscode-extensions/)