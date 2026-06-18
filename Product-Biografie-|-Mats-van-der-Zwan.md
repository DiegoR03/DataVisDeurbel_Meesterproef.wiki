# Weekplanning

## Week 1 - Oriëntatie en eerste uitwerking
### Maandag
Deze week was de begin van ons project. We begonnen met een kick-off en hebben te horen gekregen welk project we hebben gekregen. In mijn geval was dat dus De Visdeurbel. 

Nadat we te horen hebben gekregen welk project we hebben gekregen hebben we opgeschreven wat er tot nu toe bekend was over het project in ons 'projectvoorstel.' Nadat we dit hadden opgesteld hebben we ook meteen even de standaard dingen aangemaakt zoals een repo, wiki, readme ect. 

Hierna gingen we meeten met Victor om nog een extra kleine introductie te krijgen en eventueel vragen te stellen over het project. Na dit gesprek hadden we ook al meteen het eerste gesprekje met de opdrachtgever (voor de eerste week is dit Cyd) die meteen al onze vragen kon beantwoorden die we al eerder hadden bedacht. 

### Dinsdag
Op de dinsdag hebben we met ons team een online meeting gehad, waarin we nog verder een Trello hebben opgezet met zogenaamde 'tickets.' Dit was ook meteen handig om een taakverdeling te maken. 

Nadat we de taken hadden verdeeld kon ik er meteen mee aan de slag. Zo heb ik al meteen de code conventions besproken met het team en deze opgezet. Daarnaast heb ik onderzoek gedaan naar de huisstijl en ervoor gezorgd dat alle juiste kleuren, typografie ect al in variabelen staan in onze code, zodat we hier straks meteen mee aan de slag kunnen. Hiervoor heb ik dus gewoon de Figma file van de Visdeurbel doorlopen om alles juist op te stellen.

### Woensdag
Deze dag ben ik begonnen met het maken van mijn eerste 'visualisatie.' Ik had de taak gekregen om de bovenste header te maken met de CSV data.

<img width="830" height="323" alt="Screenshot 2026-05-21 at 15 10 43" src="https://github.com/user-attachments/assets/393f984a-726f-415e-a1b7-890631a3ceae" />

Ik begon meteen met het coderen in JavaScript waarin ik de data uit onze data-fetch.js haal waarin onze data staat. Eerst heb ik deze meteen even aangepast naar het Engels, omdat we deze perongeluk al in het Nederlands hadden gemaakt. Ook heb ik ervoor gezorgd dat we nu met import en export alles kunnen exporteren naar de index.js, zodat we maar één JS bestand hoeven aan te roepen in de code.

Ik begon met het tellen van de unieke session ID's om zo het totaal aantal Visdeurbellers te berekenen. Ik gebruik hiervoor een Set, zodat dubbele sessie automatisch genegeerd worden. Vervolgens heb ik alle landen uit de data verzameld en ook hier geteld welk land het vaakst voorkwam.

<img width="718" height="156" alt="Screenshot 2026-05-21 at 15 17 33" src="https://github.com/user-attachments/assets/235f2f74-1acd-41a3-aecf-aff7624050a5" />

<img width="554" height="553" alt="Screenshot 2026-05-21 at 15 21 03" src="https://github.com/user-attachments/assets/ade75a3f-1466-4475-bda5-941a454ddbd3" />

### Donderdag
Vandaag ben ik verder gegaan met de code voor de landen. Ik heb een functie gemaakt die de landcode omzet naar een leesbare naam inclusief emoji vlag, omdat dit ook zo op het Figma bestand is van de Visdeurbel. Uiteindelijk wordt alles gecombineerd in één zin die automatisch in de HTML wordt gezet met een h1 door de class ```intro-text``` te gebruiken.

<img width="771" height="797" alt="Screenshot 2026-05-21 at 15 24 53" src="https://github.com/user-attachments/assets/86cb20ae-5b5d-4559-9322-70ab904af2a8" />

Verder heb ik vandaag gewerkt aan de wave animatie die ook op de echte Visdeurbel website staat. Ik heb hiermee gespeeld met de SVG om dit redelijk vergelijkbaar te krijgen, maar wel net wat anders, omdat het hierdoor toch net wat meer een eigen identiteit geeft. 

<img width="541" height="660" alt="Screenshot 2026-05-21 at 15 47 18" src="https://github.com/user-attachments/assets/2cbd738f-ee15-4b59-9350-75d5260dc6cd" />

Daarna heb ik ook nog even de styling bijgewerkt van de h1 en de header in zijn algemeen.

### Vrijdag
Ik ben vandaag eerst begonnen met een begin maken aan een wereld kaart, om zo te laten zien waar alle Visdeurbellers vandaan komen. Voor de wereldkaart heb ik gebruikgemaakt van D3.js samen met TopoJSON. Ik heb eerst een normale kaart gemaakt en deze daarna gekoppeld aan onze CSV data. Daarna heb ik op basis van landcodes uit de dataset de landen automatische in laten kleuren afhankelijk van het aantal bezoekers van de Visdeurbel. Ik heb de kaart alvast geprobeerd om in de huisstijl te maken, maar hier wil ik volgende keer ook nog verder aan werken.

<img width="853" height="441" alt="Screenshot 2026-05-26 at 11 05 15" src="https://github.com/user-attachments/assets/d0e1ddbc-db50-4b16-acc3-be2f7229746e" />

We hebben vandaag dus ook een meeting gehad met Cyd omdat de opdrachtgever helaas nog niet kon. Hier hebben we ons niet echt op voorbereid, dus het was een beetje rommelig. We konden dit gelukkig als een soort testronde gebruiken, omdat dit nog niet met de 'echte' opdrachtgever was. Hierin hebben we redelijk wat feedback kunnen krijgen waar we volgende week mee aan de slag kunnen.

## Week 2 - Nu begint het echte werk.
## Dinsdag
We begonnen de dag met een gesprek met Victor. Hierin hebben we besproken wat goed ging, wat beter kan en wat de vervolgstappen zijn. We hebben met post-its een muur gemaakt met alle punten waar we snel aan konden denken. Dit zag er dus zo uit:

<img width="1280" height="1144" alt="WhatsApp Image 2026-05-26 at 10 55 28" src="https://github.com/user-attachments/assets/100a03f4-6fef-408c-91d9-cb7bb476b425" />

Hieruit hebben we gehaald dat het samenwerken in ons team al erg goed verloopt! Wat nog beter kan is de voorbereiding op het gesprek met de opdrachtgever, dus daar kunnen we voor het volgende gesprek nog mee aan de slag. 

Hierna ben ik verder gegaan met mijn wereldkaart. Ik heb een klein hover effect toegevoegd wat ervoor zorgt dat je echt het idee hebt dat je over een land heen hovered. Ook heb ik een tooltip toegevoegd, waardoor je nu over de landen kan hoveren en dat je dan ook het aantal mensen ziet dat uit dat land de Visdeurbel hebben bezocht. Ik heb hierbij ook gelet op contrast. Ik dacht namelijk eerst aan witte tekst bovenop een paarse achtergrond, maar toen ik de contrast checker gebruikte kwam ik erachter dat dit contrast niet goed genoeg was. Hierna heb ik de tekst veranderd naar de donkergroene kleur, en dit was wel goed genoeg voor de AA WCAG richtlijnen.

<img width="945" height="407" alt="Screenshot 2026-05-26 at 11 25 16" src="https://github.com/user-attachments/assets/aebd8cdd-dd38-4593-acf5-55551f337fa7" />

<img width="971" height="425" alt="Screenshot 2026-05-26 at 11 25 01" src="https://github.com/user-attachments/assets/7622f27c-40ad-4b75-84fe-0ee59c1164e5" />

<img width="1728" height="870" alt="Screenshot 2026-05-26 at 14 13 19" src="https://github.com/user-attachments/assets/cc732fef-8efe-4ccd-ace2-f2c06d5a061b" />

Verder heb ik vandaag meteen nog een aantal kleine bugfixes gedaan om zo de site net even dat beetje beter te laten werken.

En om echt de dag mee te eindigen heb ik nog heel eventjes een aantal tickets aangemaakt op Trello die zowel met toegankelijkheid als performance te maken hebben. Hier wil ik volgende keer namelijk ook al eventjes wat aan gaan doen.

### Woensdag
Ik ben vandaag begonnen met de toegankelijkheid van de kaart. Hierdoor is de kaart ook bruikbaar voor mensen die geen muis gebruiken. Alle landen zijn nu focusbaar gemaakt via de tab en zijn voorzien van beschrijvende aria-labels, zodat ook screenreaders het voor kunnen lezen. Ook heb ik de tooltip gekoppeld aan zowel hover als focus. Hierdoor blijft dezelfde informatie beschikbaar voor iedereen. Daarnaast heb ik ook nog een skiplink toegevoegd waarmee de wereldkaart overgeslagen kan worden. 

### Donderdag
Ik begon de dag vandaag met een workshop over privacy, toegankelijkheid en HTML van Vasilis. Uit deze workshop kwam wel wat interessants. De Visduerbel slaat natuurlijk veel soorten data op van mensen, maar vanaf wanneer is dit echt een privacy probleem, en moet je hier geen cookies voor gebruiken? Dit wil ik graag morgen bespreken met de opdrachtgever om te zien hoe hun hier tegenaan kijken.

Daarna heb ik wat tips gekregen over de toegankelijkheid van mijn wereldkaart. Hij kwam met het idee om misschien een onzichtbare ordered list te maken voor screenreader gebruikers, zodat ze makkelijk door de hele lijst heen kunnen lopen als ze dit willen, hier moet ik nog een beetje meer onderzoek naar gaan doen, maar het is zeker iets om over na te denken.

Hierna ben ik nog aan de slag gegaan met een debrief schrijven voor Studio Moan voor ons ontmoetingsgesprek voor morgen. Dan krijgen we meteen te horen of alles klopt wat wij denken, of dat er toch nog iets is wat niet klopt. Op die manier kunnen we dan eventuele problemen nog aanpassen/aanvullen. 

Het laatste wat we vandaag hebben gedaan was de weekly nerd waarbij we op bezoek gingen bij Q42. Hier heb ik veel notities gemaakt die terug te lezen zijn in mijn meesterschaps blog.

### Vrijdag
Vandaag was de dag dat we eindelijk de opdrachtgever gingen ontmoeten. Dit was in Utrecht bij Studio Moan. Nadat wij aankwamen en goed werden ontvangen gaven we een kleine presentatie. Hierin stelden wij ons voor, gaven we nog een kleine debrief (deze hadden we de dag van tevoren al opgestuurd), onze eerste itteratie, tweede iteratie en wat onze planning is voor komende week. Tijdens de presentatie hebben we goede, uitgebreide feedback gekregen van de opdrachtgever. Deze weet heel goed wat hij wel of niet wilt, wat het voor ons eigenlijk wel duidelijker maakt. Voor mijn feedback op de wereldkaart heb ik het volgende gekregen:

- Lijst naast de wereld map
⁠- Zo kunnen mensen er snel langs
⁠- Legenda nieuwe plaatsing
- ⁠Skip button meer bij de section houden 
- ⁠Ongemakkelijk gevoel over arme landen
- Achtergrond is wit, maar landen ook
- ⁠Indeling hoe je het laat zien en wat je laat zien nog even veranderen
- ⁠Mist interactie gevoel
- ⁠Misschien per continent
- ⁠Mist een beest "Visdeurbel saus feeling?"
⁠- Text niet gecentreerd houden, is een no go

Dit is veel feedback, maar dat is juist super fijn, want zo kan ik verder met itereren. 

Na het gesprek is het alweer tijd om naar huis toe te gaan, en volgende week beginnen we met een gesprek met Victor over de meeting met de opdrachtgever.

## Week 3
### Maandag
We begonnen vandaag met een gesprek met Victor. Hierin hebben we even besproken hoe het ging bij de opdrachtgever en lieten we ook zien wat we hebben gepresenteerd. Hierbij hebben we de feedback verteld die we erbij kregen en een beetje gespard over wat de vervolg stappen zijn. 

Na ons gesprek ben ik meteen aan de slag gegaan met het verwerken van de feedback en het aanpassen van de layout van de wereldkaart. Ik heb hier een lijst aan toegevoegd met de top drie landen en de styling heb ik van zowel de site als Figma gepakt. Het idee voor de layout heb ik van 'het journaal' gedeelte op de site van de Visdeurbel. Daarnaast hebben we het met elkaar gehad over het Figma bestand zelf, en hebben besloten om deze qua waardes lichtelijk te negeren en de site 1 op 1 qua waarden na te maken. Daardoor heb ik dus nu ook een grid gemaakt die perfect overeenkomt met de echte site. Daardoor kan het perfect geïntegreerd worden. Door deze aanpassingen klopt de grootte van de tekst nu ook ten opzichte van de site door ```clamp``` te gebruiken.

<img width="1727" height="934" alt="Screenshot 2026-06-01 at 15 30 42" src="https://github.com/user-attachments/assets/621d0db7-734d-4183-a7c2-fe19d0963a16" />

<img width="1258" height="689" alt="Screenshot 2026-06-01 at 15 31 09" src="https://github.com/user-attachments/assets/12b5fa73-5dbc-478d-895d-7112d9d0c9ad" />

Als allerlaatste taak voor vandaag heb ik ervoor gezorgd dat mijn kaart nu ook samenwerkt met Astro. Hier zijn wij namelijk vandaag naartoe geswitched. 

Helaas was dat alles waar ik vandaag tijd voor had. Morgen ga ik weer verder met de resterende feedback over de kaart zelf.


### Dinsdag
Ik heb vandaag heel wat aangepast aan de kaart zelf. Nu is de wereldkaart zo gemaakt dat gebruikers nu ook inzicht hebben over waar de Visdeurbel wordt gebruikt, maar ze kunnen nu de kaart op een meer interactieve manier verkennen. Gebruikers kunnen nu op een land klikken waarna er vanuit Utrecht een geanimeerde lijn wordt getekend naar dat land. De kaart zoomt dan ook subtiel in op dat land, zodat de focus wordt gelegd op de gekozen locatie. Ook hebben de landen nu een duidelijkere hover en focus gekregen door een paarse lijn. te trekken om de landen. 

Daarnaast heb ik een ranglijst toegevoegd met de top drie landen waar de meeste visdeurbellers vandaan komen. De lijst is gekoppeld aan de kaart. Wanneer de gebruiker over een land in de lijst hovert, worden beide onderdelen gelijktijdig uitgelicht. Onder de ranglijst worden aanvullende statistieken van het geselecteerde land weergegeven, namelijk het aantal bezoekers, het aandeel van het totaal in percentages en de positie op de ranglijst.

Ik heb als laatste nog wat elementen toegevoegd om de visdeurbelstijl toe te passen door een geanimeerde vis die rond zwemt en luchtbellen die subtiel onder de kaart bewegen. 

<img width="1728" height="859" alt="Screenshot 2026-06-03 at 11 40 04" src="https://github.com/user-attachments/assets/5c803e6e-3a0b-4694-83bd-b8ec36fd17b5" />

<img width="909" height="387" alt="Screenshot 2026-06-03 at 11 40 42" src="https://github.com/user-attachments/assets/ac9c2add-edc2-43a5-bff5-8c36ec60c8d3" />

### Woensdag
Vandaag begon ik de dag met een workshop van Jad over JavaScript voor beginners. Dit was een fijne workshop om even lekker de basis goed bij te spijkeren. Daarna hebben we ook nog even kort gekeken en geoefend met JavaScript classes. Dit vond ik erg interessant en ook handig om te leren.

Verder heb ik vandaag een beetje mijn code aangepast zodat dit allemaal wat netter is, en ik heb op basis van de feedback van de opdrachtgever de skip world map knop altijd zichtbaar gemaakt, en deze bij de world map geplaatst. 

Verder heb ik vandaag weinig kunnen doen aan de kaart zelf, omdat ik de code gewoon even goed moest neerzetten om dit duidelijk voor mijzelf neer te zetten.

### Donderdag
Ik begon vandaag met een workshop van Vasilis en dat was een design review. Hierin hebben we gewoon gekeken naar de dingen die we hebben gemaakt. Hierin had ik vooral de vraag wat ik kon doen met de mobile versie van de site met de wereldkaart. Uiteindelijk kwamen we tot de conclusie dat het handig is als de kaart zoomable en dragable wordt. Hierdoor kan je het ook gewoon op mobiel gebruiken.

<img width="1728" height="868" alt="Screenshot 2026-06-04 at 14 46 43" src="https://github.com/user-attachments/assets/4d32d5dc-ba1b-48c6-a90e-46c73d5bd40f" />

Ik heb ook nog een bug opgelost in de code waardoor je op refresh bij de guess the fish section uitkwam. Dit was een focus verwijderen op een button in de JavaScript. Dus dat was een goede fix. Verder heb ik ook nog wat kleine bugs opgelost met de kaart, zoals het weghalen van het Utrecht label wanneer je op een land hebt geklikt, zodat deze niet in de weg staat.

Ook heb ik vandaag veel van mijn code gerefactored. Ik heb heel mijn world map css en JavaScript beter geordend en duidelijke comments en commentblocks erbij gezet inclusief MARKs om zo het overzicht te houden.

<img width="633" height="791" alt="Screenshot 2026-06-04 at 14 45 59" src="https://github.com/user-attachments/assets/54e78ce4-7c85-421b-bce3-e34c71552110" />

Daarna gingen we nog naar de Voorhoede voor de weekly nerd. Hier is verteld over wat ze daar precies doen. Ook was er nog een talk over accessibility en een talk over offline first design. Ook dit is uiteraard weer terug te lezen in mijn blog.

### Vrijdag
We hebben weer een meeting gehad met de opdrachtgever om de voortgang te bespreken. Tijdens deze sessie hebben we veel feedback gekregen op onze visualisaties. 

Op basis van de feedback heb ik verschillende punten opgeschreven waar ik nog aan kan werken voor de volgende iteratie. Zo moest ik kijken of de kaart meer gebruik kan maken van de paarse huisstijl kleur in plaats van het groen wat ik nu heb. Ook werd er gevraagd om de route standaard te tonen naar het land dat op dat moment op plek 1 staat in de ranglijst. Ook moeten de vissen op de lijn richting Utrecht kijken om zo de reis van de visdeurbellers naar Utrecht te verbeelden. 

Verder kreeg ik feedback op andere details zoals het markeringspunt van Utrecht. Hier willen ze graag het logo van de visdeurbel zien. De statistieken kunnen wat sterker getoond worden door bijvoorbeeld iconen toe te voegen en de goud, zilver en bronze kleur moeten verdwijnen, omdat dit niet past bij de huisstijl. Ook werd aangegeven dat de belletjes bij de kaart meer afleidden dan dat ze iets toevoegen, dus ook deze kunnen weg.

Er waren ook andere meer algemene punten. Zo moest de knop beter uitgelijnd worden. Ook moeten we wat beter de tekststijlen uit het designsysteem toepassen. We gaan nu meer af van de afmetingen van de site dan van Figma. Ook moest ik even onderzoek doen naar waarom bijvoorbeeld Fiji als land een beetje wordt afgesneden en door wordt gezet aan de andere kant van de kaart.

Deze feedback maakte voor mij duidelijk wat ik voor de volgende iteratie moet doen.


## Week 4
### Maandag 
We begonnen de week weer met een meeting met Victor. Hier hebben we onze progressie laten zien en hebben we onze vervolgstappen verteld. Daarna hebben we weer een 'wat ging goed, wat kan beter en vervolgstappen' sessie gehouden op het whiteboard. 

<img width="1600" height="1200" alt="WhatsApp Image 2026-06-08 at 15 57 03" src="https://github.com/user-attachments/assets/69316375-5c96-4d2a-b660-9922421ae29e" />

Hieruit kwam vooral dat we onze code op moesten gaan zetten naar componenten. 

Hier hebben we vandaag dan ook hard aan gewerkt. We hadden eerst een index.js waar alle JavaScript vanuit werd aangestuurd. Dit zorgde ervoor dat de code minder overzichtelijk was en dit zorgde ervoor dat alle scripts geladen werden, ongeacht of de visualisaties daadwerkelijk op de pagina stonden. En dat wil je natuurlijk ook niet. 

Door elke visualisatie te splitsen in hun eigen Astro-componenten is de code nu dus ook meer modular. Elk component heeft nu zijn eigen HTML, styling en JavaScript. De componenten halen nu hun data op vanuit de ```SERVER_VIS_DATA```, Zodat dezelfde dataset niet meerdere keren hoeft te worden ingeladen.

Ik heb verschillende problemen opgelost zoals het initialiseren van de componenten na het laden van de pagina. Ook hebben we de afhankelijkheden van de index.js verwijderd. Nu hebben we dus betere en duidelijkere code geschreven, wat ook makkelijker te onderhouden is. 

<img width="1421" height="903" alt="Screenshot 2026-06-08 at 15 59 48" src="https://github.com/user-attachments/assets/88c7e2bb-28f7-4212-8530-f973f5fb8992" />

<img width="396" height="701" alt="Screenshot 2026-06-08 at 16 00 34" src="https://github.com/user-attachments/assets/09720e08-29f3-4d29-80bc-1b47a3c24ca5" />

### Dinsdag
Ik begon de dag vandaag met de aanpassingen aan de kaart naar aanleiding van de feedback die ik heb gekregen van de opdrachtgever. Ik werk het lijstje van boven naar beneden af. 

Zo heb ik dus de kaart veranderd van de groene kleur naar de paarse kleur van de huisstijl. 

Daarna heb ik ervoor gezorgd dat bij het laden van de pagina al meteen een lijn is getrokken naar het land dat op plek 1 staat. Daarbij heb ik de emoji van de vis aangepast naar een svg van een vis. Dit staat net wat netter. Ook klopt het nu dat de lijn altijd naar Utrecht getekend wordt, en de vis de juiste kant op zwemt. 

Ook heb ik het punt van Utrecht aangepast naar het logo van de visdeurbel, dit geeft ook net wat meer context over waar de visdeurbel zich bevind. 

<img width="644" height="689" alt="Screenshot 2026-06-09 at 12 23 26" src="https://github.com/user-attachments/assets/5d46e308-93ce-481d-aa4f-71a74dcda75f" />

<img width="1211" height="788" alt="Screenshot 2026-06-09 at 12 17 38" src="https://github.com/user-attachments/assets/db822567-fc7a-4a8d-b28b-3da99bdba7fc" />

Daarna heb ik weer een JavaScript workshop van Jad gevolgd. Dit was een medium workshop waarin de volgende punten voorbij kwamen:
- Strings
- Arrays (destructuring)
- Objects (destructuring)
- Optional chaining
- Nullish coalescing
- Search

Dit was een leerzame workshop waarin er een goede basis werd uitgelegd. 

### Woensdag
Vandaag hebben we helaas niet heel veel kunnen doen, omdat The Web You Want dag 2 alweer aangebroken was! Hier hebben we een aantal interessante talk gehad, maar ook een aantal die ik niet zo heel boeiend vond. Ik heb notes gemaakt bij de talk van Leonie Watson, en deze kan je terug vinden op mijn meesterschaps blog.

### Donderdag 
Vandaag stond vooral in het teken van het op orde krijgen van mijn documentatie. Ik heb alles aangevuld wat ik nog extra wou laten zien, maar dit is eigenlijk alles waar ik vandaag aan heb gewerkt. 


### Vrijdag
Vandaag hebben we weer een gesprek gehad met de opdrachtgever, en daar hebben we weer feedback van ontvangen. Voor de wereldkaart die ik heb gemaakt heb ik nog deze laatste puntjes ontvangen:

- Heel veel paars, probeer dat goud achtige kleurtje, of roze of blauwgroen. Dit is voor de lijn en voor de vis.
- Check ook de landcontouren.
- De vis heeft een groene lijn, wat wegvalt op de lijnen van de landen.
- Ruimte tussen emoji en statistieken.
- Actieve styling voor landen.
- De slag wereld kaart over knop ietsjes naar onder.

Hier ga ik de laatste dagen nog aan werken. Ook is ons verteld om verder geen nieuwe dingen te maken, maar om gewoon de puntjes op de i te zetten. 

Verder heb ik vandaag niet zo veel meer kunnen doen.


## Week 5
### Maandag
We begonnen met een meeting met Victor. Hier hebben we weer onze voortgang/feedback besproken. Ook hebben we een klein beetje gewerkt aan de code wat rechttrekken samen met Victor.

Ik heb vandaag veel gewerkt aan het toepassen van de huisstijl voor de hele site. Zo heb ik alle verschillende knoppen die we hebben op de site allemaal een consistente vormgeving gegeven. Dit zorgt ervoor dat je meer het gevoel hebt dat het allemaal bij elkaar hoort. 

Ook de focus indicatoren heb ik aangepast naar de juiste stijl en overal toegepast. 

Ik heb er ook voor gezorgd dat alle spacing klopt t.o.v de echte site, en de juiste font sizes zijn toegepast per heading en paragraphs. 

<img width="374" height="107" alt="Screenshot 2026-06-15 at 16 04 41" src="https://github.com/user-attachments/assets/1aede72b-2e45-480e-83cb-95ca4a47590c" />

<img width="486" height="93" alt="Screenshot 2026-06-15 at 16 05 09" src="https://github.com/user-attachments/assets/8488dcda-eafa-44c3-ac2e-39dbc60eb7d2" />

### Dinsdag
Vandaag stond in het teken van de laatste loodjes leggen, omdat we morgen al de presentatie hebben aan de opdrachtgever! Ik ben vandaag dus begonnen met het toepassen van de allerlaatste feedback die ik heb gekregen. 

Ik begon met het aanpassen van de kleur van de vis, omdat ik als feedback had ontvangen om dit aan te passen. Ook heb ik de lijn van de vis aangepast. 

<img width="184" height="81" alt="Screenshot 2026-06-16 at 09 51 50" src="https://github.com/user-attachments/assets/22919247-666f-488e-ac10-9dc6925f040b" />

Daarna heb ik bij de statistieken van de landen de spacing een beetje aangepast, omdat dit te dicht op elkaar stond. 

De grootste verandering is dat ik er nu voor heb gezorgd dat wanneer je op een land klikt, de kaart daarop inzoomt, maar wel ten alle tijden Utrecht en de lijn in beeld houdt, hierdoor is dat altijd zichtbaar, wat bijdraagt aan de visualisatie.

<img width="1728" height="941" alt="Screenshot 2026-06-16 at 10 52 51" src="https://github.com/user-attachments/assets/3bcc2409-8460-413d-906c-052912358727" />

<img width="446" height="758" alt="Screenshot 2026-06-16 at 10 53 51" src="https://github.com/user-attachments/assets/3c7107d9-58f7-4984-8b08-819d28e8f556" />

Ook heb ik nog even de tooltip aangepast zodat deze net wat beter bij de huisstijl past.


### Woensdag
Vandaag was het zover, de laatste presentatie aan de opdrachtgever. Hier hebben we samen met het andere visdeurbel groepje onze laatste versies laten zien van ons product. De klant was erg tevreden over onze producten en kon niet wachten om hier verder iets mee te doen.

Tijdens onze presentatie kregen we actief nog wat laatste feedback van de opdrachtgever. Deze laatste puntjes wil ik morgen nog gaan verwerken in ons product waarna we echt klaar zijn met het codeer en design gedeelte van deze opdracht.

### Donderdag
Vandaag heb ik de allerlaatste puntjes op de i gezet door nog een kleine aanpassing te maken in de kleuren. Die heb ik nu wat meer onderscheidend gemaakt, en ik heb gebruik gemaakt van meerdere verschillende kleuren binnen de huisstijl.

<img width="1280" height="605" alt="WhatsApp Image 2026-06-18 at 12 50 04" src="https://github.com/user-attachments/assets/854cbf1a-51b0-48c7-a12c-45a1c178e1eb" />


## Bronnenlijst
### D3.js
Gebruikt voor het visualiseren van de wereldkaart, projecties, interacties, zoomfunctionaliteit en SVG-rendering.

* D3 Geo. https://d3js.org/d3-geo
* D3 Zoom. https://d3js.org/d3-zoom
* D3 Selection. https://d3js.org/d3-selection

### TopoJSON
Gebruikt voor het omzetten van wereldkaartdata naar GeoJSON-features die door D3 gerenderd kunnen worden.

* Bostock, M. TopoJSON Client. https://github.com/topojson/topojson-client
* World Atlas. Country Boundaries Data. https://github.com/topojson/world-atlas

### SVG en animaties
Gebruikt voor het tekenen van de vis, de route tussen landen en Utrecht en de bewegende visanimatie.

* MDN SVG Paths Tutorial. https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths
* MDN animateMotion. https://developer.mozilla.org/en-US/docs/Web/SVG/Element/animateMotion
* MDN SVG Basics. https://developer.mozilla.org/en-US/docs/Web/SVG


### JavaScript
Gebruikt voor data-analyse, sorteringen, toegankelijkheid en interacties.

* MDN Array.prototype.sort(). https://developer.mozilla.org/enUS/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
* MDN Map. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
* MDN Set. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set
* MDN URLSearchParams. https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams


### Toegankelijkheid
Gebruikt voor keyboard-navigatie, focus states en screenreader-ondersteuning.

* MDN. Keyboard-navigable JavaScript widgets. https://developer.mozilla.org/en-US/docs/Web/Accessibility/Keyboard-navigable_JavaScript_widgets
* W3C Web Accessibility Initiative. ARIA Authoring Practices Guide. https://www.w3.org/WAI/ARIA/apg/


### Landcodes en vlaggen
Gebruikt voor het omzetten van landcodes naar leesbare landnamen en vlaggen.

* i18n-iso-countries. https://www.npmjs.com/package/i18n-iso-countries


### Astro
Gebruikt voor het opzetten van componenten en het structureren van de website.

* Astro Documentation. https://docs.astro.build


### CSS en responsive design
Gebruikt voor layout, component styling en responsive gedrag.

* MDN. CSS Grid Layout. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
* MDN. Flexbox. https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox
* MDN. Media Queries. https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries


### Huisstijl en ontwerp
Gebaseerd op de aangeleverde Visdeurbel-huisstijl, feedbacksessies met de opdrachtgever en bestaande Visdeurbel-uitingen.

* Visdeurbel. Huisstijlrichtlijnen en ontwerpfeedback. Interne projectdocumentatie.
* Feedbacksessies met opdrachtgever tijdens sprintreviews en voortgangsgesprekken.


### AI-ondersteuning
Gebruikt voor technische ondersteuning, code reviews, refactoring, SVG-animaties, D3-visualisaties en toegankelijkheidsverbeteringen.

* OpenAI. (2026). ChatGPT (GPT-5.5). https://chatgpt.com

