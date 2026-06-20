## Mijn leerdoelen
1. Ik wil graag goed worden in het presenteren van mijn werk aan de opdrachtgever en/of de klant die ik heb gemaakt binnen het groepje.
2. Beter worden in het nadenken over de toegankelijkheid van de website, dus bijvoorbeeld de navigatie, contrast, responsiveness. Ik denk dat ik hier meer ontwerp voor de gebruiker.
3. Vaker initiatief nemen om in Github te werken om meer ervaring op te doen met branches, Github repositories en mergen.

Bij dit project wil ik me graag richten op de usability en toegankelijkheid van de website. Vaak richt ik me gelijk op de code of het ontwerp, maar sta ik niet eerst stil bij de gebruiker.

## Gevolgde Workshops
### Week 1
* Sanne: Begrijpen van opdrachtgever en toegankelijkheid
* Cyd: Samenwerken in Github voor beginners

### Week 2
* Leonie: toegankelijkheid en WCAG
* Victor: samenwerken in code

### Week 3
* Leonie: Een testplan maken & communiceren met je opdrachtgever
* Victor: Werken met Astro componenten & CMS structuren

### Week 4
* Jad: JavaScript Medium

<br></br>

## Week 1
Aan het begin van de week zijn we begonnen met een onderzoek naar de opdrachtgever en vanuit daar hebben we vragen bedacht voor de opdrachtgever en coach. We hadden eerst een gesprek met onze coach, Victor, op kantoor. Hij heeft onze leerdoelen en samenwerking op een rij gezet en het traject verder uitgelegd. Na dit gesprek, kregen we de briefing. De opdracht omringt erg veel de visualisatie van de grafieken en werken met verschillende soorten data zoals csv en d3. Ik vind de opdracht erg leuk, maar wel lastig om met zo veel data te gaan werken.

Na de debriefing zijn we een dagje gaan brainstormen over verschillende ontwerpen van de grafieken. We hebben allemaal onze eigen schetsen gemaakt en deze in Figma verwerkt.

<img width="594" height="692" alt="m-proces-figma-1" src="https://github.com/user-attachments/assets/75891864-049c-49c8-bd82-dd5e959fa1c0" />

Later in de week hadden we besproken wie welke onderdelen van de website zou maken en verdere taken onder elkaar verdeelt. We hadden ook een klein begin gemaakt van de html structuur en data Fetchen van het CSV document. Mijn taak was om de sectie visfoto van de maand te maken en de WCAG eisen te onderzoeken. Ik had eerst erg veel problemen met het fetchen van de data, omdat CSV data allemaal nieuw voor mij was. Het was uiteindelijk wel gelukt door veel te vragen aan teamgenoten. Wat bijvoorbeeld een probleem voor mij was, was het feit dat ik de snapshot foto's moest ophalen vanuit een ander javaScript document, dit kon ik makkelijk oplossen door een export function te gebruiken. 

Verder heb ik ook gefilterd naar foto's die herkende vissen bevatten. Dit was wel met wat mdn bronnen en uitleg van Ai gelukt.

<img width="1080" height="500" alt="m-proces-code-1" src="https://github.com/user-attachments/assets/56dfa1bf-871b-4a7e-a359-16fb7a381473" />
<img width="1080" height="500" alt="m-proces-site-1" src="https://github.com/user-attachments/assets/784b8ddd-22d5-4b5f-b771-a974c1c02269" />

Op de laatste dag voor de test heb ik nog de mogelijkheid gemaakt om op de afbeelding te klikken zodat je het op een groter formaat als een dialog kan bekijken. Dit vond ik wel goed werken vooral zodra ik ook de specifieke datumn van de snapshot erin heb gezet. Ook had ik een tooltip gemaakt als je over een afbeelding heen hoverd.

<img width="1495" height="500" alt="m-proces-site-2" src="https://github.com/user-attachments/assets/68b578df-4c50-4980-a2c9-b873efdca648" />
<img width="1507" height="500" alt="m-proces-site-3" src="https://github.com/user-attachments/assets/48a45f82-7b54-47d3-a60a-c97c61f3b9a5" />

UIt de test bleek dat de ideeën wel leuk kan zijn, maar niet heel goed uitgewerkt waren. We hadden bijvoorbeeld een tooltip gemaakt voor een als je over een grafiek hoverd, dit werkt vaak niet goed vanwege accessiblity. Ook was het idee voor de visfoto van de maand wel leuk gedaan, maar de foto's worden door de personen zelf uitgekozen. Hiervoor moeten we dus volgende week een nieuw idee voor bedenken. Volgende week ga ik dus verder kijken naar een leuke manier om een soort spotify wrapped te maken en de highlight van de vissen te laten zien.

<br></br>

## Week 2
Aan het begin van de week zijn we begonnen met een gesprek samen met onze coach. Samen met Victor hebben we besproken wat we vorige week goed vonden gaan, slecht vonden en waar we ons graag verder op willen richten. We hebben alle punten op post-its gezet en hier de belangrijkste van uitgelicht. 

<img width="1500" height="1000" alt="Vis-coach-gesprek-notes" src="https://github.com/user-attachments/assets/41e9f797-6d78-4cc5-81b4-43025786656f" />

De punten waar we ons meer op willen richten voor deze week zijn: 
* Beter voorbereiden op de presentatie aan de opdrachtgever
* Terug kijken naar de notities van de vorige test
* Ons goed richten op de communicatie met de opdrachtgever
* Werken met een betere structuur

Na het gesprek hebben terug gekeken naar de feedback van vorige week. Een groot deel hiervan ging over het feit dat we te veel de originele website aan het na maken zijn. Daarom hebben we goed nagedacht over creatievere ideeën voor de visualisaties. Uit onze brainstorm kregen we allemaal betere ideeën voor onze eigen onderdelen.

Ik had bijvoorbeeld bedacht om een meer interactie toe te voegen aan de website door een spel onderdeel toe te voegen. In dit spel krijg je een willekeurige vis en moet je raden welke vis van het lijstje op de foto staat. Als je het hebt geraden, of op een van de vissen hebt geklikt, krijg je feedback waarin je kan zien of het antwoord goed of fout was, indien het fout was kan je ook het juiste antwoord zien. 

<img width="980" height="754" alt="m-proces-guessing-game" src="https://github.com/user-attachments/assets/5063efda-7262-4849-9064-d5ff24255b25" />

Om dit spel toegankelijker te maken voor meer mensen heb ik ervoor gezorgd om dat je door de antwoord opties heen te navigeren met je pijltjes en tab toetsen. Als een vis de focus state heeft kan je op enter drukken om met deze optie te beantwoorden. Bij de workshop van Leonie over toegankelijkheid en WCAG kreeg ik ook het idee om het spel anders te maken voor mensen die een screenreader gebruiken, je krijgt dan bijvoorbeeld een paar hints over de vis waaruit je de vis kan raden.

<img width="1493" height="500" alt="m-proces-guessing game-2" src="https://github.com/user-attachments/assets/1df4d05f-7b58-43c0-9b30-37d79ab94502" />

Het principe van dit spel in elkaar zetten was niet heel erg moeilijk, door mijn nieuwe ervaring opgedaan bij deze minor had ik dat vrij snel in elkaar gezet. Om de data achter de schermen goed te krijgen was wel een uitdaging. In de data zijn de snapshots de foto's die de mensen van de vissen hebben gemaakt. Elke snapshot heeft een visnaam img url en een likelyhoodoffish, dus hoe groot de kans is dat er een vis is. Het was prima gelukt om de foto's te filteren op de visnamen, waardoor je de onbekende foto's niet meer ziet. Ook was het gelukt om een willekeurige foto op te halen door Math.floor en Math.random. Wat tegen viel, was het feit dat de likelyhoodoffish niet goed werkte. De meeste data objecten hebben een likelyhoodoffish van 0.3183742345, dus als ik filter op 0.5 krijg ik geen foto's. Daarom heb ik gefilterd op 0.345, zodat ik wel genoeg vissen krijg en de hele lage nummers er niet meer zijn. Gelukkig had Victor mij geholpen tijdens zijn workshop, waar hij snel liet zien hoe je kan filteren op likelyhoodoffish. Alsnog krijg je foto's te zien waar geen vissen op staan, dit betekent dat je no steeds foto's krijgt te zien zonder vissen erop.

<img width="1080" height="500" alt="m-guessing-game-code" src="https://github.com/user-attachments/assets/95cc2623-2a55-4f94-9e3c-53e8d3b74ee8" />

Op vrijdag hebben we voor het eerst onze concepten getest bij de opdrachtgever Studio Moan. Ze waren over het algemeen wel positief over onze concepten en vonden dat we hier zeker verder op kunnen bouwen. 

Voor mijn onderdeel was het idee in principe wel leuk, zodra je foto's ziet met een vis is het wel interessant om te raden welke vis het is, dit is dus niet altijd het geval. Daarnaast vond de opdrachtgever dat het ontwerp mensen niet uitnodigd om het spel te spelen, omdat het niet meteen duidelijk is. 

Het bracht ons wel op het idee om een meer vis-gefocuste pagina of popover te maken, waar je leuke feitjes kan zien over de verschillende vissen. Bijvoorbeeld op welk uur de vissen actief zijn en dat je voorbeelden van foto's krijgt te zien die andere mensen hebben gemaakt. 

<br></br>

## Week 3

In het begin van week 3 hebben we weer een meeting met onze coach gehad over hoe week 2 was gegaan. We hadden de presentatie van week 2 samen doorgenomen. Over het algemeen hebben we goede feedback gekregen van Victor over de presentatie en de werkzaamheden. Hij had ons ook aangeraden om Astro te gebruiken zodat je gemakkelijk componenten kan maken en hergebruiken. 

In de middag hebben we dus ons project omgezet naar een Astro framework, wat uiteindelijk makkelijker was dan wij eerst hadden gedacht. We hadden uiteindelijk 0 conflicts bij het mergen van het Astro project wat veel tijd scheelde. Terwijl mijn teamgenoten hier druk mee bezig waren had ik nog de design Rationale aangevuld met de feedback van onze testrondes en uitkomsten daarvan. 

Verder had ik even terug gekeken naar onze feedback van de 2e test en wat de opdrachtgever nou echt nog zou willen in onze volgende versie. Ik heb daarom mijn vissen spel even laten staan en ben ik begonnen aan een vis-feitjes popover. Hierop kan je de leukste weetjes zien van de vis die je hebt geselecteerd, dus bijvoorbeeld: De meest recente snapshot, wanneer deze vis actief is, etc. Dit leek mij wel een leuk, omdat ze graag meer informatie wilde terug zien over de individuele vissen.

<img width="1477" height="753" alt="m-proces-fishdetails-1" src="https://github.com/user-attachments/assets/13b47644-eb20-4483-b9d3-bb3642e4710d" />

De data ophalen van de meest recente foto was lastiger dan ik had gedacht. Ik haal met javaScript de tijden op van de snapshots uit het csv bestand en convert dit naar jS tijden. Dan sorteer ik de meest recente tijden op index = 0 en latere tijden op een hoger nummer. Later in mijn code zeg ik: const recent = recentSnapshots[fishName]?.[0]; wat de meest recente foto ophaald.
<img width="1052" height="634" alt="m-proces-recent-pics-code" src="https://github.com/user-attachments/assets/693cc098-e09a-4547-80bc-7a9f91f2a907" />

Dit werkte aan het begin van de week nog goed. Vanaf dinsdag ochtend begon mijn site erg traag te laden op het moment dat je de website refreshed, het duurde namelijk 16 seconde voordat alle data was geladen. Dit maakte het enorm lastig voor mij om snel verder te werken en tot een beter ontwerp te komen. Ik had het grotere deel van de week besteed om dit probleem op te lossen. Ik kwam er als eerst achter dat ik de enige ben in het team die dit probleem heeft, wat ik raar vond, omdat we allemaal bijna evenveel data inladen en mijn laptop niet persé slecht is. Mijn teamleden wisten hier ook geen raadt mee, het probleem was lastig te definiëren. Ik had als eerst het idee dat het door mijn eigen js bestand kwam. Als tip van Victor had ik mijn code deel voor deel uitgezet om te kijken wat het zo traag maakten. Daarnaast had ik ook mijn functies waar ik data filter omgezet naar een for functie, hiermee ga je maar een keer door alle snapshots heen, in plaats van het gebruik van meerdere forEach functies.

<img width="1463" height="811" alt="m-proces-code-forFunctie" src="https://github.com/user-attachments/assets/d4a9fc05-4503-4346-9ec9-ec16224bfdf4" />

Dit loste allemaal het probleem niet op, omdat het blijkbaar niet door mijn js bestand kwam. Bij mijn teamgenoten laadde de code wel in zoals het hoort. Verder was het wel gelukt om enige feitjes over de vis te laten zien, zoals hoeveel foto's er in totaal van gemaakt zijn. Hier heb ik helaas niet super veel op verder kunnen werken omdat ik te veel tijd had besteed om het back-end probleem op te lossen. 

<img width="1500" height="733" alt="m-proces-fishdetails-code" src="https://github.com/user-attachments/assets/2f2bc60d-0d6f-4df8-b7c6-f4616f9b2284" />

De dag voor de test zat ik nog steeds met dit probleem en had ik ook geprobeerd om te zoeken naar de oorzaak op index.astro. Ik kwam erachter dat het probleem kwam door hoe wij alle visData inladen op index.astro en niet door mijn eigen code. Dit was jammer, omdat ik super veel tijd had besteed om mijn js te optimaliseren en dit maar niet lukte. 

Voor het gesprek was het nog gelukt om visfoto's in te laden van de vis waar je op klikte, in een popover. Daaronder had ik ook nog een feitje laten zien van de vis, namelijk hoeveel visfoto's er van elke zijn gemaakt in totaal.

<img width="1497" height="1228" alt="m-proces-popover-fishDetail" src="https://github.com/user-attachments/assets/5ced2f22-2cb6-4f0b-a90a-3dedad0beaac" />

De test vonden we allemaal over het algemeen wel goed gaan, hij was wel positief over de meeste nieuwe dingen die wij hadden toegevoegd aan onze versie. Ik vond het alleen erg jammer dat ik niet had kunnen maken wat ik wilde maken voor deze test vanwege mijn back-end probleem. Hij vond dat er ook niet veel was veranderd aan mijn onderdeel, wat ook klopte. Ook vond hij het idee niet geweldig, omdat nu de galerij van de vissen erg verstopt stond, en hij het idee geen goede toepassing vond van de andere onderdelen. Hier gaan we dus nog andere versies van maken volgende week.

<br></br>

## Week 4

We zijn de week weer begonnen met een gesprek bij Victor op kantoor. We hebben het gehad over onze vervolgstappen, enige problemen waar we tegenaan liepen en een validatie van onze samenwerking in ons team op post-its. We vinden de samenwerking nog steeds heel goed gaan, maar vonden wel dat we nog moesten kijken naar onze structuur in Astro.

<img width="1600" height="1200" alt="m-proces-victor-2" src="https://github.com/user-attachments/assets/a255845a-3598-420f-95b4-86900f3b59ca" />

Onze eerste vervolgstap was het terugkijken naar de feedback van week daarop en de structuur van onze code zo veranderen, dat wij met componenten werken en meer server-side inladen. De feedback voor mijn deel was best duidelijk, ik had namelijk niet enorm grote stappen kunnen maken maken vanwege mijn probleem met de data. Nadat we Astro hadden omgezet naar componenten kon ik wel gemakkelijk delen van de website uit zetten, waardoor het sneller laadde. 

Na een terugblik op onze feedback ben heb ik weer een ontwerp gemaakt in Figma, dat ik erg op lijn vind liggen met de wensen van de opdrachtgever. Ik had bedacht om een sectie te maken waarin je alle vissen van visdeurbel kan leren kennen. Als je op een van de vissen klikt krijg je er meer informatie over te zien, alleen is deze keer de gallerij en informatie niet zo verstopt.

Sinds ik al veel code had en wij nu in componenten werken was het niet zo erg moeilijk om de code om te zetten naar mijn gewenste ontwerp. Ik heb eerst een render functie die html rendert in een ul gebaseerd op soorten vissen voor twee verschillende plekken omdat ik dezelfde afbeeldingen 2 keer gebruik. Nu heb ik dat opgedeeld per component. Verder zorg ik er nu voor dat ik in een forEach functie dat ik de data van de aangeklikte vis ophaal, waaronder de afbeeldingen en de naam. Verder voeg ik een classList toe van 'active' die de popover open of dicht doet en door de variabel isOpen kan je ook de huidig geopenden optie sluiten, wat voor een fijnere UX zorgt.

<img width="1508" height="812" alt="m-code-renderHTML" src="https://github.com/user-attachments/assets/86250802-86fc-416f-a8aa-57e58b80f82a" />

<img width="1502" height="808" alt="m-code-forEach-fishButton" src="https://github.com/user-attachments/assets/f8964e83-433e-4413-acbd-3f097dffd301" />

<img width="1489" height="744" alt="m-week4-ontwerp" src="https://github.com/user-attachments/assets/90155e50-e245-4538-a511-c7f0a7b35a81" />

Dit ontwerp heb ik op gegeven moment wel aangepast, ik vond dat de details nog steeds erg verstopt waren en als alle opties dicht waren was de hele sectie erg leeg. Daarom heb ik het zo veranderd dat je een algemene placeholder hebt voor de popover die altijd een optie open heeft staan.

<img width="1489" height="740" alt="m-fishdetail-w4-ontwerp" src="https://github.com/user-attachments/assets/aa7debb8-6a9d-4512-87da-1c3bfae4857f" />

De opdracht vond dit ontwerp stukken beter dan de verstopte popover, hij vond het ook super leuk dat je nu foto's kon zien per vis. Waar ik nog wel aan moest werken was de hierarchy van de elementen in de popover, de titel van de sectie en de titel van de vis bijvoorbeeld zijn nu even groot. Verder vond hij de knoppen bij dit onderdeel niet passen bij de gehele website omdat we allemaal andere knoppen gebruiken.

<br></br>

## Week 5
In deze week hadden we maar 2 dagen om aanpassingen te brengen aan ons product gebaseerd op de feedback van vorige week. Ik heb er bijvoorbeeld voor gezorgd dat de knoppen meer bij de huisstijl passen van de website en een soort gelijke styling hebben als de andere onderdelen. Daarnaast heb ik meer informatie toegevoegd over de vissen en verschillende visfeitjes gemaakt, wat ik een leuke toevoeging vond.

<img width="1460" height="697" alt="m-proces-week4-leervissenkenne" src="https://github.com/user-attachments/assets/64c7b7bb-bd0d-4d4c-bc9b-7680bac78c83" />

Verder had ik deze week nog op advies van Victor mijn quiz onderdeel aangepast, zodat het duidelijker is dat je het spel kan spelen en mensen sneller snappen wat ze met dit onderdeel moeten doen.

<img width="1490" height="715" alt="??" src="https://github.com/user-attachments/assets/e2a1e75e-d56d-446c-85ec-e6fc44667479" />

### Eindpresentatie bij Studio Moan
Voor de presentatie hadden we een slideshow voorbereidt waar we weer vertelde wat we vorige week als feedback hadden gekregen en wat onze nieuwe onderdelen waren. Wij vonden allemaal de presentatie erg goed gaan, hij was enorm tevreden met het totale product heeft weinig negatieve punten verteld.

Wat nog wel jammer was van het leer onze vissen kennen onderdeel was het feit dat de hierarchy nog steeds niet erg goed klopte. De visnaam was bijvoorbeeld even groot als de titel van de gehele sectie. Daarnaast mochten er nog grotere aanpassingen gemaakt worden aan het ontwerp zelf. Hij had verteld dat dit misschien goed kan werken op een soort Pokemonkaart idee. Op zo'n kaart heb bijvoorbeeld plaatsingen voor herhalende informatie zodat mensen dit makkelijk terug kunnen zien en niet zo veel hoeven te lezen. Hij vond het huidige ontwerp dus wel erg mooi en bij de huisstijl passen, maar hier graag nog aanpassingen in willen zien. 

Ik heb met mijn teamgenoot Diego samengezeten en gekeken naar een betere manier om dit te visualiseren. Diego kwam met het idee om een soort 3D carousel te maken waar je door allemaal kaarten heen kan klikken. Sinds we niet heel erg lang meer hadden om dit aan te passen om Diego mij ook geholpen met het ombouwen van de JavaScript.

Hier zie je dus de laatste versie van het 'leer onze vissen kennen' onderdeel. Je kan op de pijlen helemaal rechts en links klikken om een kaart verder of terug te gaan en je ook op de pijlen in elke kaart klikken om een afbeelding verder of terug te gaan.

<img width="1476" height="730" alt="PokemonCards" src="https://github.com/user-attachments/assets/f89df432-5d36-438f-8f6c-67794862f623" />

In plaats van dat ik nu een algemene functie heb om de details van een popover aan te passen heb ik nu 3 verschillende functies. De functie initFishCarousel() is waar ik de html aan maken voor de huidige viskaart en ook textContent aanmaak.

<img width="1527" height="902" alt="foreachCard" src="https://github.com/user-attachments/assets/459b562f-bec6-4180-b8af-a173f523be57" />

De andere 2 functies zijn voor de posities van de viskaarten en foto's in de viskaarten, deze 2 functies had ik erg veel hulp gekregen van Diego en verdere uitleg van ChatGpt. In updateCarouselPosition() word er eerst voor elke kaart de actieve classes weggehaald, vervolgens zorgt het in 2 if statements ervoor dat de carousel in een nette cirkel rond draait. Als je bijvoorbeeld 5 kaarten hebt, 0 1 2 3 4, en je van positie 0 naar 4 wilt dan berekent het positie 4 als -1. Zodat je niet 4 keer naar rechts gaat maar een keer naar links. Verder geeft het de huidig actieve kaart, de volgende en de vorige een class met active.

De functie movePhoto() zorgt ervoor dat je foto's in de kaarten carousel kan bewegen. Photoindices verplaatst de foto's in de richting waar je op klikt. De if statements daaronder zorgen er weer voor dat je van positie 0 naar 4 gaat of van 4 naar 0 kan gaan.

<img width="1601" height="956" alt="updateCarousel" src="https://github.com/user-attachments/assets/fc2c279c-0595-4328-8e15-f00aa88d5371" />

## Reflectie

Als ik terug kijk op dit project ben ik over het algemeen tevreden met wat ik heb geleerd en gemaakt. Aan het begin van de minor vond ik het werken met grote hoeveelheden data en csv bestanden best lastig, omdat ik hier nog weinig ervaring mee had. Tijdens dit project heb ik veel geleerd over het ophalen, filteren en verwerken van data in JavaScript. Ook heb ik gemerkt dat ik steeds zelfstandiger problemen kan oplossen, al heb ik nog regelmatig hulp gevraagd aan mijn teamgenoten, coach of Ai wanneer ik vast liep. Vooral bij het maken van de verschillende visonderdelen heb ik veel nieuwe technieken geleerd die ik voor dit project nog niet kende.

Mijn belangrijkste leerdoel was om meer na te denken over de toegankelijkheid en usability van de website. Ik denk dat ik hier tijdens dit project zeker stappen in heb gemaakt. Bij verschillende onderdelen heb ik geprobeerd om na te denken over hoe gebruikers met de website omgaan en welke problemen zij kunnen ervaren. Een voorbeeld hiervan is het toegankelijker maken van het vissen spel door toetsenbord navigatie toe te voegen. Ook heb ik tijdens de testen steeds beter geleerd om naar feedback van gebruikers en de opdrachtgever te luisteren en deze feedback te verwerken in nieuwe ontwerpen. Hierdoor ben ik minder snel direct begonnen met programmeren en heb ik vaker eerst gekeken naar wat het beste werkt voor de gebruiker.

Daarnaast ben ik ook meer gaan samenwerken in Github dan ik vooraf had verwacht. In het begin vond ik het werken met branches, repositories en mergen nog best spannend omdat ik bang was om iets stuk te maken. Naarmate het project verder ging kreeg ik hier meer vertrouwen in en werkte ik steeds vaker direct vanuit Github. Ook vond ik het prettig dat we als team goed samenwerkten en elkaar hielpen wanneer iemand ergens vast liep. Vooral bij de laatste versie van mijn onderdeel heb ik veel samengewerkt met Diego, waardoor ik ook beter ben gaan begrijpen hoe bepaalde JavaScript oplossingen werken.

Waar ik nog verder in wil groeien is het presenteren van mijn werk en het sneller loslaten van technische problemen wanneer ik merk dat ik er te veel tijd aan besteed. In week 3 heb ik bijvoorbeeld erg veel tijd gestoken in het oplossen van een performance probleem dat uiteindelijk niet door mijn eigen code werd veroorzaakt. Achteraf had ik hier eerder hulp bij kunnen vragen of sneller kunnen onderzoeken of het probleem ergens anders zat. Ondanks dat ben ik tevreden met het eindresultaat en heb ik het gevoel dat ik tijdens dit project veel heb geleerd over samenwerken, toegankelijkheid en het ontwikkelen van interactieve onderdelen voor een echte opdrachtgever.

## bronnen
*  https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for
* https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams_
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat_
* https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dataset_
* https://developer.mozilla.org/en-Web/HTML/Global_attributes/tabindex_
* https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild_
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random_
* https://developer.mozilla.org/en-US/docs/Web/API/setTimeout_
* https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus_
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join_

### Ai
* ChatGpt
### Content
* https://nl.wikipedia.org/wiki/Kolblei
* https://nl.wikipedia.org/wiki/Snoek
* https://nl.wikipedia.org/wiki/Baars
* https://nl.wikipedia.org/wiki/Alver
