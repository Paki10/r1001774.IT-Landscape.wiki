# Docker
##  1. Wat is Docker eigenlijk?

![IT-er_Dockerdenker](https://github.com/user-attachments/assets/7df7da1f-1e9d-407a-8340-c279db1d736a)

***
### 1.1 Geschiedenis van Docker
- 2013 – De geboorte van Docker
Docker werd oorspronkelijk ontwikkeld door het bedrijf dotCloud, een platform-as-a-service (PaaS) bedrijf. In maart 2013 presenteerde Solomon Hykes Docker op de PyCon-conferentie.

Het project was gebaseerd op LXC (Linux Containers) en bood een eenvoudige manier om applicaties te isoleren in containers.

- 2013 – Open source
In maart 2013 werd Docker open source gemaakt. Hierdoor kreeg het snel veel aandacht van developers wereldwijd.

- 2014 – dotCloud wordt Docker Inc.
Wegens het succes van Docker veranderde dotCloud in Docker Inc..
In hetzelfde jaar werd ook Docker 1.0 uitgebracht, wat betekende dat het klaar was voor productiegebruik.

- 2015 – Docker Compose & Docker Swarm
Docker breidde zijn ecosysteem uit:

Docker Compose: om meerdere containers tegelijk te beheren via een docker-compose.yml bestand.

- 2017 – Docker voor Windows en macOS
Docker bracht versies uit voor Windows en macOS, waardoor ontwikkelaars op elk besturingssysteem konden werken met containers.

- 2020 – Docker splitst zich op
Docker Inc. splitste zich op:

Docker Desktop & CLI tools bleven bij Docker Inc.

Docker Engine & container runtime gingen verder onder het beheer van de Open Container Initiative (OCI) en andere bedrijven zoals Mirantis.

- Vandaag de dag
Docker is een van de meest gebruikte tools in DevOps, development. Het is de standaard geworden voor het verpakken en deployen van applicaties in containers.


***

### 1.2 Docker
Docker is een tool die je kunt vergelijken met VMware, maar dan veel lichter en sneller. In plaats van complete virtuele machines gebruikt Docker containers.

Een container bevat alles wat je nodig hebt om een applicatie te bouwen én te draaien: de code, instellingen, libraries enzovoort.

Opgelet! Anders dan bij een VM, installeer je in Docker geen volledig besturingssysteem.

Stel je werkt aan een project en je collega wil helpen. Het maakt dan niet uit of hij op Windows, macOS of Linux zit – de container werkt overal hetzelfde, zolang Docker geïnstalleerd is.

***

## 2. Waarom word Docker gebruikt?

Het word gebruikt om Softwarepakketten uit te voeren die 'containers' worden genoemd. ze worden dus uitgevoerd door een kernel van het besturingssysteem en zijn dus lichter dan een VM. Deze containers worden gemaakt van images.  

**_Docker heeft verschillende voordelen:_**

- Docker is zeer makkelijk om te verplaatsen:
Je kan je docker eerst testen op een lokale machine voor dat je het effectief op server kan gaan zetten

- Je kan het makkelijk opruimen:
Je kan alles makkelijk verwijderen en deleten, zonder enig probleem.

- Er word niet al te veel gebruikt van je geheugen

- De snelheid word meestal niet beïnvloed. Als je bijvoorbeeld een didactische dekstop gebruikt dus een VM, dan kan het zijn dat het wat trager werkt als vele mensen het tegelijkertijd gebruiken. Bij Docker is dat niet zo. Er kunnen veel mensen het gebruiken en de snelheid blijft hetzelfde.

### 2.1) Containers

![Docker Containers](https://github.com/user-attachments/assets/50e3075f-4461-459d-9e70-6217b50c30dd)

***

Containers bevatten verschillende onderdelen of programma's, en elk onderdeel heeft een specifieke taak. Alles draait volledig geïsoleerd van elkaar, dus als je iets verwijdert of wijzigt in de ene container, heeft dat geen invloed op de andere.

Zonder Docker zou je applicatie op je eigen machine draaien, met alle risico’s van conflicten en afhankelijkheden. Als iemand anders jouw project wil opstarten, moet hij exact dezelfde setup hebben – en dat is vaak lastig.

Met Docker is dat probleem opgelost. Alles is netjes verpakt en overdraagbaar.


 het zorgt ervoor dat je applicatie veilig, snel en betrouwbaar draait, waar je hem ook inzet.

Wat is het verschil dan tussen Containers en een Virtual Machine?

![1_choU2ZN14HZThwbqRFzlHg](https://github.com/user-attachments/assets/b25953d3-1812-4f2d-8773-c1cf7ebb6f82)

***

Je kan het zien als een appartement en een huis. een Container kan je vergelijken met een nieuw bouw appartement waar als 90% van je huis is afgemaakt en waar al een deel van de meubels al in zitten. Hiervoor word er geen extra bedrag bij gerekend alles is inclusief in het prijs dat je direct betaald of per maand.

Een VM (Vitrual Machine) kan je vergelijken met een vrijstaand huis. je moet hiervoor alle faciliteiten en nutsvoorzieningen zelf regelen, ook zou je moeten zorgdragen voor tijdig onderhoud van het huis en tuin en alle andere bijzaken. De daadwerkelijke analogie moet hierin nog komen: het enige wat je in feite verlangt is een plaats waar je kan eten, drinken, slapen en je kleren kunt hangen zonder dat je je zorgen hoeft te maken over het onderhoud van het huis, tuin, ... .

Uit dit vergelijking kunnen we de conclusie trekken dat het gebruiken van Docker veel beter en makkelijker is dan het gebruik van VM.

### Docker Images vs Docker Container

![docker-vs-docker-container](https://github.com/user-attachments/assets/891c098f-07b8-4c8b-980f-ace07fab6a9a)


Je hebt dit wel vaker gedaan. Stel dat een vriend of vriendin, je een file zil doorsturen, maakt niet uit welke file Hoe ze het meestal doen is ze maken er een zip file van zodat het makkelijk gedownload kan worden in je laptop. In die Zip file zitten verschillende packages, bijvoorbeeld JS, BackEnd, CSS? HTML, ... . Deze kan je dan later gaan unzippen zodat je al de inhoud van de file hebt op je laptop. 

In Docker heb noemen we zulke Zip file **Docker Image**

**Docker Image:**

- De Docker Image heeft alle packages al, dus je hoeft ze zelf allemaal niet te installeren.
Als je een JS app wilt maken dan heeft het al de bendoigde services zoals node, npm, enz... en het heeft ook een OS laag van Linux. Stel dat je een andere soort application wilt maken, dan kan je nog andere Services gaan toevoegen. 

Een standaard package heet een Docker Image.

**Docker Container:**

Als je een package hebt dus een Docker Image hebt, als een programeur wil je die package laten runnen zodat je een resultaat kan zien en dus een beeld hebt. Wanneer je een Docker Image laat runnen en de applicatie start, dan maak je een docker container.

Uit 1 image kunnen eer meerdere containers afgevuurd worden.

***

## 3 Stap - Voor - Stap opstellen en installeren van Docker

## 3.1 Installatie Docker

### 3.1.1 Je surft naar Docker Dekstop op je browser
<img src="https://github.com/user-attachments/assets/7ce9628a-dd7c-4044-b026-9e0ada17d6d9" width="400"/>

***

### 3.1.2 Je klikt op de juiste link. 
<img src="https://github.com/user-attachments/assets/d19bdf2f-4fa4-4781-9746-5a3de944d86c" width="400"/>

(Ik heb Windows, dus ik installeer het voor windows maar je kan het ook installeren voor Mac en Linux)


***

### 3.1.3 Installeer Docker
(Het is belangrijk dat je de nieuwste versie van Docker installeert zodat er geen enkel probleem kan zijn tijdens het gebruiken van Docker)
Als alles goed is verlopen verschijnt er in je browser bij downloads zo iets

<img src="https://github.com/user-attachments/assets/b86d3ea9-0342-43d6-8771-d1b6002eba04" width="400"/>

***

### 3.3.4 Als alles goed is verlopen verschijnt er dit op je scherm

<img src="https://github.com/user-attachments/assets/d6d9443a-f839-4c66-a9ed-ad5fe134aa24" width="400"/>
***

### 3.3.5 Vervolgens druk je op ja en unpackt hij de files
![afbeelding](https://github.com/user-attachments/assets/7f302856-5695-46b7-a8bc-9bd7715dbc72)

***
### 3.3.6 Je krijgt ten slotte een succes melding samen met een sluit knopje
![afbeelding](https://github.com/user-attachments/assets/42633308-3e30-4ebb-bcd5-4173122485f6)

***

### 3.3.7 Normaal zou je dan de Docker Dekstop moeten zien 
![afbeelding](https://github.com/user-attachments/assets/2458119a-78d9-4445-a5f1-f3814586e866)

***

# 3.3.8 Je Docker Applicatie zou er zo moeten uit zien als je het opent.
### Ik heb al de tutorial gedaan daarmee dat je het volgende ziet:
- Container ID
- Een Image
- Poorten

![afbeelding](https://github.com/user-attachments/assets/c27cc464-2d6e-4484-b532-e69fb8652b34)


***

# 4.0 Docker Tutorial
<img src="https://github.com/user-attachments/assets/45439eba-7dc5-405f-9546-954be7fc815d" width="400"/>

In deze tutorial leg ik stap voor stap uit wat je moet doen. Zo zie je welke commando’s belangrijk zijn en vaak worden gebruikt.

***

## 4.1 Start van de tutorial
Open je browser en ga naar:
https://www.docker.com/101-tutorial/

De code hieronder voer je uit in de command prompt (cmd).
Druk op Windows + R, typ cmd en druk op Enter.

***

### 4.1.1 Startcommando
Typ het volgende commando in de cmd:

docker run -dp 80:80 docker/getting-started

<img src="https://github.com/user-attachments/assets/335aab59-2f79-4a0d-b2d2-dfc2ee9f0f96" width="400"/>

***

### 4.1.2 Controleren of het werkt
Als alles goed is, zie je een container met een groen bolletje en een vierkantje bij "Actions":

<img src="https://github.com/user-attachments/assets/324f24a4-7d1f-404c-955d-bcb5c8065b47" width="400"/>

***

### 4.1.3 Getting Started
Klik op de link met poort 80:80 onder de kolom "Port(s)".
Je ziet dan het volgende scherm, In dit scherm wordt uitgelegd wat een container en een image is.

<img src="https://github.com/user-attachments/assets/f8b9b339-58b1-41e5-b22a-1094b4cee261" width="400"/>

***

In dit scherm wordt uitgelegd wat een container en een image is.
***
### 4.1.4 Onze applicatie
De container draait nu. Om verder te gaan, download je de broncode als een ZIP-bestand:

<img src="https://github.com/user-attachments/assets/3cb8bd2e-8c56-44fc-aeb6-8b35bf662efc" width="400"/>

***

### 4.1.5 Bestanden uitpakken en openen
Stap 1: Download de ZIP-file.

<img src="https://github.com/user-attachments/assets/714937e1-e308-45a9-b5c4-eec25ef104df" width="400"/>

***

Stap 2: Pak het bestand uit. Klik op "Uitpakken".

<img src="https://github.com/user-attachments/assets/4b8b4a80-d602-45cd-944b-49f4876273e9" width="400"/>

***
Stap 3: Open Visual Studio Code.
Heb je dit nog niet? Download het via:

https://code.visualstudio.com/download

Na het openen zie je dit scherm:

<img src="https://github.com/user-attachments/assets/64739092-c2c6-48cd-bb09-ca8a7f975f73" width="400"/>

***

### 4.1.6 Container image maken met een Dockerfile

_**Wat is een Dockerfile?**_

Een Dockerfile is een tekstbestand met instructies die Docker gebruikt om een image te bouwen.

_**Wat doet een Dockerfile?**_

- Bepaalt welk basissysteem wordt gebruikt (zoals Node of Python)

- Kopieert de nodige bestanden

- Bepaalt op welke poort de app draait

- Start het juiste commando (bijvoorbeeld npm start of python app.py)

In dit voorbeeld maak je een Dockerfile aan in dezelfde map als package.json.
Daarin staan commando’s die nodig zijn om de container te bouwen en op te starten.

**### Stap - voor Stap uitleg hoe je een Dockerfile maakt.**

_**Stap 1:**_ 
Je kiest een basis image. Als je niet weet wat een image is, kan je het even gaan kijken bij "Images VS Container. Ik heb een node.js als basis image gebruikt.

_**Wat is Alpine?**_
Dit is een kleinere versie van de grote Linux ubuntu, deze is veel kleiner en makkelijker te installeren en op te starten. Dit maakt de gehele bestand minder zwaar.
_**Stap 2:**_ 
Het volgende dat je moet gaan doen is de work directory gaan weergeven. Dit is dus de map waar in je gaat werken en al je commando's worden dus daarbinnen uitgevoerd.

_**Stap 3:**_ 
Copy .. dit betekent, dat je alle bestanden gaat kopiëren naar de container. Dit is wel belangrijk, anders komen je bestanden niet terecht in je container.

_**Stap 4:**_ 
Als voorlaatste stap, moet je de dependencies gaan installeren. Je hebt DEV tools, dat gebruik je alleen bij de development van je project. Wanneer je dependencies gaat installeren kan je dat aangeven door "-save-dev". Ik doe dat hier niet want, ik heb dat niet nodig. Ik ben niet in development fase. Dat zorgt er ook voor dat mijn image minder zwaar is. yarn dient gewoon voor de dependencies te installeren als een productie-dependency.

_**Stap 5:**_ 

Tenslotte moet je een opstart commando geven. Als je node gebruikt als image, dan moet je ook wel een "node" op de begin zetten om het te laten runnen en dan geef je gewoon mee op de plaats waar je het wil runnen. CMD staat gewoon voor de prompt, dat moet je niet typen om het te laten runnen. ik laat het dus runnen met deze commando "node src/index.html"

<img src="https://github.com/user-attachments/assets/917ae2ab-072e-47ca-9a49-0c9faa1e3b46" width="400"/>

***

### 4.1.6.1 Container image bouwen

Gebruik het volgende commando:


**_docker build -t getting-started ._**


- docker build: maakt een image op basis van de Dockerfile

- -t getting-started: geeft de image een herkenbare naam

- .: geeft aan dat Docker de Dockerfile in de huidige map moet gebruiken

Tijdens het bouwen zie je dat er meerdere lagen worden gedownload.
Dat komt doordat de image gebaseerd is op node:18-alpine.

<img src="https://github.com/user-attachments/assets/a78d922a-5aef-43d0-9e51-6cba4523b2aa" width="400"/>

***

### 4.1.7 Starten van je App container
- Gebruik dit commando in je terminal om de App container te laten runnen.

_**docker run -dp 3000:3000 getting-started**_

<img src="https://github.com/user-attachments/assets/8fce7737-4248-40ec-970a-74fa62b4830a" width="400"/>

***
- Je applicatie zou er zo moeten uit zien op localhost:3000 en je Docker app als volgend

<img src="https://github.com/user-attachments/assets/20fb5c06-9358-49bb-a863-01282adf021a"  width="400"/> 
***
<img src="https://github.com/user-attachments/assets/6a287e8c-3626-4abd-af3f-478c6e39377c"  width="400"/>

***

### 4.2 Updaten van het Todo List
Stap 1:

We gaan lijn 56 in de app.js gaan aanpassen en updaten.

_** No items yet! Add one above!</p> **_ 

_** You have no todo items yet! Add one above!</p> **_

***

Stap 2: 
gebruik dit commando om weer een nieuw container te builden met het de aangepaste code

_**docker build -t getting-started .**_

***

stap 3:
Nu ga je de nieuwe container weer gaan starten met:

_**docker run -dp 3000:3000 getting-started**_

***

stap 4:
1. Het is normaal dat je dit error krijgt. Dit komt omdat onze oude container nogsteeds aan het lopen is op localhost:3000, waardoor onze nieuwe container niet kan runnen vooral niet op localhost:3000 .

<img src="https://github.com/user-attachments/assets/cc1f48db-9dbb-4b6d-9c7d-f1d882b70645"  width="400"/>

***

2. we gaan dit moeten oplossen. We doen dit met de volgende commando
_**" docker ps "**_
Dit code geeft ons alle containers die aan het runnen zijn.
<img src="https://github.com/user-attachments/assets/bfd85370-d6d0-4cca-9f8e-e9f3f3acd07d"  width="400"/>

***

3. Laten stoppen en verwijderen van de container
met de volgende twee commando's laten we de container stoppen en verwijderen we het

_**" docker stop 'container_id' "**_

_**" docker rm 'container_id' "**_

<img src="https://github.com/user-attachments/assets/145dd211-099b-40cb-bbf2-d3d4a45b3315"  width="400"/>

***

4. Verwijderen via Docker App
Je kan de localhost ook laten stoppen en verwijderen via de app door de vierkant knop bij de actions te klikken en verwijderen door vervolgens de prullenbak te klikken.

<img src="https://github.com/user-attachments/assets/280299e8-8369-4c10-9792-de5f2d194d59"  width="400"/>

***

Stap 5 : Start de nieuwe container
Start het nieuwe container met de volgende commando:

_**docker run -dp 3000:3000 getting-started**_


<img src="https://github.com/user-attachments/assets/e1cb1bc4-d4c4-4045-a6cf-23a63ec786eb"  width="400"/>

***

### 4.3 Repo createn en Image pushen

1. Navigeer naar Docker Hub (https://hub.docker.com/) en log in indien nodig.

- Klik op create repository.

- Voer de repo naam in en gebruik getting-started. Zorg ervoor dat de repository publiek is.

- Ten slotte klik op de knop "Create".

***

2. Gebruik de volgende commando om je tag te pushen naar de repository
_** docker push shahzeb111/getting-started:tagname **_


***

<img src="https://github.com/user-attachments/assets/d0f99fd3-2840-4fec-a07b-6c1539a6fa12"  width="400"/>

***

3. Je krijgt een error na de commando uit te voeren.

PS C:\Tweede Semeseter\IT Landscape\Opnieuw_App\app> docker push shahzeb111/getting-started:tagname
The push refers to repository [docker.io/shahzeb111/getting-started]
tag does not exist: shahzeb111/getting-started:tagname

- Dit komt omdat er nog geen docker/getting-started image bestaat. Je kan dit ook nakijken als je de volgende commando in de terminal runt _** docker image run **_

<img src="https://github.com/user-attachments/assets/fc71c158-585f-4c9a-b7b6-ae0fee4e9bae"  width="400"/>

***

4. Geef de Docker image een nieuwe tag en push het naar de repo

gebruik dit commando om het te doen:

_** docker tag getting-started shahzeb111/getting-started **_

_** docker push shahzeb111/getting-started **_

<img src="https://github.com/user-attachments/assets/f27e8304-3052-40eb-a367-014cc5d865d4 "  width="400"/>

***

### 4.3.1 Container Image runnen op een nieuwe terminal
1. Open "Play With Docker".
- via dit link:
https://labs.play-with-docker.com/
- Log je in.
Je zou nu dit zien

<img src="https://github.com/user-attachments/assets/684e9181-edba-47e8-84aa-14609d4063c2"  width="400"/>

***
2. Pull je Container Image
- via dit commando
docker run -dp 3000:3000 YOUR-USER-NAME/getting-started

- Indien je dat heb gedaan zie je het volgende:

<img src="https://github.com/user-attachments/assets/8628a429-6344-4ec0-8985-ff4ff7ca340f"  width="400"/>

***
## 4.4 CRUD DB

Het is uiteraard logisch dat alles wat we aan het doen zijn in onze todo list, dat het ook effectief opgeslagen moet blijven. Zo behoudt je al de data en moet je niet beginnen van scratch. We gebruiken een DB, namelijk een database, waar al de informatie word opgeslagen van wat we allemaal doen in onze todo list. De veranderingen of aanpassingen kunnen dan ook niet gezien worden in andere containers, ook al gebruiken ze dezelfde image.

### 4.4.1 Ubuntu

1. We gaan Ubuntu gaan runnen in onze terminal met de volgende commando _**docker run -d ubuntu bash -c "shuf -i 1-10000 -n 1 -o /data.txt && tail -f /dev/null**_ . Dit zijn eigenlijk 2 commando's, de eerste commando gaat een random getal kiezen en die neer schrijven in de data.txt bestand. De tweede commando leest de txt file en zorgt er voor dat de container blijft draaien.

***

- Indien je de commando hebt uitgevoerd krijg je dit te zien in je container 

<img src="https://github.com/user-attachments/assets/eebd68f5-6aa5-488a-a72e-76e3db12ceae" width="400"/>


***

2. Checken Ubuntu file
Als een goede Programmeur valideer je zoveel als je kan. Je kijkt alles grondig na, zodat je later geen issue hebt waardoor je applicatie zou crashen, want we weten allemaal wat er dan te doen staat DEBUGGEN en niemand vind het leuk om voor een lange tijd bugs zitten op te lossen. Om te valideren of dat alles goed gemaakt is geweest ga je als volgt werken
1. ga naar je docker app en kijk je naar ubuntu container voor de 3 puntjes
2. Klik op de 3 puntjes
3. Klik op "open terminal"

<img src="https://github.com/user-attachments/assets/acfff7f0-3f06-42b0-9c8b-5c5923c29fd9" width="400"/>


***

4. In de terminal run je het volgende commando _**cat /data.txt**_ . Je krijgt vervolgens een cijfer te zien tussen 1 en 10000.



<img src="https://github.com/user-attachments/assets/9b560f5d-8763-4b52-907f-c3b1cbf36aea" width="400"/>

- Op deze manier start je een DB met ubuntu en voeg je daar data in.

***

### 4.4.2 Container Volumes
Dit zorgt er voor dat wanneer een container sluit, dat alles blijft opgeslagen voor wanneer er een nieuwe opent dat de persoon kan vertrekken waar hij was gestopt.

***
### 4.4.3 Waar te vinden?
Als je wil weten waar docker je data opslaagt kan je het altijd vinden met de commando:
**_docker volume inspect_**

***

### 4.4.4 Hoe werkt dit nu eigenlijk, ik leg je het hier stap voor stap uit:

1. ik maak een volume aan door de commando docker volume create todo-db

<img src="https://github.com/user-attachments/assets/37dbf86b-6834-4987-8d95-fa6d2b5e51ab" width="400"/>

***

2. Start je container localhost:3000 weer op met de commando en zet er een paar todos in.

commando: docker run -dp 3000:3000 -v todo-db:/etc/todos getting-started

<img src="https://github.com/user-attachments/assets/28344c91-3163-463b-afa9-d73c86f0e540" width="400"/>
***

3. Verwijder de container met de ID je kan deze vinden met de volgende commando(1) en om de container de verwijderen gebruik je deze commando(2).
(1): docker ps
(2): docker rm -f <container-id>

<img src="https://github.com/user-attachments/assets/34dcc715-4be3-4739-ab05-c5f03cbe75c6" width="400"/>

*** 
<img src="https://github.com/user-attachments/assets/00c090b1-c9cf-49e8-8a42-4e9925156b5f " width="400"/>

***

4. Start nadien een nieuwe container met de command
docker run -dp 3000:3000 -v todo-db:/etc/todos getting-started

<img src="https://github.com/user-attachments/assets/f49f5a2c-dbbc-4df5-a306-1ca599163d35" width="400"/>
***

5. Zoek terug de localhost op, je items moeten er nog staan.

<img src="https://github.com/user-attachments/assets/63061b02-85ae-4bed-9b28-702cde4a34a4" width="400"/>


# 5.0 Bind Mount

## 5.1 Wat zijn bind mount
het is een ander soort koppeling dan een volume. Het is een koppeling waarmee je een directory vanuit je bestandsysteem van de host kunt delen met je container. Je kan dus een deel van je bestandsopstelling weer koppelen aan een andere locatie, terwijl het nogsteeds beschikbaar blijft op de originele locatie. Dit geeft jou meer controle over je applicatie. Ik gebruik een node-based applicatie, dus voor mij is het best dat ik de tool nodemon gebruik.

***

### 1. Source code koppelen in de container.
- Zie dat je in de app map zit in je terminal
- Laat alleen de getting started container runnen.

in je terminal run je deze commando:
**_(bash):_**

**_docker run -dp 3000:3000 \_**
    **_-w /app -v "$(pwd):/app" \_**
    **_node:18-alpine \_**
    **_sh -c "yarn install && yarn run dev"_**

***

**_(powershell):_**

**_PS C:\Tweede Semeseter\IT Landscape\Opnieuw_App> docker run -dp 3000:3000 `_**
**_>>     -w /app -v "$(pwd):/app" `_**
**_>>     node:18-alpine `_**
**_>>     sh -c "yarn install && yarn run dev"_**


<img src="https://github.com/user-attachments/assets/412f0c21-4702-40b2-86d6-40f54739c580" width="400"/>

***

**_2. Check of dat het aan het runnen is met de id dat je van onder krijgt _**

- Commando:
_**docker logs b449516b8f957c9abd745e4634c27b0f82809d2ba73430f8fff123f4e3b7ea04**_

- Je zou zo iets moeten zien

<img src="https://github.com/user-attachments/assets/ca8fc40b-e69d-466a-a5a8-9361f2d90e28" width="400"/>

***

### 3. We passen "Add Item" naar "Add"


<img src="https://github.com/user-attachments/assets/0b3d2927-3cc3-4e0f-be37-c73f891f64d9" width="400"/>

***

<img src="https://github.com/user-attachments/assets/7503a34f-0a80-4a19-b6d4-e223d959fb62" width="400"/>
***

### 3.1 Refresh je browser de "Add Item" submit button zal veranderd zijn naar "Add"


<img src="https://github.com/user-attachments/assets/044cb661-5023-4162-897e-0941d600b9b8" width="400"/>

***

# 6.0 Docker kopelen aan SQL

## 6.1 Ik leg je hier stap voor stap uit hoe je een SQL opstart en en verbind met Docker

***

### 6.1.1. Maak een netwerk

<img src="https://github.com/user-attachments/assets/bb6ecbfd-57fc-4615-a92b-6e270e24f955" width="400"/>

***

### 6.1.2. Start een SQL Container en koppel het aan de netwerkt met de code dat je krijg nadat je stap 1 uitvoert.

commando:
(bash)
docker run -d \
    --network todo-app --network-alias mysql \
    -v todo-mysql-data:/var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=secret \
    -e MYSQL_DATABASE=todos \
    mysql:8.0


<img src="https://github.com/user-attachments/assets/a8e4bdc6-da15-4df9-8f0c-e7e3efc72e62" width="400"/>

***

### 6.1.3 Checken of het goed gelukt gebruik de code dat je krijgt na de stap 2 uit te voeren. Als je de passwoord prompt krijgt schrijf er **"secret"** in.

commando:
**_docker exec -it <mysql-container-id> mysql -p_**


![)
<img src="https://github.com/user-attachments/assets/574e1f68-d098-488b-afc4-1feee549e262" width="400"/>

***

### 6.1.4 Check of het gelukt is
commando:
**_SHOW DATABASES;_**



<img src="https://github.com/user-attachments/assets/5242d04f-0221-42cc-86ad-2e96b07e36db" width="400"/>

***

##  6.2 Connect met MySQL

###  6.2.1 Connect to the same network(1) en we gaan ook de IP adress opzoeken van mysql
(1)
commando:

docker run -it --network todo-app nicolaka/netshoot


<img src="https://github.com/user-attachments/assets/e00194d9-96be-4228-bd9d-d3bce20787b2" width="400"/>

***

<img src="https://github.com/user-attachments/assets/e4478e60-4e8b-4a8d-bfcc-f18738ac9b75" width="400"/>

***

(2) IP adress vinden: 

commando:

dig mysql


<img src="https://github.com/user-attachments/assets/9aa25812-8c75-4f55-92e7-c6b665361396" width="400"/>

***

### 6.2.3 App runnen
 
- Ik heb overal gezocht en geprobeerd om de app te runnen met SQL, maar het lukte niet.

commando:

docker run -dp 3000:3000 \
  -w /app -v "$(pwd):/app" \
  --network todo-app \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=secret \
  -e MYSQL_DB=todos \
  node:18-alpine \
  sh -c "yarn install && yarn run dev"
zsh: command not found: docker


# 7.0 Gebruik Docker Compose

## 7.1 Wat is Docker Compose?
Het is een tool dat ontworpen is om meerdere containers als 1 dienst te draaien. Je kan dus via yml bestand alle diensten schrijven dat je nodig zou hebben om je applicatie te laten runnen

voorbeeld yml file:

<img src="https://github.com/user-attachments/assets/b5241ef7-1e84-4596-a559-e53944e41444" width="400"/>

***

## 7.2 Hoe maak je zo een compose file stap voor stap:
in je app folder, maak je een nieuwe file aan met naam "docker-compose.yml".

1. Service
- Als eerst definieren we een service en een image. Je mag zelf een naam kiezen voor service en voor image kies je **_node:18-alpine_** .

2. Onder image zet je dit:
_**command: sh -c "yarn install && yarn run dev"**_

3. We stellen de poort in waar onze applicatie op aan het runnen

**_ports:_**
**_- 3000:3000_**

4. We migreren beide directory's en de volume map door working_dir en volume

**_working_dir: /app_**
    **_volumes:_**
      **_- ./:/app_**

5. Ten slotte migreren we de "enviroment key"

**_environment:_**
      **_MYSQL_HOST: mysql_**
      **_MYSQL_USER: root_**
      **_MYSQL_PASSWORD: secret_**
      **_MYSQL_DB: todos_**

6. Bij de MySQL volgen we dezelfde stappen
1. Mysql
2. Image
3. Volumes
4. Envoirement
5. volumes
Zo dus:

<img src="https://github.com/user-attachments/assets/e22b6a96-4f71-4102-b878-070ea9e37e42" width="400"/>

***

## 7.3 We runnen onze applicatie(1) en vervolgens kijken we de logs(2)

commando:
(1):
**_docker compose up -d_**
(2):
**_docker compose logs -f_**



# 8.0 Bronnen

**Docker tutorial:** 
http://localhost/tutorial/
http://localhost:3000/

**Docker Geschiedenis?**
https://kinsta.com/nl/kennisbank/wat-is-docker/
https://en.wikipedia.org/wiki/Docker_(software)

**Waarom wordt Docker gebruikt?**
https://www.ct.nl/achtergrond/wat-is-docker-en-waarom-zou-je-het-gebruiken-uitleg/
https://www.docker.com/resources/what-container/
https://www.atlassian.com/microservices/cloud-computing/containers-vs-vms
https://circleci.com/blog/docker-image-vs-container/

**Docker en Ubuntu**
https://docs.docker.com/desktop/setup/install/linux/ubuntu/
https://www.hostinger.com/tutorials/what-is-ubuntu

**Docker compose en Dockerfile**
https://www.youtube.com/watch?app=desktop&v=Z44UJUXsOGA
https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Dockerfile-vs-docker-compose-Whats-the-difference

**Docker en Mysql**
https://vijayasimhabr.medium.com/running-mysql-database-server-with-docker-ad10533473c7
https://www.youtube.com/watch?v=kphq2TsVRIs

**Docker Volumes**
https://docs.docker.com/engine/storage/volumes/
https://www.youtube.com/watch?v=n4LRpnqsXIo
https://www.youtube.com/watch?v=dpVaSUamHto

**Docker Envoirement**
https://www.youtube.com/watch?v=NTIbaHjjfTE
https://docs.docker.com/desktop/features/dev-environments/set-up/
https://www.youtube.com/watch?v=0H2miBK_gAk

 






