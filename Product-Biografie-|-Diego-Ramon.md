## Inleiding

Elk voorjaar zwemmen er duizenden vissen door de Utrechtse grachten naar de Kromme Rijn om te paren. Via Visdeurbel.nl kan iedereen live meekijken bij de sluis en voor de vissen aanbellen. Dit concept is inmiddels een megasucces met miljoenen fans wereldwijd. Tijdens het afgelopen seizoen (van maart tot 1 juli) is er bij elke druk op de knop data verzameld.
<br><br>
De opdrachtgevers (de gemeente Utrecht, HDSR en Dutch Wall Fish) willen nu iets cools doen met al die info. De opdracht voor studio Moan is kort maar krachtig: ontwerp en bouw een vette, responsive data-visualisatie (het liefst een one-pager) die binnen de bestaande website past. Omdat de visdeurbel een wereldwijd fenomeen is, moet de pagina supergoed performen (snel laden) en voor iedereen volledig toegankelijk zijn volgens de WCAG A-richtlijnen.

### Focus lijnen

Ik zal mij dit project op de komende onderwerpen focussen binnen het ontwerpen en maken van de website:
1. Styling
1. Front-end development
1. Back-end development
1. Planning
1. Documentatie

## Workshops
### Week 1:
- Product testen met Leonie (Volgensmij)
- Github branchen met Victor
<br><br>
### Week 2:
- Code reviewen met Victor
- WCAG & Wetgeving met Leonie
<br><br>
### Week 3
- Javascript voor gevorderde met Jad
- Design review met Vasilis
<br><br>
### Week 4
- Javascript voor gevorderde met Jad
- Geen tweede workship ivm CSS day

## Start

### Leerdoelen:
> 1. Ik wil meer kunnen focussen op één opdracht tegelijkertijd, op dit moment ben ik snel afgeleid en ga ik naar een andere opdracht/functie omdat die bijvoorbeeld in mijn hoofd zit, maar ik moet leren focussen op één tegelijkertijd. Dit is dan bij te houden in Github branches (Bijvoorbeeld een branch maken voor specifiek 1 functie, en deze branch dat ook ALLEEN gebruiken voor die functie) <br><br>
> 1. Ik wil beter leren begrijpen wat de klant verwacht in het product. Op dit moment heb ik voornamelijk ervaring met voor één persoon, maar ik wil het voor meerdere klanten/opdrachtgevers leren. Nu weet ik heel goed hoe ik één persoon blij kan maken, maar meerdere personen hebben meerdere meningen en dan kan conflicten met elkaar. <br><br>
> 1. Meer leren met AI om te gaan, op dit moment gebruik ik AI alleen af en toe om code te reviewen of problemen op te lossen, maar de toekomst maakt steeds meer gebruik van AI, dus ik wil ook echt leren coderen met AI erbij (Dus bijvoorbeeld Co-Pilot). Hiermee wil ik mijn snelheid van functies maken versnellen en daardoor sneller mooie producten maken.

### Debrief
Maandag 18 mei zijn wij van start gegaan met het meesterproef project, ik ben samen met mijn team ingedeeld om het project VisDeurbel te doen. Voordat wij begonnen hebben wij meerdere onderzoeken uitgevoerd:
- Wij hebben een onderzoek uitgevoerd naar de huidige visdeurbel website (<a href="Visdeurbel.nl">Visdeurbel.nl</a>) om erachter te komen hoe de website er op dit moment uitzag en welke elementen belangrijk waren
- Wij hebben een debriefing voorbereid zodat wij duidelijk op een rij hadden welke vragen wij hebben, of de opdracht duidelijk is en of wij onderdelen hadden gemist.
- Wij hebben een gesprek gehad met onze coach, Victor. Tijdens dit gesprek heeft Victor ons kort gesproken over onze leerdoelen, wat wij van de opdracht vinden en of wij alles begrepen
- En als laatste hebben wij een debriefing gehad met Cyd. Onze opdrachtgever was op 18 mei afwezig (en voor de rest van de week ook) dus heeft Cyd ons uitgelegd hoe de opdracht precies in elkaar zit

## Week 1

### Data-fetch
Om te beginnen heb ik een data-fetch gebouwd die alle data uit de Svc file omzet naar bruikbare JSON data. Hoewel de data uiteindelijk naar engels is vertaalt door Mats, heb ik de originele code uitgeschreven het dynamisch gemaakt voor bepaalde onderwepren. Omdat het zo veel Svc data is (ongeveer 40.000 regels aan data), moest ik filteren zodat de HTML pagina het bij kon houden. Hiervoor heb ik origineel de volgende code gebruikt:
```
const toegestaneKolommen = [
    "website_id", "session_id", "visit_id", "event_id",
    "browser", "os", "device", "language", "country",
    "region", "city", "url_path", "url_query", "referrer_query", "event_name", "created_at"
];
```
<br><br>
Met deze code kregen wij de volgende resultaten in een console.log op de website zelf: <br>
<img width="630" height="606" alt="image" src="https://github.com/user-attachments/assets/3d3a7c67-b337-4dc2-9174-c2913f0e2a64" />
<br><br>
Op deze foto zijn meerdere values aanwezig omdat deze destijds alweer waren aangepast door een ander teamgenoot, maar de originele file had veel meer gelimiteerde data.


### Data chart - Tijdstip - Iteratie 1
Ik heb gewerkt aan het uitwerken van een tijdstip chart. In deze chart kan je zijn op welk punt van de dag de meeste bellers zij en wanneer er de meeste vissen zijn gespot. Om dit voor elkaar te krijgen heb ik gebruik gemaakt van `D3.js`, dit visualiseert de charts in de vorm van `<svg>`'s. 
<br><br>
Om de `<svg>` de creeëren heb ik code gebruikt die ik op de website https://d3js.org/getting-started heb gevonden, een voorbeeld hiervan is:
```
const svg = d3.select("#chart")
        .append("svg")
        .attr("viewBox", `0 0 ${baseWidth} ${baseHeight}`)
        .attr("width", "100%")
        // inplaats van .attr heb ik .style gebruikt omdat je met .attr geen auto mag gebruiken als value
        .style("height", "auto")
        .append("g")
        .attr("transform", `translate(${margin.left},${margin.top})`);

svg.append("g")
        .selectAll(".bg-bar")
        .data(visibleHours)
        .join("rect")
        .attr("class", (d, i) => `bg-bar bg-bar-${i}`)
        .attr("x", d => x(d.hour))
        .attr("y", 0)
        .attr("width", x.bandwidth())
        .attr("height", height)
        .attr("fill", "var(--color-white)")
        .attr("rx", x.bandwidth() / 2)
        .attr("ry", x.bandwidth() / 2);
```
<br><br>
Door genoeg van deze svg's te combineren (van lijnen, opvulling en capsules naar kleuren en animaties) heb ik een heel dynamisch en geanimeerde chart kunnen bouwen die past binnen de huisstijl van de pagina en correct de Svc data gebruikt:

<br><br>
// Base chart <br>
<img width="1700" height="525" alt="image" src="https://github.com/user-attachments/assets/eceb8d67-9da8-418e-a930-68cf52808bf0" />

<br><br>
// Chart + Tooltip <br>
<img width="1700" height="525" alt="image" src="https://github.com/user-attachments/assets/e3f960c0-9797-4be7-a861-46559e1d2ea3" />

### Gesprek met Cyd
Tijdens het gesprek met Cyd hebben wij ons werk getoont en onderbouwt. Hoewel dit gesprek soepel liep hebben wij vrijwel meteen gehoord dat we het niet goed genoeg hadden voorbereid. Wij gingen eigenlijk het gesprek in zonder enige presentatie of voorbereiden met de gedachte dat het een normaal gesprek was. Daarnaast hebben wij individueel ons werk laten zien en kregen wij hier feedback op: <br>
* Mats, header emoji werkt niet op windows
* Rafi, vis van seizoen Komt direct uit design, andere manier veel interessanter Leuke scroll animation! text alignment klopt niet
* Diego, beste tijdstip Het lijkt nu op allebei de charts gebruik anchor positioning voor de popup van elke bar chart een button maken of iets accassibility proof gebruiker wat betekent de Y as
* Vis foto van de maan, Jacco niet helemaal de opdracht, foto's zijn hadngekozen let bij de label op toegankelijkheid, gebruik ook een vervangende naam voor elke vis is een spotify wrapped wel leuk!
* Header gewoon weg laten en logo laten staan header past op dit moment ook niet
* Als je een framework gebruikt kan je simpel een component maken en die hergebruiken Wijk vooral af van het design
* code aanleveren op github - met uitleg van elke sectie, of toegankelijkheid hebt getest
* blauwe kleur mag gebruikt worden, maar hou het subtiel
<br><br>
Ik moest meer focussen op het re-designen van het grafiek. Op dit moment heb ik heel erg de designs gebruikt van het originele figma besand, maar Cyd verwacht iets creatievers en nieuws. Zelf ben ik verder gaan brainstormen en ben ik op het volgende gekomen: <br>
- Het grafiek heeft een onder water thema, hier zie je de bodem van een gracht/oceaan
- Inplaats van een simpele kleur om de values te tonen wil ik zeewier of koraal gebruiken om de hoogte aan te tonen.
- Ik wil zowel vissen als bubbles rond laten zweven/zwemmen om wat meer detail te tonen
- Ik wil meerdere values tonen (bijvoorbeeld uploadedFisg en dismissedUpload, nog niet final), dit wil ik dat doen in combinatie met de bodem en het zeewier/koraal.

## Week 2
Ik ben week 2 begonnen het met opnieuw bedenken en redesignen van het grafiek. Vorige week heb ik al gebrainstormed en deze week wil ik ddit uitwerken. Voordat ik het ging uitwerken in HTML ben ik eerst gaan designen in Figma. Dit heb ik gedaan omdat het uitwerken van een design in `d3.js` best ingewikkeld is en veel verschillenden `attributes` gebruiken waardoor ik uren kan verliezen. Ik heb het oude design gebruikt in Figma ne deze om getoverd tot een gloed nieuw design die nog wel gebruik maakt van de huisstijl kleuren. Daarnaast heb ik aan Cyd gevraagd of ik de blauwe kleur in de huisstijl mocht gebruiken, haar antwoord hierop was: <br><br>
"Het mag, maar probeer geen grote onderdelen te vullen met blauw. Het laden tussen de pagina's hebben een water vul animatie en deze valt weg als er veel blauw op de pagina aanwezig is." <br><br>
Om dit te voorkomen heb ik gebruikt gemaakt van een gradient tussen de blauw kleur en de donker groene kleur, zo heb ik het effect van licht van het oppervlakte van het water, maar ook het donkere van de bodem van de gracht: <br><br>
// Figma uitwerking: <br><br>
<img width="1022" height="693" alt="image" src="https://github.com/user-attachments/assets/bf386f8c-61de-4799-bef0-40494dd3bedc" />
<br><br>
### Achtergrond
Nadat ik deze uitwerking met mijn team heb besproken ben ik gelijk gaan coderen in HTML, CSS en Javascript. Hoewel ik het vorige grafiek best goed heb uitgewerkt met `d3.js` was dit een nieuwe soort uitdaging. Ik moest niet aleen de colommen weer aan elkaar vast maken, maar ook werken met animaties. Ik ben begonnen met de colommen aan elkaar vast connecten en deze een gradient achtergrond te geven, maar een gradient achtergrond kan niet zoals met de normale `linear-background` in CSS, dit moet handmatig worden gedaan met `d3.js` sinds het een svg is:
``` 
const svg = d3.select("#chart")
     .append("svg")
     .attr("viewBox", `0 0 ${baseWidth} ${baseHeight}`)
     .append("g")
     .attr("transform", `translate(${margin.left},${margin.top})`);

const defs = svg.append("defs");

defs.append("clipPath")
     .attr("id", "chart-clip")
     .append("rect")
     .attr("width", width)
     .attr("height", height);

const bgGradient = defs.append("linearGradient")
     .attr("id", "bg-gradient")
     .attr("x1", "0%").attr("y1", "0%")
     .attr("x2", "0%").attr("y2", "100%");

bgGradient.append("stop").attr("offset", "0%").attr("stop-color", "var(--color-blue-green)");
bgGradient.append("stop").attr("offset", "100%").attr("stop-color", "var(--color-dark-green)");
``` 
<br><br>
Deze code was ebst complex om te vinden en ik heb veel moeten zoeken en proberen totdat ik de juiste attributes had gevonden, maar uiteindelijk was het resultaat wel een mooie gradient. De CSS optie werkt niet omdat het (technisch gezien) een `svg` is, deze kan je niet aanpassen met een `linear-background` maar alleen met een `fill` en die kun je alleen een gradient geven met javascript (met hoe ik het gebruik). <br><br>

### data visualisatie zeewier
Daarna ben ik verder gegaan met het uitwerken van de data doormiddel van zeewier en de bodem, dit was een flinke uitdaging en ik heb hier ook gebruik gemaakt van Gemini omdat ik dit echt niet alleen kon (leerdoel). Hoewel het in het begin niet helemaal voelde als mijn eigen code heb ik het wel eigen gemaakt door het flink aan te passen naar mijn eigen wensen. Om het zeewier voor elkaar te krijgen moest ik de eerder gefetchte data omzetten naar zeewier dat dynamisch is in lengte, hiervoor heb ik de volgende code gebruikt: <br><br>
```
const seaweedClip = defs.append("clipPath").attr("id", "seaweed-clip");

    const clipPoints = [
        { hour: visibleHours[0].hour, uploadedFish: visibleHours[0].uploadedFish, total: visibleHours[0].total, edgeX: 0 },
        ...visibleHours.map(data => ({ ...data, edgeX: x(data.hour) + x.bandwidth() / 2 })),
        { hour: visibleHours[visibleHours.length - 1].hour, uploadedFish: visibleHours[visibleHours.length - 1].uploadedFish, total: visibleHours[visibleHours.length - 1].total, edgeX: width }
    ];

    seaweedClip.append("path")
        .datum(clipPoints)
        .attr("d", d3.area()
            .x(data => data.edgeX)
            .y0(0)
            .y1(data => y(data.uploadedFish || 0))
            .curve(d3.curveBasis)
        );

    const seaweedContainer = svg.append("g").attr("clip-path", "url(#seaweed-clip)");

    // visibleHours.forEach(createColumn)
    visibleHours.forEach((data, hourIdx) => {
        const colX = x(data.hour) + x.bandwidth() / 2;
        const fishValue = data.uploadedFish || 0;
        const groundY = y(fishValue);
        const topY = y(data.total);
        const seaweedHeight = Math.max(groundY - topY, 0);

        const dismissedValue = data.dismissedUploading || 0;
        const seaweedCount = dismissedValue > 0 ? Math.min(Math.max(Math.floor(dismissedValue / 500), 2), 6) : 0;

        for (let i = 0; i < seaweedCount; i++) {
            const offsetWidth = (i - (seaweedCount / 2)) * (x.bandwidth() / (seaweedCount + 1));
            const bladeX = colX + offsetWidth;
            const dynamicTopY = groundY - (seaweedHeight * (0.8 + (i % 3) * 0.1));

            const seaweedPoints = [
                [bladeX, groundY + 100],
                [bladeX - (10 - i * 2), groundY - (seaweedHeight * 0.35)],
                [bladeX + (10 - i * 2), groundY - (seaweedHeight * 0.65)],
                [bladeX + (Math.sin(hourIdx + i) * 4), dynamicTopY]
            ];

            const lineGenerator = d3.line().curve(d3.curveBasis);

            const colorVariants = [
                "var(--color-purple)",
                "var(--color-pink)"
            ];
            const bladeColor = colorVariants[i % colorVariants.length];

            seaweedContainer.append("path")
                .attr("d", lineGenerator(seaweedPoints))
                .attr("fill", "none")
                .attr("stroke", bladeColor)
                .attr("opacity", 0.6)
                .attr("stroke-width", isMobile ? 4 : 8)
                .attr("stroke-linecap", "round")
                .attr("z-index", 0);
        }
    });
```
<br><br>
Deze code zorgt ervoor dat de lengte van het zeewier dynamisch wordt aangemaakt, maar zorgt er ook voor dat er een kleine data-lijn wordt aangemaakt zodat je sneller en gemakkelijker kan zien dat het hier om een grafiek gaat. De kleuren heb ik aangegeven met variabele uit de CSS sinds deze de huisstijl beter volgen, maar om het wat beter op het oog te laten vallen heb ik een kleine opacity verandering toegevoegd (Nog niet eind beslissing). De hoogte van het zeewier bepaald ik door de hoogte te berekenen vanaf te top van het grafiek. Ik berekent met `const dynamicTopY = groundY - (seaweedHeight * (0.8 + (i % 3) * 0.1));` het zeewier apart van de value van de bodem (sinds deze zin eigen value van `uploadedFish` heeft). Dat in combinatie met de seaweedHeight die ik eerder bereken met `const seaweedHeight = Math.max(groundY - topY, 0);` en wat andere values (die voornamelijk zijn ingevult door steeds een andere value in de voeren en weer te testen) is het zeewier zo accuraat als ik mogelijk kon maken. <br><br>

### Vissen animaties
Om het grafiek wat meer tot leven te brengen heb ik ook animaties toegevoegd doormiddel van bubbels en zwemmen vissen. Omdat ik dit met `d3.js` moet doen heb ik mijzelf gelimiteerd om het eerst te leren en daarna pas complexere animaties te maken (week 3). Hoewel ik al bekent ben met animaties en objecten toevoegen via javscript, was het niet met `svg`'s en  `d3.js`. Om dit te doen heb ik ook hulp gevraagt aan Gemini en heb ik mijn code eigen gemaakt. Ik heb twee functies gemaakt die allebei vrijwel dezelfde werking hebben maar dan met andere eind punten: `function initFishAnimation()` en `function initBubbleAnimation()`. Beide deze functies maken op dezelfde manier objecten aan, maar de uitwerking is anders sinds zij andere start punten hebben (horizontale en verticale as) en andere `svg` uitwerkingen hebben. <br><br>

Voordat ik de `initFishAnimation` kon maken moest ik eerst de vis uitwerken in svg, ik heb dit eerst geprobeert met svg tools online, maar elke keer kwam er een vorm uit die helemaal niet leek op een vis, dus uiteindelijk heb ik aan geminin gevraagt om mijn bestaande svg code aan te passen naar dit: 
<br><br>
```
function createFishPath() {
    return "M0,6 C5,3 13,0 25,0 C32,0 40,5 45,8 L55,2 L52,10 L55,18 L45,12 C40,15 32,20 25,20 C13,20 5,17 0,14 C-3,12 -3,8 0,6 Z";
}
```
<br><br>
Daarna kon ik verder werken aan het uitwerken van beide animaties, hoewel deze ook met Gemini (gedeeltelijk) zijn gemaakt, begrijp ik elk stukje code en weer ik precies hoe het werkt, dit is mijn uitwerking: <br><br>

```
function initBubbleAnimation(svg, width, height, isMobile) {
    const floatingGroup = svg.append("g")
        .attr("class", "bubble-layer")
        .attr("clip-path", "url(#chart-clip)")
    
    const numberOfBubbles = isMobile ? 15 : 20;

    for(let i = 0; i < numberOfBubbles; i++) {
        const bubble = floatingGroup.append("circle")
            .attr("class", "individual-bubble")
            .attr("fill", "rgba(255, 255, 255, 0.5)")
            .attr("stroke", "rgba(255, 255, 255, 0.3)")
            .attr("stroke-width", 1)

        animateSingleBubble(bubble, width, height);
    }

    function animateSingleBubble(bubbleInstance, width, height) {
        const radius= 2 + Math.random() * 6;
        const startX = Math.random() * width;
        const startY = height + 20;
        const endY = -20;
        const duration = 4000 + Math.random() * 5000;
        const drift = (Math.random() * 40 -20);
        const scale = 0.5 + Math.random() * 0.5;

        bubbleInstance
            .attr("cx", startX)
            .attr("cy", startY)
            .attr("r", radius)
            .attr("opacity", 0.6)
            .transition()
            .duration(duration)
            .ease(d3.easeLinear)
            .attr("cx", startX + drift)
            .attr("cy", endY)
            .attr("r", radius * scale)
            .attr("opacity", 0)
            .on("end", () => {
                animateSingleBubble(bubbleInstance, width, height);
            });
    }
}

function initFishAnimation(svg, width, height, isMobile) {
    const fishGroup = svg.append("g")
        .attr("class", "fish-layer")
        .attr("clip-path", "url(#chart-clip)");

    const numberOfFish = isMobile ? 3 : 5;
    
    for (let i = 0; i < numberOfFish; i++) {
        const fish = fishGroup.append("path")
            .attr("d", createFishPath())
            .attr("fill", "var(--color-dark-green)")
            .attr("stroke-width", 1.5)
            .attr("class", "individual-fish")
            .attr("opacity", 0.75);

        animateSingleFish(fish);
    }

    function animateSingleFish(fishInstance) {
        const direction = Math.random() > 0.5 ? 1 : -1;
        const startX = direction === 1 ? -45 : width + 5;
        const endX = direction === 1 ? width + 5 : -45;

        const randomY = 50 + Math.random() * (height * 0.7);
        const duration = 9000 + Math.random() * 3000;
        const scale = 0.4 + Math.random() * 0.5;

        const flipTransform = direction === -1 ? `scale(1, 1)` : `scale(-1, 1)`;

        fishInstance
            .attr("transform", `translate(${startX}, ${randomY}) ${flipTransform} scale(${scale})`)
            .transition()
            .duration(duration)
            .ease(d3.easeLinear)
            .attr("transform", `translate(${endX}, ${randomY + (Math.random() * 60 - 30)}) ${flipTransform} scale(${scale})`)
            .attr("z-index", direction === 1 ? 1 : -1)
            .on("end", () => {
                animateSingleFish(fishInstance);
            });
    }
}
```

<br><br>

// Grafiek + nieuw design <br>
<img width="1611" height="788" alt="image" src="https://github.com/user-attachments/assets/e9c0d41e-7613-4aca-91f0-0429607d1d03" />
<br><br>

// Grafiek + nieuw design + hover <br>
<img width="1423" height="640" alt="image" src="https://github.com/user-attachments/assets/e6eb5b1e-0d1c-42b7-a5fd-7a50ffca80c1" />


### Feedback punten
* Geweigerde uploads niet perse nodig om te zien, is niet nuttig voor de bezoeker.
* Moet net wat meer in de huisstijl, is net iets te 'spongebob'.
* Idee van de grafiek is leuk
* Dag en nacht dingen erbij, van licht naar donker in kleur
* Tekst pijltje moet een gewoom pijltje zijn

## Week 3
Week 3 begon zoals week 2, maar deze keer moesten wij weer naar het kantoor van onze coach. Bij zijn kantoor hebben wij ons product nog een keer gepresenteert. Hier kregen wij nog wat feedback houe wij ons volgende gesprek met de opdrachtgever aan kunnen pakken, waar wij op moetten letten en eventuele andere tips. 
<br>
Na dit gesprek zijn wij gelijk doro naar school gegaan en hebben wij de feedback nogmaals bekeken. Wij hebben de feedback daarna per onderdeel verdeelt en zijn gelijk verder gegaan met de takenverdeling updaten, een Github release maken en nieuwe branches maken zodat wij gelijk verder konden.
<br><br>
Ik ben gelijk begonnen met het verwerken van mijn feedback voor de section "Het beste tijdstip van het seizoen". Er was veel te doen voor deze section, even een recap:
* Geweigerde uploads niet perse nodig om te zien, is niet nuttig voor de bezoeker.
* Moet net wat meer in de huisstijl, is net iets te 'spongebob'.
* Idee van de grafiek is leuk
* Dag en nacht dingen erbij, van licht naar donker in kleur
* Tekst pijltje moet een gewoom pijltje zijn

### Nieuw grafiek
Ik moest doen mijn hele grafiek re-designen, verbeteren en een andere manier vinden om de data te tonen. Ik ben gelijk gaan brainstormen en Figma ingedoken om dit te verbeterem. Hoewel dit flink wat tijd heeft gekost heb ik uiteindelijk wel een beter idee verzonnen:
`Een grafiek (huidig) maar zonder het spongebob thema. Het maakt gebruik van dezelfde huisstijl als de Visdeurbel nu doet, je hebt nog wel vissen en bubbels op de achtergrond, maar je kan deze keer per vis kijken wat het beste tijdstip is.`
<br><br>

Ik ben gelijk begonnen met coderen en heb veel veranderingen gemaakt:
- Ik heb de kleuren van het grafiek zelf veranderd. De water achtergrond is vervavngen voor de licht goude achtergrond van de originele website in combinatie met de paarse kleur als data visualisatie. 
- Ik heb een navigatie balk gemaakt aan de linker kant van het grafiek. Hier kan je kiezen uit "Totale activiteit", "Uploadedfish" en de andere vissen. De totale activiteit spreek voor zichzelf, die laat alle interacties met de deurbel zien. De UploadedFish laat zien wanneer iemand daadwerkelijk een foto heeft geüpload, dit betekent dat het alle vissen samen zijn opgeteld. En de vissen individueel laten zien op welk tijdstep over een hele periode het beste moment is om een bepaalde vis te spotten.
- Daarnaast heb ik onder en naast de grafiek door middel van tekst en pijlen aangegeven om welke waardes het gaat
<br><br>
<img width="1847" height="572" alt="image" src="https://github.com/user-attachments/assets/dd70ed74-61b4-4c84-a56d-6b79e956a4b3" />

### Gemiddelde tijd / Vis activiteit
Nadat ik het grafiek af had ben ik een andere section gaan maken zodat wij nóg een visualisatie konden aantonen bij de opdrachtgever. Dit is de al bestaande sectie die aangeeft hoeveel foto's er zijn ingestuurd en hoelang het duurt voordat je een vis zien. Voor ons is het de opdracht om deze om te zetten naar een visualisatie voor wanneer de visdeurbel offline staat. (Ik heb deze section in een vrij korte tijd gemaakt en ben helemaal vergeten dat de visdeurbel offline gaat)
<br><br>
Voor het eerste gedeelte heb ik een soort visuele timer gemaakt zodat je kan zien hoelang het duurt voordat je gemiddeld een vis zien in combinatie met een echt werkende klok, en toon ik aan welke vis als laatste is gespot. Zo krijgen bezoeker een beetje een idee welke vis zij kunnen verwachten en hoelang dat ongeveer kan duren. Dit heb ik gedaan emt de volgende code (niet alles, want het past anders niet :P)
```
clockGroup.append("circle").attr("r", radius - 6).attr("fill", "none").attr("stroke", "var(--color-dark-green)").attr("stroke-width", 4);
    clockGroup.append("rect").attr("x", -6).attr("y", -radius).attr("width", 12).attr("height", 6).attr("fill", "var(--color-dark-green)").attr("rx", 2);

    const gradenMinuten = (gemiddeldeMinuten / 60) * 360;

    const wijzer = clockGroup.append("line")
        .attr("x1", 0).attr("y1", 0).attr("x2", 0).attr("y2", -(radius - 16))
        .attr("stroke", "var(--color-purple)")
        .attr("stroke-width", 4)
        .attr("stroke-linecap", "round");

    const secondenWijzer = clockGroup.append("line")
        .attr("x1", 0).attr("y1", 0).attr("x2", 0).attr("y2", -(radius - 12))
        .attr("stroke", "var(--color-purple)").attr("opacity", 0.6).attr("stroke-width", 2).attr("stroke-linecap", "round")
        .attr("class", "stopwatch-second-hand");

    wijzer.transition().duration(1200).ease(d3.easeElasticOut.amplitude(1).period(0.4)).attr("transform", `rotate(${gradenMinuten})`);

    let huidigeSeconde = new Date().getSeconds();
    secondenWijzer.transition().duration(1200).ease(d3.easeElasticOut.amplitude(1).period(0.4)).attr("transform", `rotate(${huidigeSeconde * 6})`);

    window.stopwatchInterval = d3.interval(() => {
        huidigeSeconde++;
        secondenWijzer.transition().duration(100).ease(d3.easeLinear).attr("transform", `rotate(${huidigeSeconde * 6})`);
    }, 1000);

    clockGroup.append("circle").attr("r", 5).attr("fill", "var(--color-dark-green)");

    const textDiv = wrapper.append("div").attr("id", "stopwatch-text");
    const minutenTekst = gemiddeldeMinuten === 1 ? "minuut" : "minuten";

    textDiv.html(`
        Gemiddeld duurt het <span class="stopwatch-text-highlight">${gemiddeldeMinuten} ${minutenTekst}</span> voordat je 
        een 🐟 vis ziet. De <span class="stopwatch-text-highlight">${latestFishName}</span> was als laatst gespot.
    `);
```
<br><br>
Door weer met `d3.js` te werken heb ik een klok kunnen tekenen die daarna in combinatie met `const startWindow = new Date(endWindow.getTime() - (60 * 60 * 1000));` zo accuraat mogelijk de echte seconde wijzer volgen. Hiermee heb ik uiteindelijk als resultaat een simpel maar werkende section kunnen maken:
<br><br>
<img width="1852" height="545" alt="image" src="https://github.com/user-attachments/assets/127f0521-39b9-432e-a636-bc852db47515" />
<br><br>
Ik wilde het niet laten op één gedeelte dus heb ik, via de pijl knopjes eronder, nog een gedeelte gebouwd die te maken heeft emt deze tijd. Ik heb een tijdlijn gemaakt van het laatste opgenomen uur zodat bezoeker niet alleen de laatst gespotte vis kunnen zien, maar ook alle vissen van het afgelopen uur. Dit heb ik gedaan met de volgende code:
```
g.append("g")
        .attr("transform", `translate(0, ${tlHeight / 2})`)
        .attr("class", "timeline-axis")
        .call(xAxis);

    if (groupedFish.length === 0) {
        g.append("text")
            .attr("x", tlWidth / 2).attr("y", tlHeight / 2 - 5).attr("text-anchor", "middle")
            .text("Geen vissen gezien in dit uur.");
    } else {
        const dotsGroup = g.append("g").attr("class", "dots-layer");
        const interactionGroup = g.append("g").attr("class", "interaction-layer");

        dotsGroup.selectAll(".fish-dot")
            .data(groupedFish)
            .enter()
            .append("circle")
            .attr("class", (d, i) => `fish-dot dot-index-${i}`)
            .attr("cx", d => xScale(d.date))
            .attr("cy", tlHeight / 2)
            .attr("r", 6);

        dotsGroup.selectAll(".fish-label")
            .data(groupedFish)
            .enter()
            .append("text")
            .attr("class", "fish-timeline-label")
            .attr("x", d => xScale(d.date))
            .attr("y", (tlHeight / 2) - 12)
            .attr("text-anchor", "start")
            .attr("transform", d => `rotate(-45, ${xScale(d.date)}, ${(tlHeight / 2) - 12})`)
            .text(d => d.names.length === 1 ? "1 vis" : `${d.names.length} vissen`);

        interactionGroup.selectAll(".interaction-rect")
            .data(groupedFish)
            .join("circle")
            .attr("cx", d => xScale(d.date))
            .attr("cy", tlHeight / 2)
            .attr("r", 6)
            .attr("fill", "rgba(255,255,255,0)")
            .style("cursor", "pointer")
            .on("mouseenter", function (event, d) {
                const i = groupedFish.indexOf(d);
                d3.select(`.dot-index-${i}`)
                    .attr("r", 8)
                    .style("fill", "var(--color-dark-green)");

                let tooltipContent = `<h3>${tijdFormaat(d.date)}</h3><div id='line'></div>`;
                d.names.forEach(name => {
                    tooltipContent += `<p>🐟 <strong>${name}</strong><br></p>`;
                });

                d3.select("#tooltip")
                    .style("display", "block")
                    .html(tooltipContent);
            })
            .on("mousemove", function (event) {
                const tooltip = d3.select("#tooltip");
                const tooltipNode = tooltip.node();
                const tooltipWidth = tooltipNode ? tooltipNode.getBoundingClientRect().width : 180;

                let leftPosition = event.pageX + 15;
                if (event.clientX + tooltipWidth + 20 > window.innerWidth) {
                    leftPosition = event.pageX - tooltipWidth - 15;
                }
                tooltip
                    .style("left", leftPosition + "px")
                    .style("top", (event.pageY - 40) + "px");
            })
            .on("mouseleave", function (event, d) {
                const i = groupedFish.indexOf(d);
                d3.select(`.dot-index-${i}`)
                    .attr("r", 6)
                    .style("fill", "");
                d3.select("#tooltip").style("display", "none");
            });
    }
```
<br><br>
Deze tijdlijn is in de span van een paar uur gemaakt dus werkt niet helemaal perfect zoals ik het zou willen, maar het laat de data zien op een dynamische manier en op een duidelijke manier. Volgende week (als deze tijdlijn wordt goedgekeurd) wil ik graag verder werken aan het verbeteren van de tijdlijn en meer toepassen van de huisstijl:
<br><br>
<img width="1852" height="546" alt="image" src="https://github.com/user-attachments/assets/09204b53-03fc-4fd1-9686-e795613ae8f8" />


### Feedback punten

Hoelang voordat je de volgende vis ziet / visactiviteit afgelopen uur
* De visdeurbel is uit, dus het heeft geen nut om vissen in het laatste uur te tonen.
* Denk na over hoe je de tijdlijn kan aanpassen naar iets wat ‘niet actueel’ is.

Beste tijdstip van het seizoen
* Gebruik de pijlen die ook op de site staan / of iets wat hierop lijkt.
* Filter is klein. Neemt veel ruimte in en geeft een krap gevoel, geef alles wat meer ruimte.
* Alle tekst in filter is nu uppercase, misschien lowercase?
* Borderradius onderin wordt afgesneden.
* Tijdslijnen zijn moeilijk te zien.
* Doe misschien iets met dag en nacht.
* Geef context om te zeggen wat je laat zien.
* Probeer het dus een beetje aan te sluiten bij de visualisatie met het aquarium.
* Gebruik niet te nieuwe elementen (hergebruik buttons ect)


## Week 4
Week 4 begon vrij normaal, maar ook met een bepaalde druk, het einde kwam meer in zicht en de zenuwen begonnen wel op te bouwen. Wij begonnen weer bij onze coach, zoals vorige week hadden wij ons product nogmaals gepresenteert. Wij kregen nog wat nuttige feedback op zowel ons product als de product biografie en de design rationale! Wij kregen ook nog wat korte tips voor het volgende gesprek, maar op basis van onze info ging dit gesprek een stuk beter.
<br>
Na dit gesprek zijn wij gelijk weer door naar school gegaan. Eenmaal op school gingen wij eerst de feedback terug kijken zodat wij een soort mini planning konden maken wat wij nog konden doen, welke onderdelen vervanging nodig hadden en wie wat doet. 
<br><br>
Ik ben gelijk weer begonnen met het verwerken van mijn feedback voor zowel de sections "Het beste tijdstip van het seizoen" als "Vis activiteit". Ik zal een korte recap geven vopor beide sections
#### Het beste tijdstip van het seizoen
* Knoppen zijn paars en het is niet duidelijk dat het knoppen zijn
* Uploadedfish is niet duidelijk voor de bezoeken
* Geen duidelijk verschil tussen dag en nacht
* De vissen die op de achtergrond zwemmen hebben maar 1 vorm, voeg net zoals "De vis an het seizoen" verschillende vissen toe
* Nog steeds te cartoon achtig
* Ruimte tussen de tekst links (Deurbellers ->) en de navigatie knoppen is te klein
* Gebruik de pijlen van de website bij de teksten

#### Vis activiteit
* Data is niet relevant, het laat de gemiddelde tijd van 'nu' zien terwijl de vis deurbel offline gaat, dus er zal geen 'nu' tijd meer zijn.
* Tijdlijn is ook niet relevant. Tijdlijn laat het afgelopen uur zien, maar de visdeurbel gaat offline. 
* Hele idee van de section goed, maar uitvoering moet voor het seizoen worden
<br><br>

Ik ben gelijk verder gaan werken en brainstormen hoe ik de sections nu wil uitwerken, ik zal weer zoals gewoonlijk elke section uitschrijven hieronder:

### Het beste tijdstip van het seizoen
Hoewel ik flink wat aanpassingen moest maken, hoefde ik niet het hele grafiek opnieuw te maken, dit was een gigantische opluchtig. Ik ben gelijk gaan brainstormen hoe ik de feedback kon vertalen naar oplossingen. Ten eertse moest ik de styling voor de buttons aanpassing zodat het meer past bij de huisstijl, dit houdt in:
* Een witte achtergrond
* Donker groene border
* Donker groene tekst
* Paarse active state
* Beige container achtergrond kleur

<img width="1168" height="919" alt="image" src="https://github.com/user-attachments/assets/3edf453c-ed1f-4ad0-aa48-471e550a1746" />

### Vis activiteit
<img width="1600" height="715" alt="image" src="https://github.com/user-attachments/assets/eacbace8-7f0e-4c5d-b453-9a3a999851c4" />
<img width="1600" height="713" alt="image" src="https://github.com/user-attachments/assets/b1cda609-32e8-4fbb-a7a3-87ba8dadedf3" />




### Feedback punten

