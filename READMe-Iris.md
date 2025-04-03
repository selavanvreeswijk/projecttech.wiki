<details>
<summary>Conceptualiseren</summary>

### Jobstories

Voor het genereren van ideeën voor functies binnen onze app hebben wij allemaal individueel Jobstories gemaakt. Met het team hebben wij hier later unaniem de vijf belangrijkste voor uitgekozen en verwerkt in de gezamelijke productbiografie. Dit zijn mijn Jobstories: 
1. Wanneer ik niet weet welke plant bij mij past, wil ik een paar vragen kunnen beantwoorden, zodat de app mij een geschikte plant kan aanraden.
2. Wanneer ik milieubewust wil kiezen, wil ik kunnen zien welke planten duurzaam gekweekt zijn, zodat ik een bewuste keuze maak.
3. Wanneer ik een nieuwe plant heb, wil ik automatische herinneringen krijgen voor water en voeding, zodat ik hem goed verzorg.
4. Wanneer ik twijfel of een plant in mijn interieur past, wil ik een foto kunnen maken en de plant daarin zien, zodat ik een betere keuze kan maken.
5. Wanneer ik een plant zoek voor mijn slaapkamer, wil ik aanbevelingen op basis van licht en ruimte, zodat ik zeker weet dat hij daar goed groeit.

## Fase 3: Prototypen

Na het uitwerken van ons app-concept als team, hebben we de eerste wireframes op papier geschetst. Op de homepagina kan de gebruiker een quiz starten via een centrale knop. Deze quiz leidt tot persoonlijke aanbevelingen voor de plant die het beste bij de gebruiker past. De resultaten worden weergegeven op een aparte resultatenpagina, waar elke plant individueel bekeken kan worden. Bovendien kunnen favoriete planten eenvoudig worden opgeslagen op de favorietenpagina.

![home](https://github.com/user-attachments/assets/cb48509b-09e9-441e-a071-31f6cb6555d8)
![quiz](https://github.com/user-attachments/assets/a8638eb9-1926-4d80-bd97-8eb8494c6a57)
![resultaten](https://github.com/user-attachments/assets/d82cb004-2f3e-4a87-9fd7-ed26ff03eaad)
![filteren](https://github.com/user-attachments/assets/1a58b5bd-3c18-4509-abb3-6e574a6fd3aa)
![favorieten](https://github.com/user-attachments/assets/9d70c351-5e8f-42c6-843b-04033c17eba1)

# Evalueren

Ons concept werd erg positief ontvangen, maar na het presenteren van onze wireframes kwamen enkele onduidelijkheden naar voren. Zowel Berry als groep 2, met wie we deze week een feedbacksessie hadden, gaven aan dat de wireframes annotaties misten. Hoewel we ons concept mondeling goed konden toelichten, was de samenhang tussen de schermen niet direct duidelijk. Daarnaast stond op de detailpagina linksboven het label 'Home', wat voor verwarring zorgde over de functie van die pagina.

Voor de volgende week gaan we onze wireframes digitaliseren in Figma, wat direct zorgt voor een strakker en overzichtelijker ontwerp. We zullen de paginaverdeling verder aanscherpen om onduidelijkheden te voorkomen, annotaties toevoegen en de wireframes verwerken in een wireflow, zodat de samenhang beter inzichtelijk wordt.

</details>
<details>
<summary>Technische analyse</summary>

### Technische analyse
Ik ben me gaan verdiepen in het vinden van een geschikte API voor onze plantenmatch. Bij de keuze voor een API is het belangrijk om te bepalen welke functionaliteiten en filteropties we nodig hebben. Voor onze app is het essentieel dat de API afbeeldingen van planten bevat, een korte beschrijving per plant biedt en beschikt over specifieke kenmerken die we kunnen integreren in ons filtersysteem.

Samen met het team hebben we, aan de hand van een requirement list, de volgende filteropties opgesteld:
- Zonlicht
- Normaal licht
- Water geven
- Makkelijk stekken
- Speciale voeding
- Niveau plantenexpert
- Binnen of buiten
- Grootte plant
- Huisdiervriendelijk
- Kindvriendelijk
- Verpotten

Op de detail pagina willen wij de volgende elementen implementeren:
- Zelfde informatie als filteropties
- Soort aarde
- Hoe te verzorgen
- Informatie over planten zoals afkomst, leuke weetjes

Met deze eisen als uitgangspunt ben ik gaan zoeken naar API's voor onze applicatie.
Hieronder volgt een overzicht van de gevonden API’s, inclusief hun sterke punten en beperkingen.

### Perenual Plant API
De Perenual Plant API biedt gegevens over meer dan 10.000 plantensoorten, inclusief afbeeldingen en informatie over verzorging, zoals waterbehoefte, zonlichtvereisten en meer.

- Filteropties: We kunnen planten filteren op basis van waterbehoefte (frequent, gemiddeld, minimaal, geen) en zonlichtvereisten (volle schaduw, gedeeltelijke schaduw, zon-gedeeltelijke schaduw, volle zon).
- Identificatie: De API biedt een identificatiefunctie waarmee we planten kunnen herkennen aan de hand van afbeeldingen.
- Beschikbare gegevens: Naast verzorgingsinformatie biedt de API ook afbeeldingen en algemene beschrijvingen van planten.

### Trefle API
De Trefle API was een botanische JSON REST API die toegang bood tot meer dan 400.000 geregistreerde plantensoorten. Deze API is wel nog in beta sinds 2020, en zijn er geen verdere updates gedaan. 

- Uitgebreide database: Een zeer uitgebreide verzameling plantensoorten.
- Filtermogelijkheden: Hoewel specifieke filteropties zoals zonlicht of waterbehoefte niet expliciet werden genoemd, bood de API mogelijkheden - om te zoeken en te filteren op verschillende plantkenmerken.


Helaas is de Trefle API sinds 3 mei 2021 niet meer beschikbaar. Dit betekent dat deze API momenteel niet bruikbaar is voor ons nieuwe project.

### Plant.id API
Er is beperkte informatie beschikbaar over de Plant.id API, maar deze staat bekend om zijn geavanceerde plantidentificatietools en uitgebreide plantgegevens. Deze API biedt mogelijkheden voor het identificeren van planten en het verkrijgen van gedetailleerde informatie over verschillende soorten.

Gezien onze vereisten voor filteropties zoals zonlicht, waterbehoefte en verzorgingsinstructies, lijkt de Perenual Plant API de meest geschikte keuze. Deze API biedt specifieke filtermogelijkheden die aansluiten bij onze behoeften en biedt daarnaast uitgebreide informatie en afbeeldingen van planten.
</details>

<details>
<summary>Stijlblad</summary>

De visuele identiteit van een app is erg belangrijk en bepaald erg de uitstraling van jouw app en bedrijf. Deze taak heb ik met liefde op mij genomen gezien dit iets is wat ik graag doe. 

### Mood board
Voor het creëren van het stijlblad ben ik begonnen met het verzamelen van inspiratie dat passend is bij ons concept. 
<img width="488" alt="Screenshot 2025-03-14 at 11 57 03" src="https://github.com/user-attachments/assets/7fb1c2e8-43b9-40bf-8811-42df0364224e" />

#### Fonts
Ik begon met het kiezen van een sans-serif font om een rustige uitstraling te creëren, passend bij de educatieve insteek van de Plantmatch. Mijn eerste combinatie, Hiragino Kaku Gothic voor titels en Questrial voor tekst, viel af omdat Questrial alleen in regular beschikbaar was.

Daarna probeerde ik Josefin Sans, waarmee ik titels in capslock schreef om een strakke, rechthoekige vorm te creëren. Hoewel dit aanvankelijk luchtiger oogde, bleek het font te veel scherpe en ronde vormen te combineren, wat onrustig aanvoelde.

Op zoek naar een beter alternatief vergeleek ik Krub, Kumbh Sans, Livvic en Lao Sangam MN. Lao Sangam MN sprong eruit door de grotere letterspacing en dunne font-weight, maar bood geen flexibiliteit in italic of bold.

Uiteindelijk koos ik voor Montserrat. Dit font heeft een aanpasbare font-weight, een open uitstraling en een iets grotere kerning dan gemiddeld, wat zorgt voor extra rust en balans in het ontwerp.


<img width="443" alt="Screenshot 2025-03-14 at 11 47 14" src="https://github.com/user-attachments/assets/62c90c2c-844a-4bba-947f-090c90ec0c5a" />


### kleuren
Daarna verdiepte ik me in de kleuren. Groen en beige waren al snel een logische keuze, omdat ze perfect aansluiten bij het thema planten. Binnen deze kleuren zijn talloze variaties mogelijk, dus ik onderzocht welke tinten het beste werkten.

Om meer diepte te creëren, experimenteerde ik met gradients in plaats van vlakke kleuren. Tijdens het ontwerpen van de Hi-Fi schermen in Figma bleek dat sommige kleuren niet goed pasten, terwijl andere juist verrassend goed werkten. Dit leidde tot enkele aanpassingen in het stijlblad.

Bij de uiteindelijke selectie hield ik rekening met toegankelijke contrastverhoudingen en koos ik voor zachte, niet te felle kleuren die goed samenwerkten zonder de leesbaarheid te verminderen.
<img width="782" alt="Screenshot 2025-03-14 at 11 57 16" src="https://github.com/user-attachments/assets/c35713ea-2fc1-4305-9d91-494297cf7441" />

### Logo
Voor het logo wilde ik een abstract ontwerp dat tegelijkertijd helder en herkenbaar bleef. Daarnaast wilde ik subtiel een plant verwerken in het design.

Ik begon met de letters ‘P’ en ‘M’ van Plant Match als basis en experimenteerde met verschillende vormen. Door meerdere iteraties verfijnde ik het ontwerp steeds verder, totdat ik uiteindelijk een subtiele plantvorm in de ‘P’ wist te integreren. Dit zorgde voor een vloeiend logo dat zowel de naam als de essentie van het concept weerspiegelt.

<img width="435" alt="Screenshot 2025-03-14 at 12 18 17" src="https://github.com/user-attachments/assets/871d5f1d-68f3-440f-85f1-6588408df866" />
<img width="508" alt="Screenshot 2025-03-14 at 12 16 35" src="https://github.com/user-attachments/assets/d6450cf9-e5b3-454c-90e4-4dac86162f52" />


### Uiteindelijke stijlblad
<img width="658" alt="Screenshot 2025-04-03 at 20 27 20" src="https://github.com/user-attachments/assets/5ff5502a-14ae-4795-a00f-decfd5895cc9" />


Na het maken van het stijlblad, ben ik direct begonnen met het verwerken van alle kleurencodes en gradients in de root. Zodat wij deze het gehele process makkelijk kunnen gebruiken

![image](https://github.com/user-attachments/assets/b0eaf5b8-22a1-465c-a1fb-d42ec697280f)


</details>

<details>
<summary>Wireframes</summary>

### Wireframes 

Op basis van de feedback van vorige week zijn Luna-Jay en ik gestart met de wireframes in Figma. Hierbij hebben we zorgvuldig gelet op voldoende witruimte, consistente marges en een uniforme stijl. Het is essentieel dat alle margins en paddings ruim en consequent worden toegepast op elke pagina, zodat het ontwerp overzichtelijk en gebalanceerd blijft.

Daarnaast hebben we rekening gehouden met verschillende gebruiksvoorkeuren, wat terug te zien is in de wireframes voor de resultaten- en favorietenpagina. Gebruikers kunnen hun favorieten op twee manieren bekijken: als een lijstweergave, waarbij de afbeeldingen bijna de volledige breedte van het scherm innemen, of als een rasterweergave met twee planten per rij voor een compacter overzicht. Deze flexibiliteit maakt het mogelijk om snel te navigeren of juist gedetailleerder te kijken. In beide weergaven kunnen gebruikers planten direct toevoegen aan hun favorieten en doorklikken naar de detailpagina, waar meer informatie en eigenschappen van de plant te vinden zijn.

Voor de quiz hebben we boven het antwoordveld een progress bar geïmplementeerd, zodat gebruikers visueel kunnen zien hoever ze in het proces zijn. Dit voorkomt frustratie over een quiz die langer duurt dan verwacht.

Hieronder zijn de wireframes die we hebben ontworpen te vinden. Luna-Jay heeft hier later een volledige wireflow van gemaakt, inclusief annotaties, om de samenhang tussen de schermen duidelijk weer te geven. Deze zijn tevens terug te vinden in de algemene productbiografie.

![Account aanmaken 1](https://github.com/user-attachments/assets/ce7b31d0-8851-404c-8230-491b1a2b16ac)
![Detail-pagina 1](https://github.com/user-attachments/assets/fe6092f8-39d2-430f-9ffd-e1802d996f3f)
![favorieten-pagina 2 1](https://github.com/user-attachments/assets/521df8ab-a38b-4352-9a7c-54508b1ac4f9)
![favorieten-pagina-2 1](https://github.com/user-attachments/assets/15779d25-ec90-486d-ad96-b9e76d5183b6)
![filters 1](https://github.com/user-attachments/assets/6bc908b0-fdaf-4551-b1d8-47afe122c3ac)
![hamburger 1](https://github.com/user-attachments/assets/a01ff61d-5ecb-4718-b903-61e982eca3b1)
![Home-pagina 1](https://github.com/user-attachments/assets/530e7c0c-c6a9-4b7e-b2b2-406360ed29d2)
![Inloggen 1](https://github.com/user-attachments/assets/2d3874f2-1acc-4619-a817-1facdf5fb162)
![Laatste-quiz-pagina 1](https://github.com/user-attachments/assets/b215e5d7-8031-4fc0-b154-5bd3165efb81)
![Quiz-pagina 1](https://github.com/user-attachments/assets/5789c2b9-d64a-4f37-9c67-e0e4b2b555de)
![Resultaten-pagina 1 1](https://github.com/user-attachments/assets/b697d11a-c5ab-4832-bbc9-fe50ef1666f4)
![Resultaten-pagina-2 1](https://github.com/user-attachments/assets/884c332b-c569-4e0a-8484-6ecf6eab1e7b)

Na het uitwerken van de wireframes en het stijldocument heb ik deze omgezet naar een Hi-Fi versie. Binnen de groep waren we het er unaniem over eens om eerst een gedetailleerd ontwerp in Figma te maken voordat we beginnen met coderen. Dit voorkomt dat we tijdens het ontwikkelen nog veel designkeuzes moeten maken, waardoor we ons later volledig kunnen richten op de technische implementatie. 

<img width="885" alt="Screenshot 2025-03-14 at 12 43 28" src="https://github.com/user-attachments/assets/6d6b7e49-bf81-4586-bcb2-08cd7f97da7d" />

</details>

<details>
<summary>Evaluatie met betrekking tot API</summary>

## Evalueren
Tijdens de feedback sessie toonde ik de Hi-Fi Figma schermen die ik ontwikkeld had. Hierbij was ik nog niet helemaal overtuigd van de detailpagina en vroeg hierom aan het andere team wat zij hier anders zouden doen. Dit was achteraf gezien een wat te globale vraag, die ik wat had kunnen verfijnen, toch kwam hier wel antwoord uit waar ik wat aan had. De lijst aan eigenschappen stonden recht onder elkaar. De groep kwam met de feedback dat zij dit ten eerste een te lange lijst vonden en dat zij hier ook graag een visuele weergave voor zouden willen zien.

De lijst aan eigenschappen die wij genoteerd hadden is voortgekomen uit de requirement list, echter hadden wij hier nog niet bij bekeken welke van deze eigenschappen in de API zitten. Luna-Jay heeft hier een overzicht van gemaakt. Vervolgens hebben wij deze met de groep ingedeeld in belangrijke eigenschappen, minder belangrijke eigenschappen en eigenschappen die uberhaubt niet nuttig zijn. Daar is het volgende uit gekomen:

Belangrijk
- Plantsoort
- Hoeveel water
- Hoeveel licht
- Lengte van de Plant

Minder belangrijk:
- min/max temperatuur
- verpotten
- plantgroei
- kleur van de bladeren

Wij hebben er uiteindlijk voor gekozen de belangrijke elementen weer te geven met een illustratie en de minder belangrijke elementen met een dropdown. Om zo de ervaring voor de gebruikers te verbeteren.
</details>

<details>
<summary>Grid- en list-view</summary>

Deze week heb ik gewerkt aan de resultaten- en favorietenpagina. Aangezien we besloten hadden de gebruiker de keuze te geven om de planten op deze pagina in een lijst- of gridweergave te tonen, ben ik me gaan verdiepen in ListJS. De standaard radio buttons heb ik verborgen met display: none en daarna volledig gestyled volgens het Figma-ontwerp.

<img width="78" alt="Screenshot 2025-03-24 at 11 26 55" src="https://github.com/user-attachments/assets/d791a335-675c-465e-8b09-329d0f4b2056" />

Het EJS-bestand is opgebouwd uit een ul met li-elementen, waarin de card-partials zijn opgenomen. Deze partials heb ik gestyled volgens ons Figma-ontwerp. Nadat de back-end de API had gekoppeld, heb ik de partials aangepast zodat de afbeeldingen uit de API correct in de template passen.

<img width="416" alt="Screenshot 2025-03-24 at 11 27 42" src="https://github.com/user-attachments/assets/03e4b688-c386-45a6-9557-594276cda6e3" />


Vervolgens heb ik de radio-buttons voor het kiezen van een list-view of grid-view aan de praat gekregen met javascript. Deze code wisselt tussen een grid- en lijstweergave door CSS-klassen toe te voegen of te verwijderen.
<img width="515" alt="Screenshot 2025-03-24 at 11 26 19" src="https://github.com/user-attachments/assets/5c3e576a-ed3a-4711-a86e-e2127f2849fe" />

<img width="582" alt="Screenshot 2025-04-03 at 22 20 54" src="https://github.com/user-attachments/assets/093b6d74-94b5-48aa-99ee-f69cd1babcbf" />


Uit de feedback sessie bleek dat mensen het fijner vinden eerst de grid-view te zien en later eventueel gerichter te kijken via list-view. Om deze reden heb ik deze omgedraaid, hiervoor moet de class in het ejs bestan ook worden veranderd naar grid-view.

<img width="633" alt="Screenshot 2025-04-03 at 22 01 21" src="https://github.com/user-attachments/assets/a7460233-7513-4c12-b48c-d69a25aacc32" />

![image](https://github.com/user-attachments/assets/ffe86bdd-01c3-4000-981d-bc16a172e445)


</details>

<details>
<summary>Filtreren en sorteren</summary>


### dropdown
Ik heb een sorteerbutton geïmplementeerd en deze gestyled met CSS. De button is echter nog niet functioneel, omdat ik moet wachten tot de connectie met de API verder is ontwikkeld.

<img width="124" alt="Screenshot 2025-03-24 at 11 29 45" src="https://github.com/user-attachments/assets/e8e34140-3e77-4bd5-ac61-83098820d878" />

Dit is hoe deze pagina's eruit zien:

<img width="320" alt="Screenshot 2025-03-24 at 12 11 39" src="https://github.com/user-attachments/assets/d9436a71-d0b2-41dd-a662-3bb2c766a09f" />

<img width="320" alt="Screenshot 2025-03-24 at 12 12 00" src="https://github.com/user-attachments/assets/cf6d063a-b0ba-462c-a013-6c9e408afe08" />

Na het zien van andere mensen hun werk raakte ik geïnspireerd om met iconen te werken voor deze buttons. Dit ben ik gaan implementeren in ons ontwerp. Voor zowel het sorteren als filtreren heb ik een icoon gezocht dat dit simpel, maar duidelijk weergeeft. Dit zijn de iconen, die ik heb gestyled volgens het stijlblad

<img width="102" alt="Screenshot 2025-04-03 at 21 11 53" src="https://github.com/user-attachments/assets/5a689b6b-80a5-43a0-b21e-a9c8e372b774" />


Wanneer je op de sorteer- of filterknop klikt:

Het bijbehorende menu (sorteren of filteren) wordt geopend of gesloten, de knop en het icoon veranderen visueel door de active class en als het andere menu open was, wordt dit automatisch gesloten.

<img width="549" alt="Screenshot 2025-04-03 at 21 11 04" src="https://github.com/user-attachments/assets/b53236ec-4bd9-42e0-baae-dd3075c61a64" />

De volgende code sluit het sorteer- of filtermenu wanneer je buiten de knoppen of opties klikt. Hierdoor blijft de UI netjes en overzichtelijk.
<img width="658" alt="Screenshot 2025-04-03 at 21 20 10" src="https://github.com/user-attachments/assets/7c2cc193-ba79-4dd0-a5cf-f9476f361f9e" />

### form

In de dropdown heb ik een form gemaakt die over dezelfde informatie beschikt als de quiz die Sela aan het maken is. Ik heb hier gekozen voor het gebruik van radio-buttons, gezien de gebruiker zo maar één optie kan selecteren. Elke span heeft meerdere labels met dezelfde naam, zo kun je één radio-button kiezen uit de labels met de zelfde naam.

<img width="919" alt="Screenshot 2025-04-03 at 21 56 04" src="https://github.com/user-attachments/assets/17d261cd-1c95-44bf-bb1b-04854717e7ac" />

<img width="559" alt="Screenshot 2025-04-03 at 21 58 49" src="https://github.com/user-attachments/assets/0a33cfe2-40a6-45b6-b008-cb61ba621682" />




</details>


<details>

<summary>Code efficiënter schrijven</summary>

Na het ontwikkelen van zowel de resultaten- als de favorieten pagina, bleek er veel code-overlap te zijn, aangezien het design vrijwel identiek was. Om dit te vermijden, heb ik veel gebruikgemaakt van herbruikbare classes, zodat ik dezelfde code op beide pagina's kon toepassen zonder duplicatie. De styles en JavaScript had ik in eerste instatie rechtstreeks in het EJS-bestand verwerkt. De styles heb ik geïmplementeerd in onze style.css, daarnaast heb ik een script.js bestand aangemaakt in de statische map om de JavaScript-code voor de front-end uit te voeren. Oorspronkelijk had ik het script toegevoegd aan de server.js, maar dit werkte natuurlijk niet, omdat de server geen DOM-elementen herkent.



</details>


<details>
<summary>Svg's</summary>

Ik heb mij veel bezig gehouden met svg's, deze stonden er in eerste instantie in met het img element. Deze heb ik er met het svg path in verwerkt, waardoor ik de styling kan aanpassen in css. Deze iconen heb ik vervolgens weer gestyled volgens het stijblad, met gradient en groen ik de active state.

<img width="318" alt="Screenshot 2025-03-24 at 12 21 13" src="https://github.com/user-attachments/assets/8db74c1b-89f4-4d6b-84c9-d5c683791497" />

<img width="97" alt="Screenshot 2025-04-03 at 21 39 01" src="https://github.com/user-attachments/assets/92cf33b6-138c-49e2-a454-7993649575bb" />

<img width="966" alt="Screenshot 2025-04-03 at 21 45 52" src="https://github.com/user-attachments/assets/0b0d66e4-cd29-4da8-993a-d43f3efd960e" />

<img width="343" alt="Screenshot 2025-04-03 at 21 47 34" src="https://github.com/user-attachments/assets/27fb1009-d356-457b-8180-6af9b6e45d3b" />

Hierbij ben ik erachter gekomen dat een gradient niet direct in css is te stylen in de in de path moet worden geïmplementeerd.

![image](https://github.com/user-attachments/assets/1639b249-d2dd-452d-b257-3c10c6dc08be)



</details>


<details>
<summary>Zoeken</summary>

### Zoeken
In de partial container heb ik ook een zoekbalk geïmplementeerd. Hiervoor heb ik de documentatie van ListJS op dlo bekeken om de theorie te begrijpen, vervolgens ben ik met ChatGPT aan de slag gegaan om codes te schrijven. Ik ben hier lange tijd mee bezig geweest en schreef hier lange code voor. Het bleef maar niet werken, ik besloot dit te laten liggen en hier later even met Luna-Jay naar te kijken. 

De codes zijn volledig opnieuw geschreven vanaf het begin. Hier waren uiteindelijk helemaal geen lange code en ChatGPT voor nodig. De documentatie was genoeg. Dit was voor mij wel even een besef moment dat ik niet voor alles direct ChatGPT te hulp schiet, maar ook andere bronnen raadpleeg. ChatGPT schrijft namelijk vaak veel langere code dan nodig is

<img width="566" alt="Screenshot 2025-04-03 at 22 15 43" src="https://github.com/user-attachments/assets/a9a8bc97-4e17-4155-92da-f19be2da7d61" />


![image](https://github.com/user-attachments/assets/33342e8b-ef5c-4d8d-abd7-d42b826fd801)

</details>


<details>
<summary>Responsive</summary>

### Responsive 

Ik heb de website responsive gemaakt. Enkele weken geleden hielp Sanne ’t Hooft me mijn portfolio te optimaliseren met minder code, wat ik nu heb toegepast op ‘Plant Match’.
Ik heb alle pagina’s nagelopen en me vooral gericht op de breedte van elementen, de code hieronder is hier een voorbeeld van. Door Width: min(92%, 60em); toe te passen is het element met slechts één regel code responsive, gezien het kijkt naar het kleinste element. Veel elementen hadden voorheen een breedte met vaste waarde dit heb ik op deze manier veranderd. Hierdoor heb ik heel weinig media queries hoeven gebruiken.


<img width="452" alt="image" src="https://github.com/user-attachments/assets/22e44bc7-2422-49a4-972a-29d73cfff60b" />


Voor de grid-view heb ik wel een media query gebruikt. Oorspronkelijk bestond deze uit twee kolommen, maar vanaf een schermbreedte van 40em wordt dit uitgebreid naar drie kolommen.

<img width="406" alt="image" src="https://github.com/user-attachments/assets/8b5228a7-51ca-43fb-865b-50461fa261b4" />

<img width="783" alt="Screenshot 2025-04-03 at 21 30 26" src="https://github.com/user-attachments/assets/b60b2bee-a6f4-4f06-9bd8-977fda473a97" />


</details>
