<img width="100%" alt="Screenshot 2024-10-23 at 11 53 43" src="https://github.com/user-attachments/assets/807ff451-2a9b-4e5a-a206-7b50e58d75c5">

***
### Information Design Tech Track

#### Documentatie
> In deze wiki documenteer ik mijn technisch onderzoek, waarbij ik mijn keuzes verdedig, alternatieven bespreek en mijn voortgang en uitdagingen tijdens de ontwikkeling van mijn applicatie uitgebreid beschrijf.

#### Opdrachtsomschrijving
In de Tech Track leer je interactieve en aantrekkelijke datavisualisaties te maken met behulp van JavaScript (ES6) <br>
en tools zoals D3.js en Svelte. Je hebt de vrijheid om een eigen dataset te kiezen en te onderzoeken. De focus ligt <br>
op zelfstandig werken en het toepassen van best practices in visualisatie en code-architectuur.

##### Research question:
`"Which problem was solved by designing SVG?"`

SVG (Scalable Vector Graphics) is ontworpen om enkele beperkingen van andere afbeeldingsformaten zoals JPEG en PNG op te lossen. Het belangrijkste probleem dat het oplost, is dat rasterafbeeldingen (waarbij de informatie wordt opgeslagen in een grid met gekleurde vakjes) niet geschaald kunnen worden zonder kwaliteitsverlies.  SVG’s zijn resolutie-onafhankelijk omdat ze gebaseerd zijn op vectoren, wat betekent dat ze zonder pixelvorming kunnen worden vergroot of verkleind. Daarnaast zijn SVG’s geschreven in XML, wat betekent dat ze eenvoudig te stylen of bewerken zijn met CSS en JavaScript, waardoor ze ideaal zijn voor het web en animaties.

[Juviler, J. (2024, 16 augustus). SVG Files: What They Are, How to Make One, [...]. HubSpot. ](https://blog.hubspot.com/website/what-is-an-svg-file) <br>
[SVG: Scalable Vector Graphics | MDN. (2024, 7 augustus). MDN Web Docs. ](https://developer.mozilla.org/en-US/docs/Web/SVG)

<br>

<img width="850" alt="Screenshot 2024-10-24 at 22 01 53" src="https://github.com/user-attachments/assets/381e90f0-7094-4198-b302-710f1244aff3">

<br>

#### Intresses en concepten

* Sport / fitness: Strava database? Misschien visualiseren waar de meeste mensen hardlopen of de gemiddelde snelheid? Of iets met fitness? Database van welke oefeningen het vaakst worden uitgevoerd + andere variabel zoals bijv. leeftijd.
* Voetbal: API van een bepaalde league (eredivisie / premier league) en dan inzoomen op specifieke statistiek
* Films: IMDB database --> tijdlijn van gemiddelde score? Stijgende of dalende lijn? Welke director regiseert de beste films? Of welk land produceert de best beoordeelde films? Of kijken naar triologie van films en of de eerste film daadwerkelijk de beste is

**Onderzoeksvraag:** <br><br>
`In hoeverre verschilt de beoordeling van vervolgfilms en trilogieën van de oorspronkelijke film in dezelfde filmreeks? Zijn vervolgfilms (zoals deel twee of drie) in termen van score (IMDB, Metacritic & Rotten Tomaties) beter, slechter, of vergelijkbaar met de eerste film?`

#### Database

Ik heb al snel begrepen dat IMDB zelf geen publieke database heeft en dus ben ik op zoek gegaan naar een vergelijkbare database / API, die voldoet aan de vereisten: De database:
* is dynamisch
* is groot (min. 10.000 punten)
* heeft quary of parameter opties 

Verder heb ik natuurlijk passende data nodig waarmee ik mijn onderzoeksvraag kan beantwoorden, en dus ben ik op zoek gegaan naar een database met minstens de volgende variabelen: <br>
1. Titel [naam van de film]
2. Score [rating IMDB en/of Metacritic en/of Rotten Tomatoes]
3. Jaar van uitbrengen
4. Filmposter [afbeelding]
5. Regisseur [voor extra info over film]
6. Genre [voor extra info over film]

**DATABASE:** `https://www.omdbapi.com/ `
<br>
> Voorbeeld:

<img width="1512" alt="Screenshot 2024-10-25 at 09 55 50" src="https://github.com/user-attachments/assets/8a5584c8-d7bc-42b0-b633-aca59658c90c">


#### Workflow
<img width="979" alt="Screenshot 2024-11-08 at 11 51 13" src="https://github.com/user-attachments/assets/38decf3e-51e8-48c9-8367-b10870de4be8">

<img width="850" alt="Screenshot 2024-11-11 at 13 11 45" src="https://github.com/user-attachments/assets/f359478c-8986-44ff-a700-44e8c9c043dc">

### Selection, Joins & Accessor
`const costEffectiveRides = rides.filter(r => r.passengers > 4)`

> Maak voor iedere rendabele rit (=cost-effective ride) een alinea aan, waarin je laat zien: de week, de dag van de week en het aantal passagiers.

<img width="1045" alt="Screenshot 2024-11-11 at 13 21 20" src="https://github.com/user-attachments/assets/24d50c1e-014b-44ca-8770-612e18328147">

<img width="1045" alt="Screenshot 2024-11-11 at 13 21 59" src="https://github.com/user-attachments/assets/07475906-bea0-44c1-8cac-b0a9d6db5402"><br>
<br>

> Maak voor iedere rendabele rit een auto aan. Ik heb deze parameters genomen: iedere auto schuift 100px naar rechts ten opzichte van de vorige.
<img width="1045" alt="Screenshot 2024-11-11 at 13 25 15" src="https://github.com/user-attachments/assets/c1792fff-0d1b-43fe-8fce-cdb587fd78ce">
<img width="1045" alt="Screenshot 2024-11-11 at 13 31 36" src="https://github.com/user-attachments/assets/5277d080-6508-4314-8ee3-21fbf6e9427a"><br>
<br>

### Scales, Domain & Range

> Maak voor iedere rendabele rit een cirkel aan, waarvan de straal evenredig is aan het aantal passagiers. Ik heb deze parameters genomen: iedere cirkel schuift 100px naar rechts ten opzichte van de vorige, de straal is gelijk aan het aantal passagiers / 4
<img width="1045" alt="Screenshot 2024-11-11 at 13 34 08" src="https://github.com/user-attachments/assets/76b16f69-6e3f-42bd-8295-0c1d660c4360">
<img width="1045" alt="Screenshot 2024-11-11 at 13 34 27" src="https://github.com/user-attachments/assets/b74c31a7-8819-4396-b226-2cbaeb4203e0"><br>
<br>

### Filteren, Events & Transitions

<img width="1038" alt="Screenshot 2024-11-11 at 13 55 48" src="https://github.com/user-attachments/assets/c9c585c7-3f6f-4638-ad5e-48987503b57f">

https://github.com/user-attachments/assets/881429ec-c556-4ad0-9c9f-277cd017169b

<br>
<img width="882" alt="Screenshot 2024-11-19 at 15 01 11" src="https://github.com/user-attachments/assets/259e4df5-534b-47f1-8be8-dd0b08a2874d">
<br>

### Data-fetchen

Hieronder zie je de functie die ik heb opgesteld om data te fetchen van de API. Dit was nog wat ingewikkeld aangezien je bij de API request verplicht of een zoekterm of een IMDB-id mee moest geven. Vandaar heb ik zelf een array aangemaakt met titels van trilogiën die ik wil opzoeken. Deze worden vervolgens opgevraagd: <br>

`const response = await fetch(http://www.omdbapi.com/?s=${encodeURIComponent(trilogy)}&apikey=adaa9093);` <br>

Vervolgens gebruik ik de IMDB-id van elke film uit de response om een 2e fetch te doen voor het volledige film object: <br>
`const detailsResponse = await fetch(http://www.omdbapi.com/?i=${movie.imdbID}&apikey=adaa9093);`

Ik sla alleen de data die ik wil gebruiken op in de constante MovieData. Daarna sorteer ik de films op jaar zodat de films op chronologische volgorde in de array staan.

<img width="1169" alt="Screenshot 2024-11-19 at 15 04 01" src="https://github.com/user-attachments/assets/249f735c-7dfb-43f4-acf9-0a677dce758e">


***

### Scales & axes

De eerste stap bij het maken van de grafiek was het instellen van de scales en assen. De x scale gaat van 1 naar het hoogste aantal films binnen 1 v/d trilogiën (maxNumberMovies). De y scale maak ik van van 0-100 (IMDB-rating)

<img width="979" alt="Screenshot 2024-11-19 at 15 51 50" src="https://github.com/user-attachments/assets/3aeae5a3-082a-4209-83c2-858d75a178a0"> <br> <br>

Om de Parallel Coordinates Plot aan te maken moet ik verticale lijnen op de x as aanmaken voor elke film. Om ze juist te positioneren gebruik ik de scales die ik net heb geformuleerd.
>  Inspo: https://d3-graph-gallery.com/graph/parallel_basic.html

<img width="818" alt="Screenshot 2024-11-19 at 15 58 47" src="https://github.com/user-attachments/assets/46d5eba9-e9df-417f-89c2-cf325e5f8fae"> <br> <br>
Voor de x- en y-as maak ik een 'g' aan en positioneer ik ze met behulp van de scales en margins. Op de y-as hoef ik alle ticks te zien in stapjes van 10. Alleen 0, 50 en 100 is genoeg, dus heb ik de ticks ingesteld op 3. <br>

<img width="1000" alt="Screenshot 2024-11-19 at 16 02 41" src="https://github.com/user-attachments/assets/b8c52afa-f121-4b88-89cd-f530680ac934"> <br> <br>

Om te verduidelijken waar de assen voor staan, voeg ik nog labels toe: <br>

<img width="1053" alt="Screenshot 2024-11-19 at 16 12 04" src="https://github.com/user-attachments/assets/10394007-3f4e-444c-9ac3-353748d5b0cb"> 
<br>

<img width="1493" alt="Screenshot 2024-11-21 at 11 57 32" src="https://github.com/user-attachments/assets/c4953bc9-8a2f-4778-ba54-76893561aea3">

***

### Lijnen aanmaken
<br>
Voor het aanmaken van de lijnen gebruik ik nu een forEach, waarmee ik voor elke trilogie een "path" aanmaak en deze vervolgens koppel aan de data. Met behulp van de d3.line methode wordt de data omgezet naar x en y punten waartussen een lijn wordt getekend.
<br><br>

> Voor gebruik van deze d3 methode heb ik https://d3js.org/d3-shape/line deze documentatie gelezen. 

<br>

![Screenshot 2024-11-21 at 12 08 21](https://github.com/user-attachments/assets/d77d5cb9-6bd3-40c6-94bf-d7aa689825fb)
<img width="1484" alt="Screenshot 2024-11-21 at 12 03 12" src="https://github.com/user-attachments/assets/5c88a677-722f-45fe-b960-55b306c1ae80">

***

### Tooltip en hover lijn
<br>
Momenteel wordt er een lijn aangemaakt voor elke trilogie maar er is nog geen manier om te weten welke lijn bij welke trilogie hoort. Om dat op te lossen wil ik een toeltip toevoegen zodra je hovert over een lijn. Zodra er meer lijnen worden aangemaakt in de grafiek wordt het soms ook lastig om ze precies te onderscheiden van elkaar omdat ze door elkaar heen lopen. Om ervoor te zorgen dat je de lijnen apart van elkaar kunt bekijken wil ik een hover effect toevoegen aan een lijn die het volgende doet: de andere lijnen minder zichtbaar maken en de hover-lijn juist highlighten met een opvallende kleur en dikkere stroke. Tijdens een les hebben we geoefend met tooltip, events en mouse-over. Deze kennis en het voorbeeld heb ik gebruikt om dit op te zetten voor mijn eigen project. <br><br>

Wat ik precies die is dat ik alle lijnen aanspreek maar ook het specifieke lijn waarover je hovert. Deze stijl ik apart van elkaar om ze te onderscheiden. Om de lijn aan te spreken waarover je hovert is er een handig element "this". Echter werkte "this" niet zodra ik de mouseover functie omschreef naar arrow function (ES6). Dit vond ik intressant en hierover zal ik dus ook mijn onderzoek vragen. De tooltip maak ik zichtbaar en geef ik de titel van de trilogie mee. <br>

> bron: https://medium.com/@mila_frerichs/how-to-create-a-simple-tooltip-in-d3-js-45040afada07

<img width="896" alt="Screenshot 2024-11-25 at 14 20 25" src="https://github.com/user-attachments/assets/7efd1ff8-b841-4c90-a223-8cbd1543b164">
<img width="1475" alt="Screenshot 2024-11-25 at 14 21 54" src="https://github.com/user-attachments/assets/df345893-ddb6-4dfa-b0e7-54d08acfb30a">





