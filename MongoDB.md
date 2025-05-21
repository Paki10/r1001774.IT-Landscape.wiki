# 1.0 MongoDB

## 1.1 Inleiding tot MongoDB

### 1.1.1 Wat is MongoDB?
MongoDB is een database Management System (DBMS) dat werkt met documenten in plaats van tabellen. Het is een document-gebaseerde NoSQL-databank, ideaal voor flexibele datastructuren. Grote bedrijven zoals **EA, Adobe** en **Facebook** maken hier gebruik van.

### 1.1.2 Wat betekent NoSQL?
NoSQL staat voor "Not Only Structured Query Language", ok gekend als non-relational. Het werkt zonder tabellen of kolommen en gebruikt in plaats daarvan objecten of documenten.

### 1.1.3 Waarom ontstond NoSQL
In de jaren 1960 hadden developers eigenlijk nood aan een betere manier om data op te slagen. Er waren manieren voor 1960 om data op te slagen maar ze waren complex of niet optimaal. In 1970 kwam de woord 'database' voor het eerst in de wereld en sindsdien begon relationeel databases zeer beroemd te worden en werd het enorm veel gebruikt. Vandaag de dag word het nogsteeds gebruikt, alhoewel het gebruikt wordt, begint het enorm veel te worden. Er word steeds meet data gepusht in databanken en het wordt steeds complexer en complexer. Developers begonnen daarom te zoeken naar een makkelijkere en stabielere weg om data op te slagen en zo kwam de NoSQL de wereld binnen.

### 1.1.4 Voordelen van No SQL:
- Flexiebel:
NoSQL heeft geen schema nodig, niet zoals de SQL databases zelf. Hierdoor kan het ongestructureerd en semi-gestructureerd data gaan opslagen in verschillende formaten.

- Schaalbaarheid: NoSQL is ontworpen met schaalbaarheid als prioriteit. NoSQL maakt het mogelijk om gigantische datasets te verspreiden over meerdere servers en locaties.

### Verschillende types NoSQL databases

### 1. **_Key-Value_**
De key-value database slaagt individuele records op. Deze sleutels en waarden kunnen van alle soorten data types zijn van nummers tot objecten. Alhoewel het alle soorten data types kunnen zijn moeten we uniek zijn, dit betekent dat je bij unieke data best deze database zou kunnen gebruiken.

voorbeeld:

Key | Value
-- | --
customer-123 | { “address”: “…”, name: “…”, “preferences”: {…} }
customer-456 | { “address”: “…”, name: “…”, “preferences”: {…} }


### 2. _**Document**_
Een documentgebaseerde database slaat data op in hiërarchische structuren zoals JSON of XML. Het is flexibeler dan een key-value database en ondersteunt uitgebreidere zoekmogelijkheden. Documenten kunnen makkelijk aangepast worden aan de behoeften van een applicatie en kunnen zelfs relaties modelleren

voorbeeld
[
  {
    "product_title": "Codecademy SQL T-shirt",
    "description": "SQL > NoSQL",
    "link": "https://shop.codecademy.com/collections/student-swag/products/sql-tshirt"
    "shipping_details": {
      "weight": 350,
      "width": 10,
      "height": 10,
      "depth": 1
    },
    "sizes": ["S", "M", "L", "XL"],
    "quantity": 101010101010,
    "pricing": {
      "price": 14.99
    }
  }
]

### 3.**_Graph_**

Een grafendatabase slaat data op in knopen (nodes) en relaties (edges). Relaties zijn eenvoudig op te zetten, te beheren en te doorzoeken. Dit maakt grafendatabases ideaal voor toepassingen zoals aanbevelingssystemen, waarbij verbanden tussen items belangrijk zijn.

voorbeeld:

user -> Shahzeb -> zoekt -> categorie: football t-shirt 
                                                         } Product: T-shirt met camera
user -> Shazheb -> zoekt )> Categorie: camera

vele marketing's bedrijven gebruiken dit manier van verkoop.






### Voorbeeld SQL versus NoSQL

**SQL** (relationeel):
Je hebt een tabel "Persoon" met kolommen zoals ID, Naam, Achternaam, Leeftijd:

<img src="https://github.com/user-attachments/assets/6b7fa17f-a66b-4562-99f7-e069b1e72ce0" width="400"/>

***

**NoSQL** (document-gebaseerd):

{
  "naam": "Shahzeb",
  "leeftijd": 25,
  "stad": "Tienen"
}

In de voorbeeld zie je maar 1 document van "Shahzeb", maar stel dat je heel mijn gezin zou pakken dus mijn zussen, mama en papa en daar ook van elk een document zou maken, dan zouden we al de documenten samen een collectie noemen want we horen bij elkaar. Je zou deze collectie dan Shahzeb's familie collectie kunnen noemen. Zo kan je 1000de collecties maken van leerkrachten tot top clubs.  





***



# 2.0 Start MongoDB met Docker en beheer MongoDB

## 2.1 Docker Compose bestand

###  2.1.1 We starten MongoDB met behulp van een docker-compose.yml:

<img src="https://github.com/user-attachments/assets/04cbccba-a865-47f7-a148-26e53a3e5e76" width="400"/> 

<img src="https://github.com/user-attachments/assets/e1bcf802-4349-41d0-a28f-eb2714113ef6" width="400"/>

***
- Container opstarten met behulp van de commando: 

**_docker-compose up -d_**

<img src="https://github.com/user-attachments/assets/6db1fd81-6dc3-4356-bac7-628fa9448029" width="400"/>

***






- Mongo Express openen
Open de URL op je browser volgens de poort in je docker-compose.yml:

<img src="https://github.com/user-attachments/assets/5200c9be-a265-46a2-ae9c-aa0b54d74843" width="400"/>





***

2.2 Verbinden in Visual Studio Code

Installeer de MongoDB-extensie in VS Code:

<img src="https://github.com/user-attachments/assets/f99b64b6-073a-4826-ba81-00898d51344b" width="400"/>




***

Bij verbindingsfout: extra poort toevoegen

<img src="https://github.com/user-attachments/assets/a80a0474-c8bc-4eec-93ff-98e5801168af" width="400"/>


***

Maak verbinding:



<img src="https://github.com/user-attachments/assets/113192ff-dda8-4a04-bf64-3df2e3742723" width="400"/>


<img src="https://github.com/user-attachments/assets/a4faf6ce-e405-482a-a420-d65ad5d1c06a" width="400"/>



***


Authenticatie (gebruikersnaam/wachtwoord uit je yml):




<img src="https://github.com/user-attachments/assets/2f7d6a8c-6801-4338-8fb9-8d97a492ee0c" width="400"/>

***

Na verbinding zie je dit:

<img src="https://github.com/user-attachments/assets/51d36eda-acd5-4530-820e-8cfa0aa27bcb" width="400"/>

***
2.3 Alternatief beheer via JavaScript
Klik rechts op de database en selecteer "Add Database":

<img src="https://github.com/user-attachments/assets/ce9c9c0b-6e59-4a6c-b029-4454d5450814" width="400"/>

Voorbeeld:

const database = 'paki';
const collectionName = 'Hazoor';

const hazoor = [
  { firstName: "Lionel", lastName: "Messi" },
  { firstName: "Cristiano", lastName: "Ronaldo" },
  { firstName: "Kylian", lastName: "Mbappé" }
];

collection.insertMany(hazoor);
collection.find();

***
Resultaat:

<img src="https://github.com/user-attachments/assets/3def601b-e729-4332-a4ff-a586626c900d" width="400"/>


***

# 3.0 beheer
 ## 3.1 Beheer van MongoDB
 ### 3.1.1 Back-up maken van MongoDB via Docker
1. Om een backup te maken van de mongoDB database moet ik eerst gaan kijken of het effectief draait. Ik doe dat met deze commando:

**_docker ps_** = dit commando geeft weer hoeveel containers er aan het runnen zijn

https://github.com/user-attachments/assets/dcdbccf0-236b-4204-a3f8-508b2d3a30ee
<img src="https://github.com/user-attachments/assets/dcdbccf0-236b-4204-a3f8-508b2d3a30ee "width="400"/>

***
2. map + yml file 

  2.1 Ik ga eerst een map aanmaken mongo-backup 
  2.2 Dan ga ik mijn yml file gaan aanpassen zodat mongoDB toegang heeft tot dit file.
  2.3 Herstart je container

<img src=" https://github.com/user-attachments/assets/4bc6b378-08b6-44a4-905f-061465903552"width="400"/>

***
commando's:

map aanmaken = mkdir mongo-backup

sluit van container = docker-compose down

opstart van container = docker-compose up -d

***


Als je deze commando hebt uitgevoerd zal er zo iets verschenen worden in je Bash

<img src=" https://github.com/user-attachments/assets/2097e395-75a3-43a2-83d7-b289b0f02c5b"width="400"/>

***
3. Ik ga mijn docker-compose.yml aanpassen zodat backup automatisch op mijn computer staat.
https://github.com/user-attachments/assets/17b8a5ad-b070-4f52-beb3-18dc2967c3ff
<img src="https://github.com/user-attachments/assets/17b8a5ad-b070-4f52-beb3-18dc2967c3ff "width="400"/>

***
4. Ik run daarna de volgende commando zodat de backup op mijn computer komt te staan

docker exec -t mongodb-docker mongodump \
  --username root \
  --password example \
  --authenticationDatabase admin \
  --out /data/backup

<img src="https://github.com/user-attachments/assets/b8350db4-cfd9-40dc-9d72-30f11a60e3a0 " width="400"/>

***

Schaalbaarheid
MongoDB is schaalbaar via:

- Verticale schaalbaarheid: dit zorgt er voor dat er meer RAM en CPU word gegeven aan de host

***

## 3.2 Docker Volumes voor Persistente Opslag
standaart slaagt mongodb data op in /data/db. Als je dit niet koppelt aan een volume dan kan je data verliezen zodra de container weer word opgestart

Wat doet volume eigenlijk:
Volume zorgt er voor dat als je een back-up doet dat het naar de juiste folder word verstuurt. Als je dan je container sluit en weer opstart dan gaat er geen data verloren.

Volume definitie in docker-compose.yml

services:
  mongo:
    image: mongo
    restart: always
    ports:
      - 27017:27017
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example
    volumes:
      - mongodb_data:/data/db  # <-- volume hier


Alles wat je in MongoDB opslaat (collections, documenten, users, etc.) blijft bewaard zelfs als je de container verwijdert.

Volume inspecteren
Wil je zien waar Docker het volume heeft opgeslagen?

**_docker volume inspect mongodb_data_**

Of lijst alle volumes:

**_docker volume ls_**

***

# 4.0 Basis Commando's:
Container starten:
**_docker-compose up -d_**

Container stoppen:
**_docker-compose down_**

Controle op actieve container
**_docker ps_**

Map maken voor backup
**_mkdir mongo-backup_**

Backup uitvoeren:

**_docker exec -t mongodb-docker mongodump \_**
  **_--username root \_**
  **_--password example \_**
  **_--authenticationDatabase admin \_**
  **_--out /data/backup_**

Volumes weergeven:
**_docker volume ls_**

Volume inspecteren:
**_docker volume inspect mongodb_data_**

# 5.0 Bronnen:
https://www.codecademy.com/learn/learn-mongodb
https://www.mongodb.com/docs/manual/
https://hub.docker.com/_/mongo
https://www.mongodb.com/docs/manual/tutorial/
https://www.tutorialspoint.com/mongodb/mongodb_create_backup.htm
https://www.youtube.com/watch?v=gFjpv-nZO0U
https://www.youtube.com/watch?v=7PF-GtZ4C94
DockerHub voor Images

- MongoDB: https://hub.docker.com/_/mongo

- Mongo Express: https://hub.docker.com/_/mongo-express


<img src=" " width="400"/>






