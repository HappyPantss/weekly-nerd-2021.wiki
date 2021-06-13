# Verschillende manieren om fonts toe te voegen
Het toevoegen van een uniek font aan je website is een geweldige manier om je manier van ontwerp online te laten opvallen.

Omdat websites niet allemaal op dezelfde manier worden gebouwd en beheerd, zijn eer meerdere manieren van het toevoegen van eigen fonts. Naast eigen fonts, zijn er ook websites waar je fonts kan downloaden, of zelfs er code van in je website kan zetten. Daar verder meer over.

## Wat voor fonts kunnen er op internet worden gebruikt?
Technisch gezien kan je elke font aan je elke website toevoegen.

Wanneer je online naar fonts zoekt, wil je altijd rekening houden met de prijs, de licentieovereenkomst en de installatiemethode.

## Meest populaire font libraries om je te helpen het perfecte font te vinden.
### Google Fonts
[Google fonts](https://fonts.google.com/) hebben een indrukwekkende library van bijna 1000 libre licentie fonts die kunnen worden doorzocht via hun interactieve webdirectory. Vanwege hun Developer API zijn Google Fonts aantoonbaar de gemakkelijkste fonts om aan je website toe te voegen en een mooie manier om fonts op te zoeken. Bovenal is Google Fonts gratis te gebruiken, en hoef je geen bronnen van de fonts in je website neer te zetten.

### Adobe Fonts
[Adobe Fonts](https://fonts.adobe.com/) (voorheen Typekit) biedt een verzameling van +14.000 verbluffende fonts. De nieuwe en verbeterde service biedt abonnees van Creative Cloud nu met één klik eenvoudig toegang tot hun volledige library met fonts. In tegenstelling tot Typekit heeft Adobe Fonts de limieten voor paginaweergaven verwijderd en al hun fonts toegankelijk gemaakt voor zowel desktop- als web gebruik. Helaas is Adobe Fonts dus premium, en alleen voor mensen die betaald hebben voor Adobe.

### Custom fonts
Naast het aanbeiden van een selectie gratis lettertypen met een licentie voor commercieel werk, staat (een website die ik nog niet kon) [Font Squirrel](https://www.fontsquirrel.com/tools/webfont-generator) bekend om hun Font Identifier en Font Generator.

Met de Webfont Generator kunt u elke lettertype waarvan u wettelijk de rechten bezit (.ttf- of .otf- bestands formaten) converteren naar een bruikbare WebFont Kit met een gebruiksvriendelijke Cascading Style Sheet (CSS).

## Verschillende Font Formats en Browser Support
In de afgelopen jaren hebben moderne browsers de manier waarop ze custom fonts ondersteunen drastisch verbeterd. Maar zelfs vandaag de dag worden niet alle formaten door elke browser ondersteund.

De meest populaire browsers en welke font formaten zij momenteel ondersteunen zijn:

![Browser ondersteuning Fonts](https://i.imgur.com/K6AXHZV.jpg)

TTF, OTF en WOFF zijn de type font formaten die door de meeste browsers wel ondersteund worden.

Voor meer informatie over ondersteunende font formaten, probeer [Can I Use](https://caniuse.com/). Dit is een goeie tool voor het onderzoeken van de compatibiliteit van functies in verschillende browser versies. En het is gratis! Hieronder zie je een foto waarbij ik opzocht welke versie browsers OTF ondersteunen.

![Can I Use OTF](https://i.imgur.com/qYOwFMD.png)

## Custom fonts aan je website toevoegen met @font-face
De `@font-face` CSS-regel die hieronder wordt uitgelegd, is de meest gebruikelijke aanpak voor het toevoegen van custom fonts aan je website.

### Stap 1: Download een font
Zoek het custom font dat je op je website wilt gebruiken en download vervolgens de de TrueType Font formaat (.ttf). Je kunt ook het OpenType Font-formaat (.otf) downloaden.

### Stap 2:; Maak een WebFont Kit voor cross-browsing
Upload je .ttf of .otf-bestand naar de Webfont Generator en download vervolgens je Web Font Kit.

### Stap 3: Upload de lettertypen bestanden naar je website
Upload met je FTP of bestandsbeheerder alle fontbestenden die je in je Web Font Kit vindt, naar je website. Dze kit bevat vaak meerdere bestandsextensies zoals .eot, .woff, .woff2, .ttf, .svg.

Als je een svg in dit pakket krijgt, moet je stap 4 volgen om je upload te updaten.

### Stap 4: Update en upload je CSS bestand
Open het CSS bestand in een teskteditor. Vervang de bestaande source URL door de nieuwe URL die je hebt gemaakt door elk bestand te uploaden.

De locatie van de source URL wordt standaard ingesteld in de gedownloade Web Font Kit. Het moet worden vervangen door de locatie op je server.

Voorbeeld voor de update:
```CSS
@font-face {
    font-family: "CustomFont";
    src: url("CustomFont.eot");
    src: url("CustomFont.woff") format("woff"),
    url("CustomFont.otf") format("opentype"),
    url("CustomFont.svg#filename") format("svg");
}
```

Voorbeeld na de update:
```CSS
@font-face {
    font-family: "CustomFont";
    src: url("https://jouwwebsite.nl/css/fonts/CustomFont.eot");
    src: url("https://jouwwebsite.nl/css/fonts/CustomFont.woff") format("woff"),
    url("https://jouwwebsite.nl/css/fonts/CustomFont.otf") format("opentype"),
    url("https://jouwwebsite.nl/css/fonts/CustomFont.svg#filename") format("svg");
}
```

Nadat je het CSS bestand hebt bijgewerkt, moet je het uploaden naar je website (server).

### Stap 5: Gebruik het custom font in je CSS decleratie
Nu je Cascading Style Sheet en font bestanden naar je server zijn geüpload, kun je je custom font n je CSS gaan gebruiken.

Dit kan op meerdere manieren worden gedaan, waaronder het toevoegen van declaraties voor de hele site aan je CSS main file.

Voorbeeld:

```CSS
h1 {
    font-family: 'CustomFont', Arial, sans-serif;
    font-weight:normal;
    font-style:normal;
}
```

**Bron:** 
Westfall, P. (2018, 5 oktober). The Easy Way to Add Fonts to Your Website (Including Custom Fonts). Pagecloud.com. https://www.pagecloud.com/blog/how-to-add-custom-fonts-to-any-website

CSS Web Fonts. (z.d.). W3schools. Geraadpleegd op 13 juni 2021, van https://www.w3schools.com/Css/css3_fonts.asp
