# WIKI Camiel Kors

## Week 3
Deze week was voor mij vooral een week voor het begrijpen van alle nieuwe stof, aangezien ik nog nooit iets met backend hat gedaan. Het was vooral na de les nog even goed de stof doornemen op DLO en als je iets niet begreep kon ik het altijd vragen aan mijn teamgenoten! 

Wat ieder teamgenoot wel deze week had gedaan was het maken van 10 jobstories om een beetje een idee te krijgen wat wijn nou eigenlijk verwachten van onze eigen website:

1. **Wanneer** ik op zoek ben naar een kamerplant die weinig onderhoud nodig heeft, **wil ik** kunnen filteren op planten die weinig water en schaduw nodig hebben, **zodat ik** een plant kan kiezen die past bij mijn drukke levensstijl.
	
2. **Wanneer** ik een plant wil voor mijn badkamer waar weinig licht is, **wil ik** kunnen zoeken naar planten die goed leven in een vochtige omgeving, **zodat ik** een geschikte plant kan vinden zonder bang te zijn dat deze snel doodgaat.
	
3. **Wanneer** ik een huisdier heb en een veilige plant wil, **wil ik** kunnen filteren op diervriendelijke planten, **zodat ik** een plant in huis kan halen zonder dat mijn huisdier risico loopt.

4. **Wanneer** ik geen ervaring heb met planten verzorgen, **wil ik** kunnen zoeken naar beginnersvriendelijke planten, **zodat ik** een plant kan kiezen die ik zonder moeite in leven houd.

5. **Wanneer** ik een mooie plant zoek die past bij mijn interieur, **wil ik** kunnen filteren op kleur en vorm van de bladeren, **zodat ik** een plant kan kiezen die bij mijn woonstijl past

### Week 3

In week 4 heb ik aan verschillende dingen gewerkt, waaronder de requirementslist aanvullen en daarbij de MoScOw maken, zodat we alle functies overzichtelijk kunnen rangschikken. Ik begon met alle requirements onder elkaar zetten en daarna rangschikken. Uiteindelijk hebben we lang niet alle filteropties gebruikt, omdat de gemiddelde planten koper voornamelijk zal filteren op: aantal zonuren, hoeveelheid water en de grootte van de plant en de rest van de wat specifiekere informatie op de detail pagina komt!


![Schermafbeelding 2025-04-03 211058](https://github.com/user-attachments/assets/eb519f34-897c-415f-8d38-3540a1110cbc)
![Schermafbeelding 2025-04-03 211653](https://github.com/user-attachments/assets/c5541bcf-87c3-4217-836b-b9f327758bb8)


Daarnaast heb ik wat fontjes bij elkaar gezocht waar wij uiteindelijk het een keuze uit hebben gemaakt, dat werd namelijk het font Montserrat. Iris is hiermee verder gegaan en heeft vanuit daar het stijlblad gemaakt.

![image](https://github.com/user-attachments/assets/530cc572-b0b8-4ddf-b78f-47d5d45f75a8)

ik had ook een technische analyse gemaakt over loading states naderhand de les op maandag. Zo heb je meerdere mogelijkheden voor loadingstates waaronder, keyframes in css, gifjes, maar ook .lottie bestanden. Ik kende dit nog niet maar het is een animatiebestand die vooral worden gebruikt voor microanimaties. Ze zijn klein, schaalbaar en interactief, waardoor ze ideaal zijn om je boodschap over te brengen op een leuke en aantrekkelijke manier. Wij hebben dit echter niet gebruikt, aangezien er maar op 1 moment een loading state nodig was en die relatief kort dus hielden we het simpel met een gifje.

## Week 4
Vanaf week 4 ben ik begonnen met het bouwen van een goed werkend inlog en registreersysteem. Ik richtte me vanaf het begin op de backend en werkte lokaal, los van het hoofdproject op GitHub. Ik had eerst nog geen aparte branch gemaakt, wat later onhandig bleek bij het samenvoegen van mijn werk met het bestaande project. Hierdoor moest ik goed leren hoe ik mijn inlog en registreersysteem zonder dat het zijn functie zou verliezen in een bestaande codebase moest integreren.

Ik maakte een eigen server.js met MongoDB-connectie en implementeerde registratie en login met bcrypt voor het veilig opslaan van wachtwoorden. Accounts worden opgeslagen in MongoDB, gekoppeld aan unieke usernames (in plaats van e-mails, die we bewust niet gebruikten om complexiteit te vermijden).

![Schermafbeelding 2025-04-03 232715](https://github.com/user-attachments/assets/731d2c8e-9e08-4b41-91a2-dc2313e41be3)
![Schermafbeelding 2025-04-03 232749](https://github.com/user-attachments/assets/3ae25e84-5c5d-4814-8022-a8b91ddb8531)

Wat ik leerde: Werken in een gezamenlijke GitHub-omgeving vereist goede structuur en gebruik van branches. Ook leerde ik hoe belangrijk veilige opslag van gebruikersdata is.

## Week 5
In week 5 heb ik extra functionaliteiten toegevoegd aan het accountgedeelte: een uitlogknop, een knop voor wachtwoord wijzigen en de sessions. Ik heb bewust geen "wachtwoord vergeten"-functie gemaakt, omdat dat met e-mails werkt en wij uitsluitend met usernames werken. De uitlog knop was vrij makkelijk

![Schermafbeelding 2025-04-03 232924](https://github.com/user-attachments/assets/c9adb109-7147-4645-aa5e-0f6f35689efe)


Daarna begon ik aan het filtersysteem op de resultatenpagina (results.ejs). Mijn oorspronkelijke idee was om de antwoorden van de quiz direct te koppelen aan filters, maar ik merkte dat dit technisch nog te ingewikkeld was. Ik snapte nog niet goed hoe forms, radio buttons en filters op elkaar aansluiten. Zo zette ik de quiz vragen in een form wat bij ons niet werkte, omdat onze quiz meerdere vragen had en een next-btn nodig was, maar een form ging bij het klikken op die button gelijk door naar de results.ejs omdat een form zo werkt. Daarom besloot ik eerst wat meer kennis op te doen over filteren met content uit de api waarover ik een erg handig fimpje had gevonden die mij wat meer inzicht gaf over wat alles precies doet. Met deze kennis leek het mij handiger om  het algemene filtersysteem eerst los op te zetten.

## Week 6
Ik heb deze week het filtersysteem op de resultatenpagina gebouwd. Eerst probeerde ik een client-side filtersysteem, maar dat werd visueel al snel rommelig. De geselecteerde filters werden namelijk alleen in de browser opgeslagen, waardoor ze bij het verversen van de pagina verdwenen. Hierdoor verdween ook de actieve styling van de filterknoppen. Daarom ben ik overgestapt naar server-side filtering, want met server-side filtering worden de filters via queryparameters aan de URL meegegeven. Hierdoor weet de server bij het opnieuw laden van de pagina precies welke filters actief zijn, en kunnen de juiste inputs opnieuw als ‘checked’ worden weergegeven. Dit ging echter ook niet zonder struggles, want ik liep tegen het probleem aan dat de url wel updaten bij het filteren maar er niks daadwerkelijk veranderde op de pagina, dit kwam dus letterlijk omdat er boven in de server.js nog een route voor /results verstopt was waardoor hij mijn route niet meenam. Hier kwam ik pas achter in week 7

![Schermafbeelding 2025-04-03 233234](https://github.com/user-attachments/assets/fd87af16-4e8e-4724-a72d-264341b15cbb)
![Schermafbeelding 2025-04-03 233426](https://github.com/user-attachments/assets/862207df-4cdc-48f3-afe8-0665df5f2d2a)

## Week 7 en 8
Deze week had ik dus de dubbele route verwijderd van de /results en het filtersysteem werkte eindelijk, dit was overduidelijk wel mijn grootste struggle dit blok, maar ben er wel achtergekomen dat het vaak de meest simpele en suffe dingen zijn die je code niet laten werken. Verder ben ik deze week teruggegaan naar de quiz (quiz.ejs) en heb ik de antwoorden van de quiz gekoppeld aan het filtersysteem van de resultatenpagina. Hier liep ik ook weer tegen hele simpele dingen aan, zo hadden de radio inputs op het einde allemaal saveAnswer(1, this.value), saveAnswer(2, this.value), saveAnswer(3, this.value) etc. Hierdoor kwam ik met deze data uit:
{
  1: "no",
  2: "intermediate",
  3: "1",
  4: "no-sun",
  5: "medium"
}

Dit werkt niet omdat het filtersysteem op /results verwachtte namelijk namen als keys, zoals sun, size, water, etc. en niet cijfers.
Ook stond een vraag nog als checkbox en niet radio, maar het verschil was moeilijk te zien omdat ze exact hetzelfde waren gestyled, uiteindelijk ben ik er achter gekomen omdat ik bij de checkbox vraag meerdere antwoorden kon kiezen wat bij een radio input niet kan.

![Schermafbeelding 2025-04-03 233553](https://github.com/user-attachments/assets/768bb34b-273b-4688-8893-5957cf156740)


Op het laatst kregen we nog een groot merge conflict, omdat ik blijkbaar op een vrij outdated versie van de dev mijn branch had, waardoor het mergen veel gedoe was en daar was dus ook het een en ander qua code verdwenen, waardoor sommige features niet meer werkte. Ik had dit uiteindelijk opgelost door een kopie te maken van de main (want die was net volledig up to date met de dev voordat mijn merge ten pas kwam) en mijn oude filter branch daarmee te mergen en dan extra op te passen met de conflict. Dit lukte dus we kwamen met de schrik vrij gelukkig. Als laatst had ik nog ESlint laten checken of er wat mis met de code was, dat viel mee, was 1 overbodige function en die is verwijderd.

