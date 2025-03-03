## To do
- [x] Concept bedenken
- [x] Feedback verwerken 28/02
- [ ] Fase 1: Technische analyse
- [ ] Fase 2: Storyboard
- [ ] Fase 2: Wireframes
- [x] Kwalitatieve en kwantitatieve methoden voor de gebruikersbelangen
- [ ] Fase 2: Stijlgids 
- [ ] Fase 2: Moscow methode na requirements list 
- [ ] Codeer afspraken maken en verwerken
- [ ] Github pull request afspraken maken en verwerken
- [ ] Fase 1: Interviews 
- [x] Fase 1: Persona maken 
- [ ] Fase 1: Concurrentie analyse 

<details>
<summary>Fase 1: Oriënteren</summary>

# Fase 1: Oriënteren
## Gebruikersbelangen​
_Diepgaand en uitgebreid onderzoek inclusief kwalitatieve en kwantitatieve methoden, gedetailleerd rapport met alle wensen en behoeften van de gebruikers._

### Vereisten
- Matching website
- Account aanmaken en inloggen
- Selecteren, filteren en/of sorteren
- Voorkeuren en selecties worden gekoppeld aan profiel en opgeslagen

### Ideeën voor ons concept
- Zoeken naar de beste film voor jou
- Zoeken naar jouw ideale reisbestemming
- Zoeken naar goedkope, snelle, met dieet voorkeuren recepten
- Zoeken naar nieuwe muziek die past bij jou
- Zoeken naar boeken
- Zoeken naar een kapper in Amsterdam
- Zoeken naar een leuk restaurant in Amsterdam
- Zoeken naar een leuk café in Amsterdam
- Zoeken naar leuke studieplekken
- Zoeken naar de geschikte kamerplant

Allereerst wilden we een app ontwerpen dat een soort Tinder voor muziek was. Je kon swipen en matchen om nieuwe nummers te vinden en je muzieksmaak te verbreden. Als feedback kregen we te horen dat dit idee niet origineel genoeg is, omdat Spotify soortgelijke functies heeft. We hebben hierna geprobeerd ons idee uit te breiden en origineler te maken maar dat is niet gelukt. Daarom zijn we uiteindelijk over een ander onderwerp gaan brainstormen. 

### Doelgroep specificatie
Onze app richt zich op mensen met een interesse in planten, maar die nog weinig kennis hebben over verzorging, soorten en eigenschappen. Dit zijn zowel beginners die net hun eerste plant willen aanschaffen als mensen die graag meer willen leren over hoe ze hun planten gezond en mooi kunnen houden.

Daarnaast richten we ons op iedereen die zijn leefomgeving groener wil maken, of dat nu in een appartement, huis of tuin is. Of het gaat om esthetiek, duurzaamheid of een gezondere leefomgeving – onze app biedt een eenvoudige en toegankelijke manier om de juiste planten te kiezen en te verzorgen.

#### Interviews

##### Interview 1 - Maria
##### Heb je momenteel planten in huis? Zo ja, welke?
_"Ja, ik heb een paar kamerplanten, zoals een Monstera, een Pilea en een paar vetplanten. Ik heb ook een kruidenplantje in de keuken."_

##### Hoe heb je je planten uitgekozen?
"Eerlijk gezegd vooral op basis van uiterlijk. Ik vond ze mooi en had geen idee hoeveel onderhoud ze nodig hadden. Achteraf bleek dat sommige meer verzorging nodig hebben dan ik had verwacht."


#### User Persona
![(Inglés)](https://github.com/user-attachments/assets/857c5f7a-8cab-4155-8e43-8dbb7425818b)
Dit is Simone. Simone is onze ideale gebruiker. Zij heeft nog weinig kennis van planten en is op zoek naar een manier om haar leefomgeving groener te maken. 

## Concurrentie analyse
Er zijn apps en webshops die een soortgelijk concept hebben. 

### Helix Sleep
![Screenshot 2025-03-03 at 15 22 04](https://github.com/user-attachments/assets/66cd5669-4a79-4e48-953a-961e76e9954e)
![Screenshot 2025-03-03 at 15 21 43](https://github.com/user-attachments/assets/2a363acc-8d1d-411c-b3b9-1a97fb2887db)

Helix Sleep is een website voor matrassen. Om het optimale matras te vinden, kun je hier een quiz uitvoeren die je helpt met het vinden van het geschikte matras voor jou. Dit quiz-element willen wij ook implementeren in ons ontwerp.

Bron: [Helix Sleep](https://helixsleep.com/).

### Planta
![Screenshot 2025-03-03 at 15 16 19 1](https://github.com/user-attachments/assets/49b4c2fa-91e0-4baf-a2fa-2d096f4e77b0)

Planta is een app waarin gebruikers advies kunnen krijgen, het licht kunnen meten in de ruimte waar ze de plant willen. Voornamelijke en app om je planten in leven te houden. De looks van Planta lijken erg op de stijl die wij ook in ons eigen ontwerp willen gaan meenemen, alleen met andere functies. 

Bron: [planta](https://getplanta.com/).

## Technische analyse​
_Voert een uitgebreide technische analyse uit, evalueert verschillende opties kritisch en doet aanbevelingen voor optimale toepassing in het ontwerp._

_Wat we al hadden:_
- Mogelijke API's die we kunnen gebruiken
  - Trefle API (voor een breed aanbod en filteropties)
  - Plant.id API (voor AI ondersteuning met foto's)
  - Perenual Plant API (voor gedetailleerde verzorgingsinformatie)

- NodeJS
- Express
- MongoDB
- Git
- Github
- Visual studio code

</details>

<details>
<summary>Fase 2: Conceptualiseren</summary>

# Fase 2: Conceptualiseren
## Conceptontwikkeling
Ons concept is het volgende: een app voor gebruikers waarbij ze door middel van een zoekbalk, filteropties en een quiz de juiste kamerplant kunnen vinden. Hierbij rekening houdend met filteropties als licht, water geven, kosten, verpotten en andere vereisten voor het onderhouden van een plant. 

### Job Stories
We hebben allemaal vijf job stories bedacht voor ons concept: een matching website voor mensen die een nieuwe plant willen. Uit die job stories hebben we de vijf belangrijkste gehaald:
1. **Wanneer ik** niet weet welke plant bij mij past, **wil ik** een paar vragen kunnen beantwoorden, **zodat** de app mij een geschikte plant kan aanraden.
2. **Wanneer ik** een plant heb gekozen, **wil ik** deze kunnen opslaan in mijn favorieten, **zodat ik** de plant makkelijk terug kan vinden.
3. **Wanneer ik** een plant heb op mijn kamer, **wil ik** geholpen worden met de verzorging van de plant, **zodat ik** de plant niet dood laat gaan.
4. **Wanneer** ik op zoek ben naar een kamerplant die weinig onderhoud nodig heeft, **wil ik** kunnen filteren op planten die weinig water en schaduw nodig hebben, **zodat ik** een plant kan kiezen die past bij mijn drukke levensstijl.
5. **Wanneer ik** een nieuwe plant heb, **wil ik** weten hoe ik vaak ik die moet verpotten, **zodat** hij in leven blijft. 

### Requirements list
Aan de hand van de job stories hebben we een requirements list opgesteld:
- Inloggen
- Account aanmaken
- Quiz maken over plant die het beste bij jou past
- Plant aan favorieten toevoegen, maar ook verwijderen
- Filteren:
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
- Detailpagina van planten:
  - Zelfde informatie als filteropties
  - Soort aarde
  - Hoe te verzorgen
  - Informatie over planten zoals afkomst, leuke weetjes, ...
- Resultaten pagina
- Favorieten pagina

Gebruikte bronnen: [beginners vriendelijke mogelijkheden](https://medium.com/@nagarjunareddy1318/if-youre-new-to-plant-care-keeping-things-simple-is-the-key-to-success-de56a875b779), [nieuwe planten ouder
](https://lindseyruns.medium.com/5-things-ive-learned-about-plant-care-as-a-new-plant-mom-f22c4f34dc1b).

## Visuele communicatie
### Eerste schetsen
![home](https://github.com/user-attachments/assets/cb48509b-09e9-441e-a071-31f6cb6555d8)
![quiz](https://github.com/user-attachments/assets/a8638eb9-1926-4d80-bd97-8eb8494c6a57)
![resultaten](https://github.com/user-attachments/assets/d82cb004-2f3e-4a87-9fd7-ed26ff03eaad)
![filteren](https://github.com/user-attachments/assets/1a58b5bd-3c18-4509-abb3-6e574a6fd3aa)
![favorieten](https://github.com/user-attachments/assets/9d70c351-5e8f-42c6-843b-04033c17eba1)

In deze eerste schetsen zijn de volgende vijf pagina's te zien: een homepagina, een quiz-pagina, een resultatenpagina, een favorietenpagina en een detailpagina. 

De flow tussen de schermen gaat als volgt: de gebruiker is op de homepagina, kiest ervoor om op de knop naar de quiz-pagina te klikken en wordt vervolgens naar de quiz pagina begeleid. Daar maakt hij de quiz, waaruit bepaalde resultaten komen. Elk individueel resultaat is vervolgens toe te voegen aan een favorietenlijst en ook als individu te bekijken in een detailpagina. Op die detailpagina staat linksboven home maar daar had beter detailpagina kunnen staan. 

### Beargumentatie schermformaat
Ons team heeft unaniem besloten om de app te ontwerpen voor mobiele telefoons. Dit sluit het beste aan bij de context en het gebruiksgemak van onze applicatie. Gebruikers willen snel een quiz doen om te ontdekken welke plant bij hen past of eenvoudig de details van een specifieke plant opzoeken. Door te starten met een ontwerp voor kleinere schermen, behouden we bovendien de flexibiliteit om de app in de toekomst responsief uit te breiden naar iPads of desktops.

### Storyboard
Nog maken

### Interactieontwerp 
Nog maken (denk iets van een wireflow ofz?)

### Wireframes 
Nog maken

## Stijlgids
_Ontwikkelt een stijlgids/stijlblad die richtlijnen biedt voor consistent gebruik van visuele elementen om een uniforme visuele identiteit te waarborgen (typografie, kleuren, logo’s, etc)._

### Interactie ontwerp
_Ontwerpt interactieve elementen die de gebruiksvriendelijkheid en toegankelijkheid van het ontwerp waarborgen_

### Conceptontwikkeling
_Ontwikkelt conceptuele oplossingen voor een ontwerpprobleem_

</details>

<details>

<summary>Feedback sessie 28/02</summary>

# Feedback sessie 28/02

Over het algemeen hebben we positieve feedback ontvangen. Er zijn een paar dingen waar we aan mogen werken:
- Bij de validatie moeten we gestructureerd laten zien hoe we dit willen doen. Staat in de rubric. Toelichten voor gebruikers onderzoeken. Beter onderbouwen
- De wireframes moeten duidelijker en geannoteerd
- De tweede homepagina moet anders genoemd worden/ was onduidelijk 
- Op de homepagina moet ook nog een knop voor de quiz
- De job stories moeten in onze eigen wiki en niet in de algemene

</details>

<details>
<summary>Onze afspraken</summary>

# Onze team afspraken 

## Coderen

## GitHub

</details>

<details>
<summary>Fase 3: Prototyping</summary>

# Fase 3: Prototyping

_## Prototypeontwikkeling_
_Ontwikkelt functionele en gebruiksvriendelijke prototypes die het concept volledig demonstreren_

_## Documentatie_
_Schrijft gedetailleerde documentatie van het prototype, inclusief specificaties en richtlijnen voor verdere ontwikkeling_

</details>

<details>
<summary>Fase 4: Evalueren</summary>

# Fase 4: Evalueren

_## Productfeedback_
_Verzamelt feedback over het prototype door het opzetten en uitvoeren van gebruikerstests en evaluaties met belanghebbenden te organiseren_

</details>
