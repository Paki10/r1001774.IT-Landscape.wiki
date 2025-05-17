# 4.0 Docker Tutorial
<img src="https://github.com/user-attachments/assets/45439eba-7dc5-405f-9546-954be7fc815d" width="400"/>

In deze tutorial leg ik stap voor stap uit wat je moet doen. Zo zie je welke commando’s belangrijk zijn en vaak worden gebruikt.

## 4.1 Start van de tutorial
Open je browser en ga naar:
https://www.docker.com/101-tutorial/

De code hieronder voer je uit in de command prompt (cmd).
Druk op Windows + R, typ cmd en druk op Enter.

### 4.1.1 Startcommando
Typ het volgende commando in de cmd:

docker run -dp 80:80 docker/getting-started

<img src="https://github.com/user-attachments/assets/335aab59-2f79-4a0d-b2d2-dfc2ee9f0f96" width="400"/>

### 4.1.2 Controleren of het werkt
Als alles goed is, zie je een container met een groen bolletje en een vierkantje bij "Actions":

<img src="https://github.com/user-attachments/assets/324f24a4-7d1f-404c-955d-bcb5c8065b47" width="400"/>

### 4.1.3 Getting Started
Klik op de link met poort 80:80 onder de kolom "Port(s)".
Je ziet dan het volgende scherm:

<img src="https://github.com/user-attachments/assets/f8b9b339-58b1-41e5-b22a-1094b4cee261" width="400"/>

In dit scherm wordt uitgelegd wat een container en een image is.

### 4.1.4 Onze applicatie
De container draait nu. Om verder te gaan, download je de broncode als een ZIP-bestand:

<img src="https://github.com/user-attachments/assets/3cb8bd2e-8c56-44fc-aeb6-8b35bf662efc" width="400"/>

### 4.1.5 Bestanden uitpakken en openen
Stap 1: Download de ZIP-file.

<img src="https://github.com/user-attachments/assets/714937e1-e308-45a9-b5c4-eec25ef104df" width="400"/>

Stap 2: Pak het bestand uit. Klik op "Uitpakken".

<img src="https://github.com/user-attachments/assets/4b8b4a80-d602-45cd-944b-49f4876273e9" width="400"/>

Stap 3: Open Visual Studio Code.
Heb je dit nog niet? Download het via:

https://code.visualstudio.com/download

Na het openen zie je dit scherm:

<img src="https://github.com/user-attachments/assets/64739092-c2c6-48cd-bb09-ca8a7f975f73" width="400"/>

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

<img src="https://github.com/user-attachments/assets/917ae2ab-072e-47ca-9a49-0c9faa1e3b46" width="400"/>

### 4.6.1.1 Container image bouwen

Gebruik het volgende commando:


**_docker build -t getting-started ._**


- docker build: maakt een image op basis van de Dockerfile

- -t getting-started: geeft de image een herkenbare naam

- .: geeft aan dat Docker de Dockerfile in de huidige map moet gebruiken

Tijdens het bouwen zie je dat er meerdere lagen worden gedownload.
Dat komt doordat de image gebaseerd is op node:18-alpine.

<img src="https://github.com/user-attachments/assets/a78d922a-5aef-43d0-9e51-6cba4523b2aa" width="400"/>

### 4.1.7 Starten van je App container
- Gebruik dit commando in je terminal om de App container te laten runnen.

_**docker run -dp 3000:3000 getting-started**_

<img src="https://github.com/user-attachments/assets/8fce7737-4248-40ec-970a-74fa62b4830a" width="400"/>

- Je applicatie zou er zo moeten uit zien op localhost:3000 en je Docker app als volgend

<img src="https://github.com/user-attachments/assets/20fb5c06-9358-49bb-a863-01282adf021a"  width="400"/> 
<img src="https://github.com/user-attachments/assets/6a287e8c-3626-4abd-af3f-478c6e39377c"  width="400"/>

### 4.2 Updaten van het Todo List
Stap 1:

We gaan lijn 56 in de app.js gaan aanpassen en updaten.

_** No items yet! Add one above!</p> **_ 

_** You have no todo items yet! Add one above!</p> **_

Stap 2: 
gebruik dit commando om weer een nieuw container te builden met het de aangepaste code

_**docker build -t getting-started .**_


stap 3:
Nu ga je de nieuwe container weer gaan starten met:

_**docker run -dp 3000:3000 getting-started**_

stap 4:
1. Het is normaal dat je dit error krijgt. Dit komt omdat onze oude container nogsteeds aan het lopen is op localhost:3000, waardoor onze nieuwe container niet kan runnen vooral niet op localhost:3000 .

<img src="https://github.com/user-attachments/assets/cc1f48db-9dbb-4b6d-9c7d-f1d882b70645"  width="400"/>


2. we gaan dit moeten oplossen. We doen dit met de volgende commando
_**" docker ps "**_
Dit code geeft ons alle containers die aan het runnen zijn.
<img src="https://github.com/user-attachments/assets/bfd85370-d6d0-4cca-9f8e-e9f3f3acd07d"  width="400"/>

3. Laten stoppen en verwijderen van de container
met de volgende twee commando's laten we de container stoppen en verwijderen we het

_**" docker stop 'container_id' "**_

_**" docker rm 'container_id' "**_

<img src="https://github.com/user-attachments/assets/145dd211-099b-40cb-bbf2-d3d4a45b3315"  width="400"/>

4. Verwijderen via Docker App
Je kan de localhost ook laten stoppen en verwijderen via de app door de vierkant knop bij de actions te klikken en verwijderen door vervolgens de prullenbak te klikken.

<img src="https://github.com/user-attachments/assets/280299e8-8369-4c10-9792-de5f2d194d59"  width="400"/>

Stap 5 : Start de nieuwe container
Start het nieuwe container met de volgende commando:

_**docker run -dp 3000:3000 getting-started**_


<img src="https://github.com/user-attachments/assets/e1cb1bc4-d4c4-4045-a6cf-23a63ec786eb"  width="400"/>

### 4.3 Repo createn en Image pushen

1. Navigeer naar Docker Hub (https://hub.docker.com/) en log in indien nodig.

- Klik op create repository.

- Voer de repo naam in en gebruik getting-started. Zorg ervoor dat de repository publiek is.

- Ten slotte klik op de knop "Create".

2. Gebruik de volgende commando om je tag te pushen naar de repository
_** docker push shahzeb111/getting-started:tagname **_

<img src="https://github.com/user-attachments/assets/d0f99fd3-2840-4fec-a07b-6c1539a6fa12"  width="400"/>

3. Je krijgt een error na de commando uit te voeren.

PS C:\Tweede Semeseter\IT Landscape\Opnieuw_App\app> docker push shahzeb111/getting-started:tagname
The push refers to repository [docker.io/shahzeb111/getting-started]
tag does not exist: shahzeb111/getting-started:tagname

- Dit komt omdat er nog geen docker/getting-started image bestaat. Je kan dit ook nakijken als je de volgende commando in de terminal runt _** docker image run **_

<img src="https://github.com/user-attachments/assets/fc71c158-585f-4c9a-b7b6-ae0fee4e9bae"  width="400"/>

4. Geef de Docker image een nieuwe tag en push het naar de repo

gebruik dit commando om het te doen:

_** docker tag getting-started shahzeb111/getting-started **_

_** docker push shahzeb111/getting-started **_

<img src="https://github.com/user-attachments/assets/f27e8304-3052-40eb-a367-014cc5d865d4 "  width="400"/>

### 4.3.1 Container Image runnen op een nieuwe terminal
1. Open "Play With Docker".
- via dit link:
https://labs.play-with-docker.com/
- Log je in.
Je zou nu dit zien
<img src="https://github.com/user-attachments/assets/684e9181-edba-47e8-84aa-14609d4063c2"  width="400"/>

2. Pull je Container Image
- via dit commando
docker run -dp 3000:3000 YOUR-USER-NAME/getting-started

- Indien je dat heb gedaan zie je het volgende:
![afbeelding](https://github.com/user-attachments/assets/8628a429-6344-4ec0-8985-ff4ff7ca340f)

## 4.4 CRUD DB

Het is uiteraard logisch dat alles wat we aan het doen zijn in onze todo list, dat het ook effectief opgeslagen moet blijven. Zo behoudt je al de data en moet je niet beginnen van scratch. We gebruiken een DB, namelijk een database, waar al de informatie word opgeslagen van wat we allemaal doen in onze todo list. De veranderingen of aanpassingen kunnen dan ook niet gezien worden in andere containers, ook al gebruiken ze dezelfde image.

### 4.4.1 Ubuntu

1. We gaan Ubuntu gaan runnen in onze terminal met de volgende commando _ ** docker run -d ubuntu bash -c "shuf -i 1-10000 -n 1 -o /data.txt && tail -f /dev/null" ** _ . Dit zijn eigenlijk 2 commando's, de eerste commando gaat een random getal kiezen en die neer schrijven in de data.txt bestand. De tweede commando leest de txt file en zorgt er voor dat de container blijft draaien.

- Indien je de commando hebt uitgevoerd krijg je dit te zien in je container 
![afbeelding](https://github.com/user-attachments/assets/eebd68f5-6aa5-488a-a72e-76e3db12ceae)

2. Checken Ubuntu file
Als een goede Programeur valideer je zoveel als je kan. Je kijkt alles grondig na, zodat je later geen issue hebt waardoor je applicatie zou crashen, want we weten allemaal wat er dan te doen staat DEBUGGEN en niemand vind het leuk om voor een lange tijd bugs zitten op te lossen. Om te valideren of dat alles goed gemaakt is geweest ga je als volgt werken
1. ga naar je Docker app en kijk je naar ubuntu container voor de 3 puntjes
2. Klik op de 3 puntjes
3. Klik op "open terminal"

![afbeelding](https://github.com/user-attachments/assets/acfff7f0-3f06-42b0-9c8b-5c5923c29fd9)


4. In de terminal run je het volgende commando _**cat /data.txt**_ . Je krijgt vervolgens een cijfer te zien tussen 1 en 10000.

![afbeelding](https://github.com/user-attachments/assets/9b560f5d-8763-4b52-907f-c3b1cbf36aea)

- Op deze manier start je een DB met ubuntu en voeg je daar data in.
















