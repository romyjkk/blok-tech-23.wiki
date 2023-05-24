Version control systems zijn systemen die verantwoordelijk zijn voor het beheren van wijzigingen in computer programma's, websites of andere collecties van informatie.
Dit is bij software development erg handig. Het kan namelijk zo zijn dat meerdere mensen tegelijk aan hetzelfde bestand werken, wat voor veel problemen kan zorgen. Een version control system helpt hierbij.

![image](https://user-images.githubusercontent.com/98404201/236808596-1a94ca23-43ee-4b1a-90fa-04961a2deaab.png)


# Git
![image](https://user-images.githubusercontent.com/98404201/236808458-dc036f91-79ac-4c52-800d-79831dd84d48.png)
Een voorbeeld van een version control system is [Git](https://git-scm.com/). Git is open source en het is ontworpen voor grote en kleine projecten.
Een voordeel aan Git, is dat er een online platform omheen is gebouwd, Github. Github is de locatie waar kopies van Git repositories geüpload worden, Git is een tool die gebruikt wordt om verschillende versies van aangepaste code te beheren en ze dan over te dragen naar een Git repository.
Omdat Github om Git heen gebouwd is, hoef je niet alleen in de command line aan de slag. Github heeft een goede GUI, waardoor het makkelijk is om mee te werken. Wanneer je in een team werkt, kun je verschillende branches aanmaken waar je in kunt werken, en daarna een merch request naar de main doen, die gecontroleerd moet worden. Mocht er een 'merge conflict' (wanneer er verschillen in de code zijn) zijn, kun je daar naar kijken en het oplossen voordat alles naar de main branch toegaat. Zo voorkom je dat er code overschreven wordt of dat dingen kapot gaan.

## Installatie

[Git](https://gitforwindows.org/) is via de browser te downloaden. Je kunt de versie checken door in je command line `git --version` te runnen.
Koppel je Github met Git door eerst je username in te voeren:
`git config --global user.name "yourusername"`
En daarna je emailadres:
`git config --global user.email "email@youremail.com"`

## Gebruik

Er zijn enorm veel verschillende manieren om Git te gebruiken in de command line. De meest voorkomende commands in dit project zijn de volgende:
* `git init`-> maakt een nieuwe Git repository aan.
* `git fetch` -> download content vanuit een repository.
* `git pull` -> fetch content vanuit een repository.
* `git add .` -> zorgt ervoor dat alle veranderde bestanden in een 'staging area' geplaatst worden.
* `git commit -m 'message'` -> maakt een snapshot van de veranderingen die in de staging area staan.
* `git push` -> je lokale repository wordt naar een remote repository gepushed. Tijdens dit project wordt dit gebruikt om de repository op Github te uploaden.

## Commit messages
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/00a54cda-eccc-49c7-a91e-c3ef2b2b1659)

Goede commit messages zijn belangrijk, vooral als je met een team werkt. Het is eigenlijk een manier van communicatie, tussen teamgenoten.
Het is belangrijk dat je commit messages aan de volgende kwaliteiten voldoet:
* Het moet te begrijpen zijn;
* Het moet nét genoeg zijn, niet teveel details;
* Het moet ondubbelzinnig zijn.

Het is handig om vaak te commiten. Op die manier heb je geen commit message nodig die uit teveel informatie bestaat, dan wordt het onoverzichtelijk. Het zou de vraag "Wat gebeurt er wanneer deze veranderingen toegepast worden?" moeten beantwoorden.

Git raadt aan om een commit message op de volgende manier op te bouwen:
* Een onderwerp;
* Een beschrijving;
* Een ticket nummer.

Een onderwerp kan bijvoorbeeld één van de volgende woorden zijn:
* `fix` -> er is een bug gefixt;
* `feat` -> er is een nieuwe feature toegevoegd.
* `BREAKING CHANGE` / `!` -> als dit bij de commit message staat, is bijvoorbeeld een breaking API verandering.

En natuurlijk zijn er nog veel meer mogelijkheden.
 
# Bronnen
- [Version control](https://en.wikipedia.org/wiki/Version_control)
- [Git](https://git-scm.com/)
- [Git commands](https://lokalise.com/blog/10-git-commands-for-day-to-day-work/?utm_source=google&utm_medium=cpc&utm_campaign=&utm_content=-&utm_term=&gclid=Cj0KCQjw29CRBhCUARIsAOboZbKg6HhrsHx9B2chMcLttGMGkJYKtbP0ZKseap3iE9oag1Dk-ZPVu5QaApsMEALw_wcB)
* [Meaningful Commit Messages](https://reflectoring.io/meaningful-commit-messages/#:~:text=Commit%20messages%20are%20a%20way,changes%20related%20to%20a%20bug.)
* [Commit Conventions](https://www.conventionalcommits.org/en/v1.0.0/)