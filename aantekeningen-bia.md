# Build in Amsterdam - Animations
> Case Study over het project [**Mammut Expedition Baikal**](https://eiger-extreme.mammut.com/en) door **Fenna de Wilde**, een Creative Developer bij [**Build in Amsterdam**](https://www.buildinamsterdam.com/cases) (heeft ook CMD en de minor Web Design & Development gedaan).

## Wat doet Build in Amsterdam
BIA bouwt digital flagships stores. Ze maken gebruik van emotional clicks die een sterkte merkbeleving realiseren. Dit doen ze omdat conversie wordt gedreven door emotie. BIA heeft veel bekroonde projecten, Mammut is daarvan de laatste. 

## De strategie van BIA
Gebruiker deel uitmaken van de expeditie en informeren over de prodcuten die ze gebruiken. De challenges van bijvoorbeeld Mammut is dat het 6 weken duurde om 4 pagina’s te realiseren.

## De stack 
**NEXT.js** - Hybrid server-side rendering + static site generator react<br>
**Contentful** - Headless CMS Api driven<br>
**Vercel** - Seamless intergratie met git Automatische deployments Preview Urls<br>

## De animaties
De meeste devices hebben een refresh rate van 60FPS (Frames Per Second).

## Key principles
### **1 Gebruik transform of opacity**
Hoe de browser jouw visuele dingen laat zien:
* **Javascipt**
* **Style**
* **Layout**
* **Paint**
* **Composite** – het bepalen van de volgorde van de lagen en het tekenen hiervan

> Betere performance (transform: TranslateZ Translate3D).. Will-change: transform

### **2 Vermijd layout-thrasing**
Treedt op wanneer javasript herhaaldeijk schrijft en dan leest van de dom wat een document reflow veroorzaakt. Vraag waardes alleen bij eerste render en resize op.

### **3. animeer met een rAFloop (requestAnimationFrame render)**
Scroll based animaties kan je niet goed/ mooi animeren. Dit wil je ook niet doen met een scroll-event.
> Window.requestAnimation (een enkele reflow-en repaint cycles voor gelijktijdig animaties)

![rAFloop](https://i.imgur.com/32Kaf5C.png)

### **4. Stop alles buiten view**
Intersection observer API
Dom en target element of de viewport
neemt asycnchoorn aan

Waarom is dit goed?
- lazy loaden media
- pauzeren van videos
- pauzeren animaties
- verberg fixed elementen met visibilty: hidden (ipv opacity: 0) zorgt voor minder lagg

Hoe wij deze principles hebben toegepast:
- Checken of de gebruiker prefersReducedMotion aan heeft staan