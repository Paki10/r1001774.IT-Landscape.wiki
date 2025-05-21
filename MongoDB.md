# 1.0 MongoDB

## 1.1 Inleiding tot MongoDB

### 1.1.1 Wat is MongoDB?
MongoDB is een database Management System (DBMS) dat werkt met documenten in plaats van tabellen. Het is een document-gebaseerde NoSQL-databank, ideaal voor flexibele datastructuren. Grote bedrijven zoals **EA, Adobe** en **Facebook** maken hier gebruik van.

### 1.1.2 Wat betekent NoSQL?
NoSQL staat voor "Not Only Structured Query Language". Het werkt zonder tabellen of kolommen en gebruikt in plaats daarvan objecten of documenten.



### Voorbeeld SQL versus NoSQL

**SQL** (relationeel):
Je hebt een tabel "Persoon" met kolommen zoals ID, Naam, Achternaam, Leeftijd:

<img src="https://github.com/user-attachments/assets/6b7fa17f-a66b-4562-99f7-e069b1e72ce0" width="400"/>

**NoSQL** (document-gebaseerd):

{
  "naam": "Shahzeb",
  "leeftijd": 25,
  "stad": "Tienen"
}

In de voorbeeld zie je maar 1 document van "Shahzeb", maar stel dat je heel mijn gezin zou pakken dus mijn zussen, mama en papa en daar ook van elk een document zou maken, dan zouden we al de documenten samen een collectie noemen want we horen bij elkaar. Je zou deze collectie dan Shahzeb's familie collectie kunnen noemen. Zo kan je 1000de collecties maken van leerkrachten tot top clubs.  

# 2.0 Start MongoDB met Docker en beheer MongoDB
## 2.1 Docker Compose bestand
###  2.1.1 We starten MongoDB met behulp van een docker-compose.yml:

<img src="https://github.com/user-attachments/assets/04cbccba-a865-47f7-a148-26e53a3e5e76" width="400"/> 

<img src="https://github.com/user-attachments/assets/e1bcf802-4349-41d0-a28f-eb2714113ef6" width="400"/>

- Container opstarten met behulp van de commando: 

**_docker-compose up -d_**

<img src="https://github.com/user-attachments/assets/6db1fd81-6dc3-4356-bac7-628fa9448029" width="400"/>

- Mongo Express openen
Open de URL op je browser volgens de poort in je docker-compose.yml:

<img src="https://github.com/user-attachments/assets/5200c9be-a265-46a2-ae9c-aa0b54d74843" width="400"/>

2.2 Verbinden in Visual Studio Code

Installeer de MongoDB-extensie in VS Code:

<img src="https://github.com/user-attachments/assets/f99b64b6-073a-4826-ba81-00898d51344b" width="400"/>

Bij verbindingsfout: extra poort toevoegen

<img src="https://github.com/user-attachments/assets/a80a0474-c8bc-4eec-93ff-98e5801168af" width="400"/>

Maak verbinding:
<img src="https://github.com/user-attachments/assets/29bb7508-8e4e-4dea-ae15-032b986f506d" width="400"/>

<img src="https://github.com/user-attachments/assets/113192ff-dda8-4a04-bf64-3df2e3742723" width="400"/>

<img src="https://github.com/user-attachments/assets/a4faf6ce-e405-482a-a420-d65ad5d1c06a" width="400"/>

Authenticatie (gebruikersnaam/wachtwoord uit je yml):

<img src="https://github.com/user-attachments/assets/2f7d6a8c-6801-4338-8fb9-8d97a492ee0c" width="400"/>

Na verbinding zie je dit:

<img src="https://github.com/user-attachments/assets/51d36eda-acd5-4530-820e-8cfa0aa27bcb" width="400"/>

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


Resultaat:
<img src="https://github.com/user-attachments/assets/3def601b-e729-4332-a4ff-a586626c900d" width="400"/>



# 3.0 beheer Software installatie




<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>
<img src=" " width="400"/>





