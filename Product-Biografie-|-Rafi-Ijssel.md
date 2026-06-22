# Week 1

## Maandag
Vandaag hebben we te horen gekregen wat ons project is en wie onze opdrachtgever is. Wij gaan bezig met de datavisdeurbel. 

Het eerste wat we hebben gedaan is kijken wat we al weten en daar op bedenken wat we willen gaan maken.

We gingen hierna naar Victor bij het bedrijf waar hij werkt. We hebben hier met hem gepraat over wat onze leerdoelen zijn en wat we allemaal van plan zijn om te gaan doen. Hierna weer naar school, omdat we ook een gesprek met Cyd hebben. Zij gaf ons wat meer informatie over de visdeurbel en wat en waar de data is en staat. Ook hebben we de bestanden gekregen waar alle info staat over de huisstijl.

## Dinsdag
Vandaag hadden we met het team een online meeting. Hierin hebben we een trello bord aangemaakt om de taken in te zetten en een logische taakverdeling te maken. Ik heb hierbij de code conventions gedaan zodat we duidelijk hebben hoe we de code opsschrijven voor zo min mogelijk merge conflicts. Ook heb ik gekeken naar de huisstijl, want daar moeten we ons strict aan houden tijdens dit project. 
We hebben ook gekeken welke van de grafieken we gaan gebruiken. We zijn hierbij uitgekomen dat ik de grafiek ga doen over de vis van het seizoen. 


# Week 2

## Dinsdag

## Woensdag
Vandaag heb ik vissen gespot. Niet in het echt natuurlijk, maar met de visdeurbel. De vissen waren namelijk best actief deze ochtend. 

# Week 3

## Maandag
We hadden vandaag als eerste een gesprek met Victor. We hebben laten zien wat we hadden gepresenteerd aan de opdrachtgever en laten zien wat onze website tot nu toe is. Hij kwam met het idee ook een drag en drop toe te voegen aan de website bij het aquarium. Als je ze dan erbuiten haalt dan verstikken ze ook. Dit vond ik best een leuk idee en dat ga ik zeker toepassen. 
We hebben het besluit genomen om over te gaan naar Astro. Dit omdat je dan veel beter server side kan renderen en het allemaal wat sneller gaat.

## Dinsdag
Vandaag ben ik de dag begonnen met mijn code overzetten naar Astro. Dit is gelukkig redelijk makkelijk. Het fijne van Astro is namelijk dat het allemaal een beetje op normale html lijkt. 
Ik ben ook weer verder gegaan met het aquarium. Ik heb er voor gezorgd dat de legenda er wat beter uit ziet. Het staat nu allemaal wat netter en ziet er wat georganiseerder uit. 

## Woensdag
Ik ben de dag vandaag begonnen met een workshop. Dit was de workshop over "javascript voor beginners" van Jad. Ik heb hierbij geleerd hoe we met functions, strings, objects, arrays en forEach werkt. Hierbij is ook uitgelegd dat je heel makkelijk met backticks kan werken. Toen de workshop voorbij was hebben we ook nog een gedeelte van de gevorderde workshop gedaan. We hebben hierbij het gedeelte van classes gedaan. Dit ging best goed af.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/18f753dd-76d9-4814-8529-d873ba3d01be" />

_Workshop voor beginners_

<img width="600" alt="image" src="https://github.com/user-attachments/assets/ee36336a-1437-4e03-842e-d0dea2238641" />

_Workshop voor gevorderde_


## Donderdag
Vandaag heb ik er voor gezorgd dat het "aquarium" er wat levediger uit zag. Ik heb hierbij voor gezorgd dat er bubbels van beneden naar boven gaan. Ook heb ik een laagje zand of slib toegevoegd op de bodem. Ook heb ik van de assets die we hebben gekregen van Studio Moan de planten en de fiets gebruikt. Die heb ik op de bodem gezet. 
Als feedback had ik ook gekregen dat er verschillende opties moesten komen over wat je kan zien, dus heb ik ook een top 3 meest gespotte vissen toegevoegd. Dan komen alleen de meest gespotte in het aquarium en bovenin zie je hoe de vissen heten met een image erbij. Dat heb ik ook nog toegevoegd. 


<img width="700" alt="image" src="https://github.com/user-attachments/assets/f424cfb5-b975-41cf-b910-8638c121893f" />

_Het aquarium waarbij alle vissen te zien zijn_

<img width="700" alt="image" src="https://github.com/user-attachments/assets/1041ad78-e00e-4d6e-9671-b979a90dcf58" />

_Het aquarium met de top 3 vissen_

# Week 5
Git-geschiedenis opgeschoond: Een grote push-fout naar GitHub opgelost door de commit-geschiedenis te resetten en te ontdoen van te zware bestanden. De code staat nu foutloos en zonder conflicten op GitHub.

Visuele hiërarchie verbeterd: Een algoritme geschreven dat de vissen in het aquarium schaalt op basis van hun echte grootte. Een meerval is nu ook écht indrukwekkend veel groter dan een alver.

Natuurlijke animaties toegevoegd: Vissoorten zwemmen nu op hun eigen basissnelheid. Door een kleine random factor in de CSS-animatieduur te bouwen, zwemmen vissen in een organisch tempo en halen ze elkaar in.

Custom hover-interactie gebouwd: Een custom tooltip ontworpen in CSS en JavaScript die vloeiend met de muiscursor meebeweegt. Zodra een bezoeker over een vis hovert, verschijnt direct de juiste naam in beeld.

Aquariumpopulatie verhoogd: De code zo aangepast dat er op basis van de CSV-data meer vissen tegelijkertijd rendering-ruimte krijgen, wat zorgt voor een levendiger eindresultaat.












# Productbiografie: De Ontwikkeling van het Interactieve Aquarium

In dit uitgebreide document beschrijf ik het iteratieve ontwikkelproces van mijn bijdrage aan het Visdeurbel-project: de interactieve datavisualisatie van het aquarium. Wat in de conceptfase begon als een traditioneel plan voor een statische grafiek, is door voortschrijdend inzicht en technische experimenten uitgegroeid tot een dynamisch, schaalbaar en digitaal ecosysteem. 

Hieronder neem ik je stap voor stap mee door de architectuur, de gemaakte designkeuzes, de refactoring-slagen en de technische obstakels die ik heb overwonnen.

---

## 1. Conceptwijziging & Data-Integratie: Van CSV naar Frontend

Het oorspronkelijke idee was om de verzamelde vis-data te presenteren in de vorm van een tijdlijn of staafdiagram. Al snel realiseerde ik me dat dit afbreuk deed aan de speelsheid van het onderwerp. Data over vissen in een Utrechtse gracht smeekt om een visuele aanpak. Daarom besloot ik het roer om te gooien en de gracht digitaal na te bouwen.

De eerste grote drempel was de architectuur van de dataflow. We werkten met het Astro-framework, waarbij een zwaar CSV-bestand op de server wordt ingeladen. Ik moest een robuuste brug bouwen om deze server-data veilig naar mijn client-side JavaScript te loodsen. 

**De oplossing:**
Ik heb gebruikgemaakt van inline scripting in de Astro-omgeving om de geparste data als een globale variabele op het `window`-object te plakken. In mijn uiteindelijke component haalde ik dit op, waarbij ik direct een fallback (`|| []`) inbouwde om crashes te voorkomen als de data onverhoopt leeg zou zijn. Daarnaast moest de ruwe tekst-data bruikbaar gemaakt worden voor eventuele tijd-gebaseerde logica:

```javascript
// Voorbeeld van de data-opschoning en beveiliging
const rawData = window.SERVER_VIS_DATA || [];

const data = rawData.map((item) => ({
  ...item,
  // Zet de platte tekst om naar een bruikbaar JavaScript Date-object
  created_at: item.created_at ? new Date(item.created_at) : null,
}));

initAquarium(data);
```

---

## 2. Visuele Opbouw en Atmosfeer: Geavanceerde CSS

Om de gebruiker het gevoel te geven dat ze daadwerkelijk onder water keken, was een simpele blauwe achtergrond niet voldoende. Ik heb de interface (`MainAquarium.astro`) rijk aangekleed met een dieptemeter, een verzonken fietswrak en diverse waterplanten.

Om prestatieproblemen met zware afbeeldingen te voorkomen, heb ik zoveel mogelijk sfeer gecreëerd met pure CSS:
* **De Modderbodem:** Door pseudo-elementen (`::before` en `::after`) te gebruiken, kon ik een gelaagde bodem maken zonder extra HTML-elementen (DOM-vervuiling) toe te voegen. Ik combineerde naadloze modder-texturen met CSS-filters voor een troebel effect:
  ```css
  .main-aquarium::before {
    filter: blur(1.5px) brightness(0.6) sepia(0.3);
    background-blend-mode: overlay;
  }
  ```
* **Luchtbellen-animatie:** Sfeer zit in beweging. Ik heb de JavaScript-functie `createBubbles` geschreven die willekeurige `<div>` elementen in het water injecteert. Via een CSS `@keyframes` animatie drijven deze naar boven, inclusief een lichte dwarreling op de X-as:
  ```css
  @keyframes float-up {
    0%   { transform: translateY(0) translateX(0) scale(1); opacity: 0; }
    50%  { transform: translateY(-300px) translateX(15px) scale(1.1); }
    100% { transform: translateY(-650px) translateX(-15px) scale(1.2); opacity: 0; }
  }
  ```

---

## 3. Dynamische Logica: Zwemmende Vissen met Karakter

Het hart van de applicatie is de logica die de data vertaalt naar visuele elementen op het scherm. Om te voorkomen dat de browser overbelast raakte bij honderden vissen in de dataset, berekent de code een relatief aantal vissen om te renderen, met een harde limiet van maximaal 7 visuele vissen per soort.

Nog belangrijker was het natuurlijke gedrag. Een aquarium voelt nep als elke vis even groot is en even snel zwemt. Ik heb dit opgelost met configuratie-objecten (dictionaries) die per vissoort unieke eigenschappen definiëren:

```javascript
// Configuratie voor schaal en snelheid
const fishScaleMap = {
    "Alver": 0.5,      // Zeer klein
    "Snoek": 1.6,      // Grote roofvis
    "Meerval": 2.2     // Gigantisch
};

const fishSpeedMap = {
    "Alver": 10,       // Seconden om over te steken (snel)
    "Meerval": 35      // Traag en log
};
```
Bij het renderen injecteert de JavaScript deze waardes in de inline-styles, aangevuld met een `Math.random()` berekening. Hierdoor zwemmen twee Alvers nooit exact even hard of op dezelfde hoogte, wat een organisch en onvoorspelbaar beeld oplevert. Tevens heb ik een tooltip toegevoegd die via `mousemove` events de cursor volgt wanneer je over een vis zweeft.

---

## 4. Architectuur-Upgrade: Van Click-Events naar Native Formulier

Naarmate het project vorderde, werd het filtermenu (de legenda naast het aquarium) complexer. In eerste instantie gebruikte ik losse `<p>` tags gekoppeld aan `addEventListener('click')` functies om in JavaScript bij te houden welke vis actief was. Dit was foutgevoelig en moeilijk schaalbaar.

**De Refactor:**
Ik heb de zijbalk drastisch omgegooid naar een native HTML5-formulier. Ik verving de tekst-tags door een `<fieldset>` met `<input type="radio">` en `<label>` elementen. 

Hierdoor nam de browser het gehele geheugenbeheer over. Omdat radio-knoppen van nature exclusief zijn (er kan er maar één tegelijk aan staan in dezelfde groep), hoefde ik geen complexe JavaScript meer te schrijven voor de actieve status. Ik stuurde de weergave nu puur aan via CSS:

```css
/* De radio-button zelf is onzichtbaar gemaakt, maar de CSS state blijft werken! */
.aquarium-filters input[type="radio"]:checked + .filter-btn {
  background: var(--color-purple);
  color: white;
  border-color: var(--color-dark-green);
}
```
**Layout flexibiliteit:** Toen de vissenlijst langer werd dan de vaste hoogte van het aquarium, drukte dit de layout uit balans. Door CSS Flexbox (`align-items: stretch`) toe te passen op de hoofdcontainer en het aquarium een `min-height: 600px` te geven, groeien de waterbak en de zijbalk nu perfect synchroon mee met de inhoud.

---

## 5. Web Accessibility (a11y) & Event Fixes

Een professioneel web-product moet bruikbaar zijn voor iedereen. Daarom was toetsenbordtoegankelijkheid een harde eis voor het filtermenu.

**Uitdaging 1: Visuele Focus**
Ik heb een duidelijke outline toegevoegd voor gebruikers die met de `Tab`-toets door het menu navigeren: `outline: 3px solid var(--color-purple);`.

**Uitdaging 2: Spatial Navigation (Browser Quirk)**
Tijdens het testen ontdekte ik dat de pijltjestoetsen (omhoog/omlaag) weigerden te werken in het radio-menu. Dit kwam omdat ik de radio-inputs visueel had verborgen met `position: absolute`. De browser legde ze daardoor virtueel op één stapel op coördinaat (0,0), waardoor "omhoog" navigeren logischerwijs onmogelijk werd voor de interne ruimtelijke engine. Ik heb dit verholpen door ze `position: static` en `height: 0` te geven, zodat ze hun eigen plek in de fysieke flow van het document behielden.

**Uitdaging 3: Event Hijacking**
Een onverwachte bug ontstond doordat een ander component op de pagina (de Raad de Vis game) een globale `keydown` event listener had die `event.preventDefault()` toepaste op de pijltjestoetsen. Hierdoor kaapte het spel de pijltjes weg en was mijn aquarium-menu feitelijk onbestuurbaar. 
Ik heb dit gefixt door context-bewustzijn toe te voegen aan dat script. Het script controleert nu via `document.activeElement` of de bezoeker daadwerkelijk met zijn focus "binnen" de game zit, voordat het de standaard functionaliteit van de browser blokkeert.

---

## 6. Prestaties en Responsiveness (Mobile First)

Tot slot heb ik de prestaties gewaarborgd voor verschillende apparaten en omgevingen:

* **Responsiveness:** Op desktop toont het aquarium extra elementen zoals planten en hout. Het renderen van overlappende, semitransparante PNG's met CSS-filters kost echter veel GPU-rekenkracht op mobiele apparaten. Daarom verberg ik deze niet met `opacity: 0` (waarbij de browser ze nog steeds berekent), maar verwijder ik ze definitief uit de render-tree via CSS:
  ```css
  @media (max-width: 1100px) {
      .plant-4, .plant-5, .wood {
          display: none !important;
      }
  }
  ```
* **Server-Side Rendering (SSR) Veiligheid:** Omdat Astro de pagina's pre-rendert op een server, crashte de applicatie initieel op objecten die alleen in een webbrowser bestaan (zoals `document` en `window`). Ik heb mijn JavaScript initialisatie-code robuust gemaakt door deze veilig in te kapselen:
  ```javascript
  // Voorkomt crashes tijdens de Astro server-build
  if (typeof window !== "undefined") {
    document.addEventListener("DOMContentLoaded", initMainAquarium);
  }
  ```

## Conclusie
De ontwikkeling van dit aquarium was een uiterst leerzame exercitie. Door continu te refactoren en kritisch te kijken naar performance, toegankelijkheid en semantiek, staat er nu een robuust component. Het combineert complexe DOM-manipulatie, geavanceerde CSS-technieken en strakke data-afhandeling tot één soepele, interactieve gebruikerservaring.







# Bronnenlijst
- https://visdeurbel.nl/
- https://d3js.org/getting-started
- https://observablehq.com/@d3/gallery?utm_source=d3js-org&utm_medium=page-nav&utm_campaign=try-observable
- https://bewegingnl.com/web-animation-netherlands/scroll-geactiveerde-effecten-implementeren/
- https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/gap
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/cursor
- https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax