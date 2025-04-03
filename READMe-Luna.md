# Week 3

In week 3 heb ik me vooral gericht op het begrijpen van de nieuwe stof die ons in de afgelopen weken is geleerd. Ik begreep het namelijk wel, maar er zat nog geen samenhang tussen in mijn hoofd, nu wel! Dit heb ik allemaal genoteerd in Notion en zo kan ik vlot aan de backend beginnen van onze website. 

Daarnaast heb ik met mijn groepje het idee bedacht van onze website. Eerst wilde wij graag iets met muziek doen en daarbij de Spotify API gebruiken. Echter was het erg lastig om een _nieuw_ idee te bedenken dat niet al in Spotify zat. Ons eerste idee was een soort _Tinder_ te maken voor nieuwe Spotify liedjes, alleen is het ontdekken van nieuwe muziek al een functie binnen Spotify.
Na wat brainstormen kwamen wij op het idee van een plantenapp voor mensen die nog niets/weinig weten over planten, zo kun je worden gematcht met de beste plant voor jouw omstandigheden! Gelijk hadden we ook een paar API's gevonden die handig konden zijn voor dit idee.

### Job stories
Voor ons idee hebben we ieder 5 job stories bedacht:

1. **Wanneer ik** ik graag een plant op mijn kamer wil, **wil ik** de juiste plant vinden voor mijn omstandigheden, **zodat ik** de plant in leven kan houden.
2. **Wanneer ik** een plant heb op mijn kamer, **wil ik** geholpen worden met de verzorging van de plant, **zodat ik** de plant niet dood laat gaan.
3.  **Wanneer ik** weet dat het tijd is om water te geven aan mijn plant, **wil ik** weten hoeveel water ik moet geven, **zodat ik** de plant niet te veel of te weinig water geef.
4. **Wanneer ik** niet weet welke plant ik moet kiezen, **wil ik** begeleid worden om de juiste plant te kiezen, **zodat ik** voor mijn omstandigheden de juiste plant kies.
5. **Wanneer ik** een plant heb gekozen die ik heb, **wil ik** deze kunnen opslaan op de app, **zodat ik** de plant makkelijk terug kan vinden.

Hiervan hebben we de beste 5 uitgekozen.

# Week 4

### API
Samen met Iris heb ik de API's die we hadden verder onderzocht, ook of deze überhaupt gebruikt konden worden. Daarnaast heb ik ook nog een nieuwe gevonden, Houseplants door RapidAPI alleen moet hiervoor worden betaald als we deze willen gebruiken. 

### Wireframes
Verder heb ik samen met Iris lo-fi wireframes gemaakt in Figma en vervolgens heb ik hiervan een wireflow gemaakt in Miro. Hier kwam ik er wel achter dat we een aantal elementen misten in de wireframes (zoals naar de favorieten pagina gaan en een pagina om in te loggen) en deze heb ik toegevoegd. Het was nog best wel puzzelen om de wireframes zo neer te zetten, dat de wireflow goed verliep. De wireflow en wireframes zijn te zien in de productbiografie.

### Javascript
Als laatste heb ik samen met mijn groepje de regels van Javascript bedacht en verder gepraat over de regels van html, css en Github. Ook heb ik bekeken hoe we het beste kunnen starten in Github. De regels voor Javascript die ik had opgezet zijn te zien in de productbiografie. Ik heb deze gevonden door naar regels te kijken bij andere projecten.

# Week 5
### API
In week 5 ben ik geheel bezig geweest met API's. Daarbij heb ik eerst de Perenual API werkende gemaakt. Dit ging best wel makkelijk, alleen moesten Camiel en ik een manier vinden om ook de foto's te laten zien op de website. De fout die we toen hadden gemaakt was de API te fetchen in de server.js, we wilden namelijk kijken hoe de foto's eruit zagen en hadden daarom een HTML pagina gebruikt. Na de API te 'fetchen' in een script.js en werkte het! 

<img width="788" alt="fotohtml" src="https://github.com/user-attachments/assets/cefffe90-342e-4002-bff6-dc7743a4954f" />


Ik kwam er echter achter dat deze API voor niet alleen huisplanten was, maar alle planten. Daarbij zouden we ook nog 50 dollar per maand moeten betalen als we alle planten in de database zouden
willen gebruiken (en de foto's waren van heel slechte kwaliteit). Dus hebben we besloten een andere API te gebruiken. 

<img width="459" alt="lelijke bomen" src="https://github.com/user-attachments/assets/17fe4aa0-5866-4901-be26-f1f7a3758ac3" />

De foto's van de Perenual API.

Gelukkig was ik vorige week een bruikbare API tegengekomen op Reddit die alleen over huisplanten gaat en precies de informatie heeft die we nodig hebben, én hij kost maar 3 dollar per maand. Helaas hebben we een creditcard nodig om deze API te gebruiken en deze hadden we niet bij de hand. Dus heb ik voor de rest de voorbereidingen voor de API gedaan.


### Github team
Verder hebben we ook uitgevogeld hoe Github in een team precies werkt. We begonnen met in teamverband werken via Github Desktop, maar nadat we erachter kwamen (en te horen kregen) dat dit niet de beste manier was om ermee te werken, hebben we het via VSCode gedaan. Dat was nog een heel gepuzzel, omdat ik niet meteen begreep hoe ik op mijn VSCode kon laten verbinden met Github, maar het is uiteindelijk wel gelukt! Daarnaast zijn we bezig geweest met de branches en regels aanmaken voor pull requests en merging. Zo hebben we afgesproken dat, als je een pull request aanmaakt, je hem zelf niet mag accepteren. Iemand anders moet dat altijd doen.

# Week 6
### API
Deze week stond weer in het teken van API! Maandag konden we eindelijk een abonnement afsluiten bij de Houseplants API van RapidAPI en konden we echt aan de slag. Op RapidAPI waren verschillende manieren te zien hoe je de API kon fetchen. Deze waren verdeeld in een aantal categorieën:

<img width="251" alt="Screenshot 2025-03-24 at 20 10 04" src="https://github.com/user-attachments/assets/29ded006-5d29-41df-8109-69633aecfcc2" />

Hier kwam uit dat we voor nu 'GetAll' en 'GetById' nodig hadden; 'GetAll' voor de resultaten pagina, en 'GetById' voor de detailpagina. Echter, we hadden niet het juiste abonnement van de API om 'GetAll' te mogen gebruiken, alleen 'GetAllLite'. Daar heb ik dus als eerste wat testen mee gedaan om te kijken welke functionaliteiten we daar allemaal bij hadden. Dit was het verschil tussen 'GetAll' en 'GetAllLite':

![getallvsgetalllite](https://github.com/user-attachments/assets/532acb10-dd6d-49ac-a4a4-d384dd19bdc7)

Je kunt zien dat 'GetAll' echt de benodigde informatie heeft om het idee van onze website te laten werken. We moesten dus ons abonnement verhogen. Het hele groepje stemde hier gelukkig mee in.

Het volgende dat ik had gedaan was ervoor zorgen dat de informatie uit de API te zien was op alle EJS pagina's. Dit heb ik gedaan door de _const_ die nodig waren van de API (de key, url en options) buiten elke functie te zetten zodat je het niet elke keer opnieuw neer hoeft te zetten:
<img width="526" alt="url buiten function api" src="https://github.com/user-attachments/assets/bc6a6db7-5fa5-41f3-bede-f6e5a50ca6a6" />

Binnen een functie hoefde je dan alleen maar de API te fetchen en het naar een JSON te laten antwoorden:

<img width="686" alt="Screenshot 2025-03-24 at 20 14 42" src="https://github.com/user-attachments/assets/d69eb058-78ff-4d4c-aa6e-69182a6ab522" />

Zo heb ik dat bij elke EJS pagina gedaan.

### CommonJS
Tussendoor heb ik ook nog de fout gekregen dat, zonder dat in mijn package.json stond, mijn javascript werd gelezen als ES Modules en niet als CommonJS. Het bleek uiteindelijk dat ik in mijn package.json _"type": "commonjs"_ moest schrijven, maar daar kwam ik pas achter na het aan Danny en Berry te vragen. Eerst was ik van plan wel ES Modules te gebruiken, aangezien ik had gevonden op internet dat dat een nieuwere versie is. Alleen hoorde ik dus later van Berry en Danny dat veel packages nog niet met ES Modules werken, dus toen zijn we toch terug gegaan naar CommonJS.

### Performance
De site laadde nogal langzaam en ik dacht dat het aan de API lag, dus besloot ik alleen de sleutels in te laden die we nodig hadden voor de pagina. Samen met mijn groepje heb ik besloten welke we op de website wilden laten zien (dit is te zien bij het volgende kopje). De gekozen sleutels heb ik bij de asynchrone functie van de detailpagina in een const neergezet en anders genoemd, zodat het makkelijker was om aan te roepen.

<img width="360" alt="Screenshot 2025-03-24 at 13 46 49" src="https://github.com/user-attachments/assets/f1bd6848-122b-4621-a247-71fea34830f7" />

### Google Docs 
Als eerste heb ik opgeschreven welke informatie er allemaal te vinden is in de API, daarvan is er een selectie gemaakt welke we precies nodig hebben bij de detail. Zo kon ik alleen die in laten laden op de pagina, daarbij hoopte ik dat de website sneller zou laden (ook te lezen in het kopje hiervoor).
<img width="457" alt="opgeschregven categorieen" src="https://github.com/user-attachments/assets/fcfd0d5c-b1ed-42b7-abb7-cd7e0e1f548b" />

Daarnaast heb ik voor mijn groepsgenootjes neergezet hoe je de API in de detailpagina aan moet roepen in een Google docs:
<img width="623" alt="Screenshot 2025-03-24 at 13 46 43" src="https://github.com/user-attachments/assets/de9f8f5c-a502-4674-9bc5-710cd5470625" />


VRAGEN voor feedback:

**Moet er een 'description' bij de planten?**

Nee, want is zonde van de tijd om dat nog zelf erbij te schrijven.


**Moeten het alle planten zijn of bijv. de 100 meest voorkomende?**

Rond de 255 zijn niet zo veel, ik zou het gewoon zo laten.

# Week 7
### API map
Deze week heb ik weer de performance geprobeerd te verbeteren door als eerst per EJS pagina de benodigde sleutels te  registreren. Zo was bij de resultatenpagina alleen de naam, foto en het id van de plant nodig. Dit had ik zo in de code neergezet:

<img width="625" alt="array per ejs pagina api" src="https://github.com/user-attachments/assets/68ca4865-e7e2-4337-bdf2-14235780f4c7" />

Ik had een nieuwe constante aangemaakt met de _map+ functie van de _plants constante_, daarbij had ik dan dus alleen de drie sleutels nodig die ik op de resultatenpagina wilde laten zien. Deze constante moest ik ook meegeven bij het renderen van de pagina.

### Prefetchen
Berry vertelde mij bij een feedbackgesprek dat de API eigenlijk alleen maar tekst geeft, dus de website niet langzaam kan zijn doordat er te veel tekst wordt 'gefetched'. Hierdoor ging ik 'op onderzoek uit' waardoor de site wel langzaam was. Aan de hand van de console.time() Method kon ik erachter komen waardoor de website lang moest laden als hij naar een nieuwe pagina ging. Na op veel verschillende plekken checken waar het kon gebeuren kwam ik erachter dat het fetchen API zelf gewoon heel lang duurde, soms wel 4 seconden. Aangezien we dit niet konden oplossen met de website heb ik ervoor gekozen alle informatie van de API te 'prefetchen'.
Alle informatie van de planten wordt zodra de website wordt geladen gefetched zodat de gebruiker niet op elke pagina hoeft te wachten:

<img width="699" alt="prefetchen" src="https://github.com/user-attachments/assets/a9e8d8ee-91a9-49de-969c-9a7c5ef6a292" />

Dit was alleen niet mogelijk voor de detailpagina omdat we daarbij een aparte URL van de API gingen gebruiken, dus hebben we gekozen om een animatie te gebruiken bij het laden van de pagina. Dit heeft Sela gedaan.

### Add to favorites functie
We wilden het ook mogelijk maken om planten toe te voegen aan favorieten, dit moest ook opgeslagen worden per gebruiker. Hiervoor moest een nieuwe 'sleutel' worden toegevoegd aan de users in de mongoDB collection. Dit was uiteindelijk relatief simpel te doen; er moest zowat één extra woord toegevoegd worden aan de code:

<img width="713" alt="favplant toegevoegd code" src="https://github.com/user-attachments/assets/a3af4b3e-6c6f-4192-b9ce-767d9190a5ae" />

Vervolgens moest er een POST route worden toegevoegd in de backend om ook echt de desbetreffende plant toe te voegen aan de gebruiker in mongoDB. 
Als eerste moet er worden gecheckt of de gebruiker wel echt ingelogd is. Als dit het geval is wordt de user en diens Id opgehaald en opgeslagen in een constante. Als het plantId (te halen uit de 'body' in het EJS bestand) al tussen de _favplant_ array staat, wordt deze eruit gehaald ($pull). Als dit niet het geval is, wordt de plantId toegevoegd:

<img width="767" alt="addtofav code" src="https://github.com/user-attachments/assets/06955083-38dd-4fe5-8497-d219810bf4d9" />

Vervolgens heb ik een functie toegevoegd aan het EJS dat, zodra het hartje wordt aangeklikt, de POST route wordt geactiveerd en dus de bijbehorende plant aan favorieten wordt toegevoegd. De HTML staat verbonden met deze functie via een 'onclick'.

<img width="744" alt="addtofav in ejs" src="https://github.com/user-attachments/assets/5f6b4e1e-f786-4234-b4c4-931949436930" />
Iris heeft daarbij ervoor gezorgd dat het hartje groen wordt zodra deze wordt aangeklikt.

Na testen was te zien dat het werkte! De favorieten worden aan MongoDB toegevoegd:

<img width="722" alt="fav is teoegevoegd aan mongodb" src="https://github.com/user-attachments/assets/174c7565-799e-40f5-8b07-c9ed31884d5b" />

Nu moest er alleen nog code komen om deze favorieten te laten zien op de favorietenpagina. In de server.js heb ik een GET functie aangemaakt als je op de favorietenpagina komt. Als eerste checkt hij weer of de gebruiker is ingelogd. Dan zoekt hij deze gebruiker op in MongoDB en zoekt hij alle PlantId's, die hij dan stopt in een favoriteplants constante:

<img width="652" alt="backend fav pagina" src="https://github.com/user-attachments/assets/c5650a20-0396-440c-8618-225ea9088702" />


Ik heb er daarnaast ook voor gezorgd dat MongoDB op UserId zoekt in plaats van username. Dat heb ik gekozen omdat dat veiliger is, maar ook sneller. Er is namelijk kans dat twee users dezelfde username hebben, maar dan hebben ze gegarandeerd niet hetzelfde Id.

# Week 8
### URL veranderd
Deze week heb ik als allereerst ervoor gezorgd dat de /dashboard is veranderd naar /profile. Hier hebben we voor gekozen omdat _profile_ vaker wordt gebruikt dan _dashboard_ met de functionaliteiten die wij gebruiken zoals wachtwoord veranderen, uitloggen, eigen resultaten zien, etc. Een dashboard wordt vaker gebruikt om handelingen te doen die met de website te maken hebben. 

### Zoekfunctie
Iris had nogal wat gepuzzel met de zoekfunctie via List.js en had mij om hulp gevraagd. De berg code die ze had geschreven begreep ik niet helemaal, dus besloot ik eerst naar de basis te gaan. Ik ging kijken naar de uitleg op DLO en naar de code op de website van List.js zelf. Vervolgens zette ik die code op onze pagina (en dan Iris haar code tussen '//'), en dat werkte gelukkig al. Wel jammer voor Iris dat al haar code geschrapt kon worden.

<img width="513" alt="zoekfunctie" src="https://github.com/user-attachments/assets/21b404ee-fb5a-4aec-8c75-270362ab56ad" />

### Errors
Ik heb er ook voor gezorgd dat errors te zien zijn tijdens het inloggen, registreren en het veranderen van je wachtwoord. Dit moest ik doen door de backend code die Camiel had geschreven aan te passen naar dat er _succes: true_ of _success: false_ staat. Vervolgens moest ik bij elk van de drie routes deze fetchen in de functie op de EJS pagina zelf. Vervolgens heb ik van de error elementen binnen de forms (die Sela had gemaakt) constantes aangemaakt en deze laten zien zodra de backend _success: false_ doorgaf.

Javascript op de EJS pagina's

![errors](https://github.com/user-attachments/assets/ca1e62dd-b458-49c4-8a25-f8a50da996c3)

Javascript op de server.js (voorbeelden, bijna helemaal gemaakt door Camiel):

<img width="586" alt="Screenshot 2025-04-03 at 22 11 30" src="https://github.com/user-attachments/assets/a96fd37c-50dd-4d75-bbf2-fc0f46c0e544" />
<img width="760" alt="Screenshot 2025-04-03 at 22 11 37" src="https://github.com/user-attachments/assets/762388d4-4b69-43d9-8c18-2a60ae15145e" />

### Related plants
Na feedback hebben we te horen gekregen dat we nog wat missen op de detail en home pagina: de meest populaire planten en de planten die andere gebruikers hebben 'geliked'. Als eerste begon ik aan de planten die andere gebruikers ook hadden geliked. Hiervoor moest ik van de desbetreffende plant op de detailpagina kijken welke gebruikers die plant ook hadden geliked en vervolgens welke planten die gebruikers ook hadden geliked. Dit kon gelukkig allemaal via aggregate in MongoDB:

<img width="710" alt="Screenshot 2025-04-03 at 22 15 32" src="https://github.com/user-attachments/assets/b397da7b-4e73-4433-b9c1-050a697bcb8b" />


Achter de '//' staat de uitleg van wat alles doet, het duurde nog even voordat ik het helemaal begreep. Toen ik de _related plants_ had opgeslagen kon ik deze laten zien in de detailpagina:

<img width="743" alt="Screenshot 2025-04-03 at 22 17 20" src="https://github.com/user-attachments/assets/e4832340-1aa9-4569-886c-8e8418d987e6" />

Deze heb ik vervolgens met een forEach toegevoegd aan de detailpagina samen met Sela. Ik heb de code van de _cards_ gekopieerd en hierin geplakt. Het werkte gelukkig best snel.
<img width="976" alt="Screenshot 2025-04-03 at 22 18 29" src="https://github.com/user-attachments/assets/8ee3e71f-3e87-4126-ada1-3168f23e7fcd" />

### Most popular plants
De meest populaire planten kon ik ook via aggregate verkrijgen van MongoDB, deze functie lijkt een beetje op de functie van de meest gelikete planten, alleen moet je alle favplants groeperen en sorteren van meest naar laagst frequent om zo een overzichtje te krijgen:

<img width="699" alt="Screenshot 2025-04-03 at 22 20 06" src="https://github.com/user-attachments/assets/c8457d46-d762-4452-bfd6-2f4faf2b81b7" />

Deze is ook met een forEach op de index pagina laten zien, een beetje hetzelfde als bij de detailpagina, alleen kan je deze planten niet toevoegen aan favorieten:

<img width="441" alt="Screenshot 2025-04-03 at 22 21 52" src="https://github.com/user-attachments/assets/dcc24587-9aeb-4db6-8e3f-22fb6b569fb7" />


### Add to favorites functie verbeteren
De 'Add to favorites' functie verliep nog niet helemaal lekker omdat er veel verschillende 'event listeners' aan de button gekoppeld waren. Daarnaast werden de hartjes op de resultaten ook niet meer groen als je deze had ingedrukt, dus moest ik er op de laatste dag voor zorgen dat dit wel lukte. Dit heb ik gedaan door de verschillende functies die aan die button waren gekoppeld te 'smelten' tot één functie.

<img width="477" alt="Screenshot 2025-04-03 at 22 25 03" src="https://github.com/user-attachments/assets/ed5b1ccb-8912-4486-9c53-e9f35deb63cc" />

Deze functie is bij elke EJS pagina nét even anders, maar komt op hetzelfde neer. De class 'clicked' zorgt ervoor dat het hartje gevuld raakt. Bij de 'else' is het probleem dat de gebruiker nog niet is ingelogd, dus wordt deze doorverwezen naar de login pagina.

Als laatste heb ik ook nog ervoor gezorgd dat de server.js checkt of een plant al toegevoegd is aan de gebruiker zijn favorieten, als dit het geval is, wordt de class 'clicked' ook toegevoegd aan het hartje en is deze dus al groen gekleurd.

<img width="543" alt="Screenshot 2025-04-03 at 22 29 42" src="https://github.com/user-attachments/assets/a4031231-c820-42fb-a1b0-522172687893" />

<img width="505" alt="Screenshot 2025-04-03 at 22 30 18" src="https://github.com/user-attachments/assets/150b2982-da40-428f-a413-167d15178c06" />

Hij checkt dus of het plantId al bij de gebruiker staat in MongoDB, als dit het geval is geeft hij _isFavorite: true_ door en gaat de javascript in de frontend hier reactie op geven door de class 'clicked' toe te voegen of niet.

# Verbeterpunten toekomst
Als we nog wat meer tijd hadden gehad, had ik ervoor gezorgd dat het fetchen van de API met de andere URL niet hoefde maar gewoon met de URL om alle planten te gebruiken, want eigenlijk staat daar ook alle informatie in. Ik besefte mij dit pas te laat en had toen al andere prioriteiten gesteld om dit te fixen.

Ook heb ik ervoor gezorgd dat de 'terugknop' werkt door history.back() toe te voegen, alleen werkt dit niet optimaal. Als je bijvoorbeeld binnen de detailpagina gaat doorlinken naar andere planten bij Related Plants, en je dan op de terugknop drukt, ga je weer terug naar de vorige plant. Terwijl je eigenlijk naar de resultatenpagina terug had willen gaan.