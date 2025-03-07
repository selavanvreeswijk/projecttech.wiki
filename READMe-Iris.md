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

Na met het team het concept voor onze app uitgewerkt te hebben, hebben wij op papier schetsen gemaakt van de wireframes. Op de homepagina kan de gebruiker ervoor kiezen een quiz te maken door op knop in het midden van het scherm te klikken. Na het maken van deze quiz komen hier persoonlijke resultaten uit voor de plant die het beste bij de gebruiker past. De resultaten die hier uit komen, komen op de resultaten pagina, waarbij elke plant individueel bekeken kan worden en bovendien kan worden toegevoegd aan de favorieten pagina. 

![home](https://github.com/user-attachments/assets/cb48509b-09e9-441e-a071-31f6cb6555d8)
![quiz](https://github.com/user-attachments/assets/a8638eb9-1926-4d80-bd97-8eb8494c6a57)
![resultaten](https://github.com/user-attachments/assets/d82cb004-2f3e-4a87-9fd7-ed26ff03eaad)
![filteren](https://github.com/user-attachments/assets/1a58b5bd-3c18-4509-abb3-6e574a6fd3aa)
![favorieten](https://github.com/user-attachments/assets/9d70c351-5e8f-42c6-843b-04033c17eba1)

# Fase 2: Evalueren

Op ons concept ontvingen wij erg positieve reacties, na het vertonen van onze wireframes ontstonden er echter wat onduidelijkheden. Zowel Berry als groep 2 waarmee wij deze week onze feedback sessie hadden mistten annotaties bij de wireframes. Daarnaast konden wij ons concept mondelings goed uitleggen echter was de samenhang in de schermen erg onduidelijk. Daarbij stond linksboven bij onze detail-pagina 'home' dit zorgde voor verwarring over de functie van die pagina. 

Voor volgende week gaan wij onze wireframes digitaliseren in Figma, dat zorgt direct voor een visueel strakker overzicht. Hierbij gaan wij beter nadenken over de indeling van de pagina zodat dit niet voor onduidelijkheden zorgt, wij gaan annotaties toevoegen en de wireframes gaan wij verwerken in een wire-flow, zodat de samenhang duidelijk wordt.

</details>
<details>
<summary>Week 4</summary>
# Fase 1: oriënteren

### Technische analyse
Ik ben mij gaan verdiepen in het zoeken van een goede API voor onze planten match. Bij het kiezen van een geschikte API voor onze applicatie is het belangrijk om te kijken welke functionaliteiten en filteropties we nodig hebben. Voor onze app is het essentieel dat de API foto's van diverse planten bevat, hierbij over een korte uitleg van de plant beschikt en bepaalde kenmerken over de planten kent, zodat wij deze kunnen implementeren in ons filtreersysteem. De volgende filtreer opties hebben wij gezamenlijk met het team bedacht doormiddel van een requirement list: 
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

# Fase 2: Conceptualiseren

# Fase 2: Prototypen

### Wireframes 

Aan de hand van de feedback van vorige week hebben Luna-Jay en ik een begin gemaakt voor de wireframes in Figma. Hierbij hebben wij gelet op het gebruik van genoeg witruimtes, margins en consistentie. Het is belangrijk dat alle margins en paddings ruim benut worden en consistent worden doorgevoerd op elke pagina en dus ook telkens even groot zijn.
Daarnaast willen wij rekening houden met verschillende voorkeuren van gebruikers. Dit is te zien in ons wireframe voor de resultaten- en favorieten pagina. Wij geven de gebruiker hier de optie om alle favorieten onder elkaar te bekijken, waardoor de afbeeldingen bijna de hele breedte van het scherm innemen. Voor mensen die een sneller overzicht willen is er de optie om twee planten per breedte van het scherm te bekijken, dit kan handig zijn als je snel door het overzicht heen wil. Daarnaast is er voor beide opties de mogelijkheid om de plant direct aan de favorieten pagina toe te voegen en door op de afbeelding van de plant te klikken te navigeren naar de detailpagina van de plant, waar meer eigenschappen en informatie over de plant te vinden is.

Bij het maken van de quiz hebben wij boven het antwoordveld een progress bar geïmplementeerd om zo visueel zichtbaar te maken hoe ver in het proces zij zich bevinden. Het is voor gebruikers namelijk vervelend om mee te delen aan een quiz die veel langer duurt dan van te voren gedacht te hebben. 

Hieronder zijn de wireframes die wij hebben gemaakt te vinden, Luna-Jay heeft hier later een complete wire-flow van gemaakt met annotaties voor een duidelijk overzicht van de samenhang van de schermen. Deze zijn ook te vinden in de algemene productbiografie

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




# Fase 2: Evalueren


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