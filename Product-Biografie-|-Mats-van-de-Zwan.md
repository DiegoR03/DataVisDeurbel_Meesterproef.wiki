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
