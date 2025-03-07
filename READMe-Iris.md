<details>
<summary>Week 3</summary>

## Fase 1: oriënteren


## Fase 2: Conceptualiseren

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

# Fase 4: Evalueren

Ons concept werd erg positief ontvangen, maar na het presenteren van onze wireframes kwamen enkele onduidelijkheden naar voren. Zowel Berry als groep 2, met wie we deze week een feedbacksessie hadden, gaven aan dat de wireframes annotaties misten. Hoewel we ons concept mondeling goed konden toelichten, was de samenhang tussen de schermen niet direct duidelijk. Daarnaast stond op de detailpagina linksboven het label 'Home', wat voor verwarring zorgde over de functie van die pagina.

Voor de volgende week gaan we onze wireframes digitaliseren in Figma, wat direct zorgt voor een strakker en overzichtelijker ontwerp. We zullen de paginaverdeling verder aanscherpen om onduidelijkheden te voorkomen, annotaties toevoegen en de wireframes verwerken in een wireflow, zodat de samenhang beter inzichtelijk wordt.

</details>
<details>
<summary>Week 4</summary>

## Fase 1: oriënteren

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

## Fase 2: Conceptualiseren

### Stijlblad
De visuele identiteit van een app is erg belangrijk en bepaald erg de uitstraling van jouw app en bedrijf. Deze taak heb ik met liefde op mij genomen gezien dit iets is wat ik graag doe. 

#### Fonts
Ik ben begonnen met het uitzoeken van een font. Met de groep hadden wij eerder al unaniem gekozen voor een sans-serif font te gaan, hierdoor creëren wij een rustigere uitstraling. Bovendien vind ik serif fonts een luxe uitstraling geven en passen bij iets als een boutique hotel of cocktailbar, echter is de plantmatch er voor educatieve doeleinden en is een sans-serif dus gepaster.

Mijn eerste combinatie aan fonts was "Hiragino Kaku Gothic" voor de titels en kopjes en "Questrial" voor de paragrafen tekst

Dit in principe een mooie combinatie, echter is het "Questrial" font alleen beschikbaar in _regular_. Gezien wij hier wel flexibel in willen zijn en de mogelijkheid willen hebben om ons font aan te kunnen passen naar bijvoorbeeld _italic_ of **bold** ben ik gaan zoeken naar een ander font. 

Zo ben ik gekomen op Josefin Sans, dit font heeft namelijk meer opties. De combinatie met "Hiragino Kaku Gothic" vond ik net niet mooi en wat onrustigs uitstralen. Ik ben hierom gaan experimenteren met Josefin Sans en heb deze ook toegepast voor de titels in capslock. In eerste instantie klinkt het erg schreeuwerig om titels en kopjes in capslock te schrijven, echter creëer je hierdoor juist rust gezien het maar een klein stuk tekst is en dit op deze manier wordt uitgesneden als rechthoek. Daarnaast is dit "Josefin Sans" een stuk minder bold, hierdoor zier het ontwerp er direct een stuk luchtiger uit.

Ik dacht eruit te zijn gekomen, echter had ik alleen de font namen onder elkaar geplaatst, zoals te zien is in de afbeelding hierboven. Na hier een paragraaf tekst van te hebben gemaakt, werd ik een stuk minder enthousiast. Het font bevat veel zowel veel scherpe hoeken, als ronde afwerkingen. Deze tegenstelling geeft het een onrustige uitstraling.

Het idee van één font gebruiken waarbij de titels in capslock geschreven zijn ben ik nog steeds voor. Ik ben hierom opzoek gegaan naar een nieuw font. Hierbij heb ik vier fonts met elkaar vergeleken: "Krub", "Kumbh Sans", "Livvic" en "Lao Sangam MN". Deze fonts zijn allemaal sans-serif, zijn duidelijk te lezen en hebben een rustige uitstraling. Uiteindelijk heb ik gekozen voor "Lao Sangam MN". De spacing tussen de letters is hier een fractie groter, wat voor meer lucht tussen de letters zorgt en dus voor meer rust. De Font-Weight is ook wat dunner, wat ik een mooie uitstraling vind geven. Deze was wederom niet flexibel toepasbaar in _italic_ of **bold**

Ik ben gaan zoeken naar een font dat over deze zelfde eigenschappen beschikt. Het font Montserrat is uiteindelijk de winnaar. Het font-weight is aan te passen, het geeft een rustige uitstraling en de kerning is net wat groter dan bij de meeste fonts, wat zorgt voor meer ruimte en dus rust.



## Fase 3: Prototypen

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




## Fase 4: Evalueren


</details>
<details>
<summary>Week 5</summary>
</details>
<details>
<summary>Week 6</summary>
</details>
<details>
<summary>Week 7</summary>
</details>
<details>
<summary>Week 8</summary>
</details>
<details>
<summary>Week 9</summary>
</details>