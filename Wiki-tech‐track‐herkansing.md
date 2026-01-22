# Welkom op mijn Tech Track Wiki

Tijdens de Tech Track documenteer ik mijn leerproces, technische keuzes, experimenten, voortgang en reflecties.

## Week 1 – API zoeken

**Onderzoek naar mogelijke API’s gerelateerd aan hobby’s.**

**Geëvalueerde API’s**

**SofaScore API**
veel live data
– te duur



**CS-Skin API**
live prijzen
– beperkte dataset






**Pokémon API**
veel info
– statisch en niet relevant

**Pokémon TCG API**
prijsdata
– weinig diepgang

**api-football.com**
live data per speler
goals, assists, team, foto’s
betaalbaar
→ gekozen API

Ik heb uiteindelijk meerdere voetbal-API's geprobeerd waarvan de een beter werkte dan de ander.
SofaScore was erg duur en daarom heb ik die niet gekozen. Ik heb gekozen voor api-football.com. Deze heeft de endpoints en data die ik nodig heb voor een redelijke prijs.

**Feedback van klasgenoot**

zorg dat je weet wat je wilt voordat je begint, anders kan je later weer van API wisselen


# Week 2
hele week ziek

## Inhalen
- concept uitschrijven en inleveren
- presentaties doorlezen
- opdrachten maken

Feedback
Denken aan welke grafieken en data ik kan maken.


## Week 3
D3 opdrachten maken met Tan
svelte

Ik kies ervoor om mij te focussen op de aanvallers binnen het voetbal. Op het moment zie een in verschillende competities aanvallers naarvoren komen
die echt een stuk beter zijn dan de rest van de competitie. Ik denk dat ik een interessante data visualisatie van kan maken waarin je ziet
hoeveel beter sommige spelers zijn. 

De data die ik hiervoor wil gebruiken zijn goals en assists van de top aanvallers binnen de premier league. Hier heb ik ook andere data nodig zoals:
team, foto en naam natuurlijk. Deze kan ik gelukkig allemaal halen uit de API die ik gekozen heb. 

om mijn narratief en verhaal te versterken heb ik naar andere bronnen gekeken en hoe zij naar de top aanvallers in de premier league kijken. mijn 
narratief gaat draaien om Erling Haaland en hoe veel beter hij is dan de andere premier league aanvallers op dit moment. Hij is veruit de speler
die de minste minuten nodig heeft om een goal te maken in de geschiedenis van de premier league. 


<img width="785" height="436" alt="image" src="https://github.com/user-attachments/assets/e4e9e60d-bac3-4163-8706-d4976ab0161a" />


Het doel is om te laten zien hoe ver hij nu al voor ligt op de competitie en dat je dit elke week zou kunnen volgen en ziet dat zijn afstand steeds
 groter wordt. Oud spelers prijzen hem om hoe hard hij werkt en hoe hij steeds beter lijkt te worden. https://www.premierleague.com/en/video/4087594 

feedback vraag
Hoe laat ik het best zien hoe dominant Haaland is?

Antwoord: contrast tussen hem en andere spelers goed laten zien in 1 oogopslag

## Week 4
 welke grafiek ga ik maken. 

- barchart
Een barchart laat goed het verschil in goals zien. Maar heeft geen 2de as om ook assists te laten zien en voor een aanvaller is dat wel erg interessant

- bubblechart 
Heeft 2 assen dus ik kan goals en assists op verschillende assen laten zien en dan de speler plotten in de grafiek. 

- treemap 
Zou kunnen maar is meer voor een gevoel dan harde feiten en kan niet goals en assists tegelijk laten zien. Ik kan wel een switch maken tussen topscorer
en top-assister maar dat zou wel wegnemen van het narratief wat ik nu gekozen heb. 

Ik ga voor de bubblechart. Deze kan het best laten zien waar alle spelers vallen in de grafiek en hoever Haaland daar vanaf staat.

feedback vraag
Is er een manier om te zorgen dat bubbels niet overlappen? 

## Week 5

Ik heb geprobeerd mijn project te deployen en het ging redelijk maar niet helemaal goed denk ik want ik kreeg geen kleur en vorm. 
<img width="1888" height="933" alt="image" src="https://github.com/user-attachments/assets/2832704e-409d-4913-8b7f-b8a0b488fd71" />
<img width="785" height="416" alt="image" src="https://github.com/user-attachments/assets/b7d7277e-acb8-4b43-8268-1c92c98f4df0" />




## Week 6

Resultaat 

Visualisatie:
In de visualisatie zie je duidelijk hoe ver Haaland van de rest staat en daarmee is mijn narratief best duidelijk. Je ziet de assen duidelijk en waar ze voor staan. De visualisatie heeft een titel en een kleine beschrijving. De assen schuiven mee tot de uitersten van de top 20 aanvallers in de premier league. Daarom zie je 0 tot 3 bij assists en 0 tot 14 bij de goals. Ik heb ook een kleine mouse event toe gevoegd als je over de logo's gaat in de grafiek worden ze groter. 

<img width="1549" height="570" alt="image" src="https://github.com/user-attachments/assets/60e5cf5a-84fb-41ac-9fe6-473e4363403a" />


Nadelen. Ik omdat we nu pas op ongeveer 1/3 van het seizoen zitten hebben een aantal spelers precies de zelfde statistieken waardoor ze op elkaar komen de staat. Dit ziet er een beetje raar uit maar naarmate het seizoen vordert zal dit minder gebeuren. verder staan sommige spelers op de nummers op de assen waardoor je de nummers niet meer kan lezen. Dit is best vervelend. Ik heb geprobeerd dit te fixen maar y-as vanaf -1 laten starten was nog raarder en ik heb helaas geen goede andere oplossing kunnen bedenken. 

Topscorers Lijst:
Een lijst met de topscorers om makkelijk te kunnen zien wat je in de grafiek misschien minder goed ziet. Ook heb ik deze erbij gedaan zodat ik foto's van de spelers erbij kon zetten zodat mensen ze kunnen herkennen.

<img width="565" height="551" alt="image" src="https://github.com/user-attachments/assets/1d81d50c-da24-48dd-90cf-c30514358b51" /> 

De Afgelopen 10 wedstrijden:
zodat je kan zien wat een team gedaan heeft en waarom een speler misschien niet opgeschoven is op de grafiek of juist wel. 


<img width="857" height="554" alt="image" src="https://github.com/user-attachments/assets/16105494-f3f5-4260-97c9-be25debe66cb" />

code: 
Ik heb er voor gekozen om de data op te delen in verschillende onderdelen. 

<img width="175" height="246" alt="image" src="https://github.com/user-attachments/assets/192f8c6e-a701-430c-a67d-26f331fb7898" />

Eerst fetch ik de data van API in de dataFetch.js , daarna filter ik de data in de dataClean.js en daarna gaat het naar de losse componenten. 



Tech onderzoek naar If/Else binnen Svelte
[tech-onderzoek.pdf](https://github.com/user-attachments/files/23759022/tech-onderzoek.pdf)

Design rationale 
[Designrationale Tech Track.pdf](https://github.com/user-attachments/files/23760259/Designrationale.Tech.Track.pdf)

## Aanpassingen gemaakt voor herkansing

- Games vs Goals 
in plaats van de eerdere versie waar de Y-as assists was en X-as goals heb ik nu Y-as goals en X-as games. dit is een stuk duidelijker en goals is de belangrijkste waarde voor een spits dus zo is de visualisatie beter. 
- verschillende seizoenen
zoals besproken tijdens de mondeling waren er geen filter opties aanwezig. Nu heb ik de 4 seizoenen waarin haaland in de premier league gespeeld heeft als knoppen boven de visualisatie zodat je verschillende jaren kan vergelijken. 
- top 10 
om te zorgen voor minder overlap ben ik van top 20 top scorers naar top 10. 
- lijnen
inplaats van alleen positie die aangeeft welke waarde welke speler heeft heb ik nu lijnen toegevoegd om duidelijk de stijgende lijn van haaland er boven uit te laten springen. 
- hover
als je nu met je muis over de spelers gaat klapt er een div uit met extra informatie van hun prestaties dit seizoen.

<img width="1694" height="682" alt="image" src="https://github.com/user-attachments/assets/888d85ec-f1e3-41f2-8bda-5d08953458d9" />
<img width="581" height="472" alt="image" src="https://github.com/user-attachments/assets/8c84a789-5d2e-458d-8201-ce91923239a1" />

verder heb ik meer relevante informatie toegevoegd die het idee ondersteunt dat haaland de beste premier league spits is. 
aantal goals gescoord sinds dat haaland in de premier league actief is en het percentage wat de topscorer van de club van het totaal aantal goals maakt. 

<img width="558" height="559" alt="image" src="https://github.com/user-attachments/assets/d16aca0f-b581-4d4e-a68e-6808984bf763" />
<img width="870" height="558" alt="image" src="https://github.com/user-attachments/assets/0814adce-7159-4e18-b05c-ab3990727b14" />






