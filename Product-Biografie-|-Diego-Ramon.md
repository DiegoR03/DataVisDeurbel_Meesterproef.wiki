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



