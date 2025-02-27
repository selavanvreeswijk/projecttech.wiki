## Fase 1: Oriënteren

### Gebruikersbelangen​

Vereisten en gebruikersbelangen die vanuit de opdracht zijn bepaald
- Matching website
- Account aanmaken en inloggen
- Selecteren, filteren en/of sorteren
- Voorkeuren en selecties worden gekoppeld aan profiel en opgeslagen

### Technische analyse​

Evaluatie van libraries, technische toepassingen, etc. in wiki​
Welke technieken maken het mogelijk om aan deze eisen te voldoen?
- API
- NodeJS
- Express
- MongoDB
- Git
- Github
- Visual studio code

## Fase 2: Conceptualiseren
ideeën voor ons concept:
- Zoeken naar de beste film voor jou
- Zoeken naar jouw ideale reisbestemming
- Zoeken naar goedkope, snelle, met dieetvoorkeuren recepten
- Zoeken naar nieuwe muziek die past bij jou
- Zoeken naar boeken
- Zoeken naar een kapper in amsterdam
- Zoeken naar een leuk restaurant in amsterdam
- Zoeken naar een leuk café in amsterdam
- Zoeken naar leuke studieplekken
- Zoeken naar de geschikte kamperplant voor jou

Doelgroep specificatie:
- Mensen die interesse hebben in planten, maar hier nog niet veel over weten
- Mensen die hun leefomgeving groener willen maken

### Job Stories 

We hebben allemaal vijf job stories bedacht voor ons concept: een matching website voor mensen die een nieuwe plant willen.

#### Sela 
1. **Wanneer ik** op zoek ben naar een nieuwe plant voor mijn kamer, **wil ik** de juiste plant kunnen vinden **zodat** die de juiste omstandigheden heeft. 
2. **Wanneer ik** een nieuwe plant voor mijn kamer heb, **wil ik** dat ik weet wanneer en hoe vaak ik die water moet geven **zodat** ik hem niet laat uitdrogen. 
3. **Wanneer ik** een nieuwe plant voor mijn kamer heb, **wil ik** weten hoe ik de plant moet verzorgen qua plantenvoeding, **zodat** hij niet plots over een jaar dood gaat.
4. **Wanneer ik** een nieuwe plant voor mijn kamer heb, **wil ik** weten hoeveel licht de plant nodig heeft **zodat** hij fotosynthese kan uitvoeren en in leven blijft. 
5. **Wanneer ik** een nieuwe plant heb, **wil ik** weten hoe ik vaak ik die moet verpotten, **zodat** hij in leven blijft. 

#### Luna Jay 
1. **Wanneer ik** graag een plant op mijn kamer wil, **wil ik** de juiste plant vinden voor mijn omstandigheden, **zodat ik** de plant in leven kan houden.
2. **Wanneer ik** een plant heb op mijn kamer, **wil ik** geholpen worden met de verzorging van de plant, **zodat ik** de plant niet dood laat gaan.
3.  **Wanneer ik** weet dat het tijd is om water te geven aan mijn plant, **wil ik** weten hoeveel water ik moet geven, **zodat ik** de plant niet te veel of te weinig water geef.
4. **Wanneer ik** niet weet welke plant ik moet kiezen, **wil ik** begeleid worden om de juiste plant te kiezen, **zodat ik** voor mijn omstandigheden de juiste plant kies.
5. **Wanneer ik** een plant heb gekozen, **wil ik** deze kunnen opslaan in mijn favorieten, **zodat ik** de plant makkelijk terug kan vinden.

#### Iris 
1. **Wanneer ik** niet weet welke plant bij mij past, **wil ik** een paar vragen kunnen beantwoorden, **zodat** de app mij een geschikte plant kan aanraden.
2. **Wanneer ik** milieubewust wil kiezen, **wil ik** kunnen zien welke planten duurzaam gekweekt zijn, **zodat ik** een bewuste keuze maak.
3. **Wanneer ik** een nieuwe plant heb, **wil ik** automatische herinneringen krijgen voor water en voeding, **zodat ik** hem goed verzorg.
4. **Wanneer ik** twijfel of een plant in mijn interieur past, **wil ik** een foto kunnen maken en de plant daarin zien, **zodat ik** een betere keuze kan maken.
5. **Wanneer ik** een plant zoek voor mijn slaapkamer, wil ik aanbevelingen op basis van licht en ruimte, **zodat ik** zeker weet dat hij daar goed groeit.



#### Camiel 
1. **Wanneer** ik op zoek ben naar een kamerplant die weinig onderhoud nodig heeft, **wil ik** kunnen filteren op planten die weinig water en schaduw nodig hebben, **zodat ik** een plant kan kiezen die past bij mijn drukke levensstijl.	
2. **Wanneer** ik een plant wil voor mijn badkamer waar weinig licht is, **wil ik** kunnen zoeken naar planten die goed leven in een vochtige omgeving, **zodat ik** een geschikte plant kan vinden zonder bang te zijn dat deze snel doodgaat.	
3. **Wanneer** ik een huisdier heb en een veilige plant wil, **wil ik** kunnen filteren op diervriendelijke planten, **zodat ik** een plant in huis kan halen zonder dat mijn huisdier risico loopt.
4. **Wanneer** ik geen ervaring heb met planten verzorgen, **wil ik** kunnen zoeken naar beginnersvriendelijke planten, **zodat ik** een plant kan kiezen die ik zonder moeite in leven houd.
5. **Wanneer** ik een mooie plant zoek die past bij mijn interieur, **wil ik** kunnen filteren op kleur en vorm van de bladeren, **zodat ik** een plant kan kiezen die bij mijn woonstijl past

#### Dit vinden we de vijf belangrijkste uit al onze job stories:
1. **Wanneer ik** niet weet welke plant bij mij past, **wil ik** een paar vragen kunnen beantwoorden, **zodat** de app mij een geschikte plant kan aanraden.
2. **Wanneer ik** een plant heb gekozen, **wil ik** deze kunnen opslaan in mijn favorieten, **zodat ik** de plant makkelijk terug kan vinden.
3. **Wanneer ik** een plant heb op mijn kamer, **wil ik** geholpen worden met de verzorging van de plant, **zodat ik** de plant niet dood laat gaan.
4. **Wanneer** ik op zoek ben naar een kamerplant die weinig onderhoud nodig heeft, **wil ik** kunnen filteren op planten die weinig water en schaduw nodig hebben, **zodat ik** een plant kan kiezen die past bij mijn drukke levensstijl.
5. **Wanneer ik** een nieuwe plant heb, **wil ik** weten hoe ik vaak ik die moet verpotten, **zodat** hij in leven blijft. 


### Requirements list
- Inloggen
- Account aanmaken
- Quiz maken over plant die het beste bij jou past
- Plant aan favorieten toevoegen, maar ook verwijderen
- Filteren:
- - Zonlicht
- - Normaal licht
- - Water geven
- - Makkelijk stekken
- - Speciale voeding
- - Niveau plantenexpert
- - Binnen of buiten
- - Grootte
- - Huisdiervriendelijk
- - Kindvriendelijk
- - Verpotten
- Detailpagina van planten:
- - Zelfde informatie als filteropties
- - Soort aarde
- - Hoe te verzorgen
- - Informatie over planten zoals afkomst, leuke weetjes, ...
- Resultaten pagina
- Favorieten pagina

### Wireframes 

![Favorieten wireframe](https://github.com/user-attachments/files/19012859/favorieten.pdf)

[favorieten.pdf](https://github.com/user-attachments/files/19012859/favorieten.pdf)
[quiz.pdf](https://github.com/user-attachments/files/19012888/quiz.pdf)
[filteren.pdf](https://github.com/user-attachments/files/19012891/filteren.pdf)
[resultaten.pdf](https://github.com/user-attachments/files/19012885/resultaten.pdf)
m/user-attachments/files/19012862/filteren.pdf)
[zoekbalk.pdf](https://github.com/user-attachments/files/19012875/zoekbalk.pdf)
m/user-attachments/files/19012870/resultaten.pdf)
