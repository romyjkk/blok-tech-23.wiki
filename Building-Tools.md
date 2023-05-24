# Wat is een build tool?
Build tools zijn additionele tools die je aan je project kunt toevoegen. Ze worden meestal gebruikt om taken te automatiseren of code te transformeren. Een voorbeeld hiervan is Sass.

## Sass
![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/f03ee085-7bad-470b-a78c-70509823a61c)
Sass is een preprocessor. Een preprocessor is een programma wat input data verwerkt om output te produceren wat als input gebruikt wordt door een ander programma. Sass is een andere manier van het schrijven van CSS, waar je met variabelen, mixins, nesten en veel meer andere features kunt werken.
Waarom zou je dit nou gebruiken?
Hoe groter je project wordt, hoe groter het CSS bestand zal zijn, je kunt niks meer terug vinden. Sass pakt je preprocessed Sass bestand en slaat het op als een normaal CSS bestand die je in je project kunt gebruiken.

### Installatie
Als je met NPM en Node.js werkt, kun je het op de volgende manier installeren: `npm install -g sass`

### Gebruik
Je maakt eerst een `main.scss` bestand, waar je alle scss bestanden aanroept:

```
@import 'helpers/mixins';
@import 'helpers/variables';
@import 'reset';
@import 'text';
@import 'structure';
@import 'header';
@import 'form';
@import 'footer';
```
Binnen, bijoorbeeld, `form.scss`, kun je de helpers importeren, zodat je gebruik kunt maken van variables en mixins:

```
@import "helpers/variables";
@import "helpers/mixins";
```

Een variable bestand kan er als volgt uitzien:

```
// colors

$primaryColor: #8031E4;
$secondaryColor: #641AC2;
$tertiaryColor: #FFFFFF;

// text

$primaryTextColor: #FFFFFF;

// fonts

$primaryFont: 'Antic Didone', 'serif';
$secondaryFont: 'Antic', 'serif';
```

Een mixin kan er als volgt uitzien:

```
@mixin font($size, $weight, $lineheight, $color){
  font-family: "Mr Jones", sans-serif;
  font-size: $size;
  font-weight: $weight;
  line-height: $lineheight;
  color: $color;
}
```

Met de command `sass --watch input.scss output.css`, gaat sass "watchen". Wanneer je een scss bestand opslaat wordt het vanzelf gecompiled en kun je dezelfde regel code in `main.css` terug vinden, wat natuurlijk een stuk minder overzichtelijk is voor ons mensen, maar dit is alleen zodat het gelezen kan worden door de computer en je ook daadwerkelijk een gestylede pagina krijgt te zien.

Als je elke keer het command `sass --watch input.scss output.css` runt, wordt je er natuurlijk een beetje gek van. Daarom kun je in `package.json` een run-script aanmaken, waarmee het allemaal wat makkelijker wordt. In dit project heb ik het runscript `npm run dev` aangemaakt, die tegelijkertijd de server opstart en sass laat watchen.

### Waarom Sass?

Als je net zoals mij bent en CSS gewend bent, lijkt het best een opgave om SASS te installeren en alle bestanden op te zetten en de features te gebruiken. Toch is dit het waard. Als ik naar mijn folder structuur kijk en het mapje met styles open, vind ik het er heel netjes uitzien. Elk bestand is redelijk overzichtelijk, ik hoef niet meer zo erg te zoeken naar een bepaalde regel. Als je de [installation guide](https://sass-lang.com/install) volgt en gewoon een beetje gaat spelen, zul je merken dat het eigenlijk wel heel fijn is om te gebruiken. Uiteindelijk zul je niet meer zonder kunnen!

### Sources
* [Sass](https://sass-lang.com/guide)