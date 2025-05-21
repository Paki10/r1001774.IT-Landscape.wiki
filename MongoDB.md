# 1.0 MongoDB
## 1.1 Uitleg MongoDB
### 1.1.1 Wat is MongoDB?
Mongo DB is een database Management System. Het is een document databank dat gebruik maakt van een NoSQL formaat. Vele bedrijven grote bedrijven zoals EA, Adobe, Facebook maken gebruik van MongoDB.
 
### 1.1.2 Wat betekent NoSQL?
NoSQL staat voor "Not Only Structured Query Language". Dit werkt op dezelfde manier als een SQL maar dan zonder tabellen, kolommen enz... . In plaats van tabellen en kolommen te gebruiken, gebruik je bij NoSQL eigenlijk objecten.

SQL:
- Je hebt een tabel "Persoon" met kolommen zoals ID, Naam, Achternaam, Leeftijd.
![afbeelding](https://github.com/user-attachments/assets/6b7fa17f-a66b-4562-99f7-e069b1e72ce0)


NoSQL:
- Je gebruikt een object met velden zoals naam, leeftijd, stad, enz., en dan geef je al die velden een waarde dus een value.
 bijvoorbeeld: 

{
"naam" = "Shahzeb"
"leeftijd" = 25
"stad" = "Tienen"
}

In de voorbeeld zie je maar 1 document van "Shahzeb", maar stel dat je heel mijn gezin zou pakken dus mijn zussen, mama en papa en daar ook van elk een document zou maken, dan zouden we al de documenten samen een collectie noemen want we horen bij elkaar. Je zou deze collectie dan Shahzeb's familie collectie kunnen noemen. Zo kan je 1000de collecties maken van leerkrachten tot top clubs.  

## 2.0 Start MongoDB met Docker en Beheer MongoDB
- Als eerste ga ik natuurlijk MongoDB laten opstarten met behulp van docker-compose.yml.
<img src="https://github.com/user-attachments/assets/04cbccba-a865-47f7-a148-26e53a3e5e76" width="400"/>

<img src=" https://github.com/user-attachments/assets/e1bcf802-4349-41d0-a28f-eb2714113ef6" width="400"/>

- Ik start de container dan op met de volgende commando
_**docker-compose up -d**_

<img src="https://github.com/user-attachments/assets/6db1fd81-6dc3-4356-bac7-628fa9448029" width="400"/>

- Zoek op je browser de gegeven localhost in je docker-compose.yml


<img src=" https://github.com/user-attachments/assets/5200c9be-a265-46a2-ae9c-aa0b54d74843 " width="400"/>

Connectie met database

Ik installeer de extensie MongoDB op VS code
![afbeelding](https://github.com/user-attachments/assets/f99b64b6-073a-4826-ba81-00898d51344b)

Er was een error dus heb ik mijn yml file moeten aanpassen. Ik kon geen connectie maken bij de database dus heb een extra poort aangemaakt
![afbeelding](https://github.com/user-attachments/assets/a80a0474-c8bc-4eec-93ff-98e5801168af)


Ik klik op de blaadje dat er te voorschijn komt zodat ik een connectie kan opstellen
![afbeelding](https://github.com/user-attachments/assets/29bb7508-8e4e-4dea-ae15-032b986f506d)

Dan zie je een connection string en een connection settings, klik op connection settings 
![afbeelding](https://github.com/user-attachments/assets/113192ff-dda8-4a04-bf64-3df2e3742723)

Normaal zou de juiste localhost daar al staan.
Als hij er niet staat dan ga je terug kijken in je yml file waar je de localhost heb aangegeven.
Ten slotte verbind je met de database 
![afbeelding](https://github.com/user-attachments/assets/a4faf6ce-e405-482a-a420-d65ad5d1c06a)

### Probleemoplossing

- Normaal zou de juiste localhost daar al staan.
Als hij er niet staat dan ga je terug kijken in je yml file waar je de localhost heb aangegeven.

-Stel dat het nogsteeds niet connecteert, dan kan je bij Authentication jou gebruikersnaam en wachtwoord geven die je ook in je yml hebt gegeven.
<img src="https://github.com/user-attachments/assets/2f7d6a8c-6801-4338-8fb9-8d97a492ee0c" width="400"/>

- Als je database verbonden is dan zie je zo iets
![afbeelding](https://github.com/user-attachments/assets/51d36eda-acd5-4530-820e-8cfa0aa27bcb)


- Voor mensen die makkelijker met JavaScript kunnen werken hebben geluk!
Als je jou database opent en op de localhost gaat staan in je VS Code en een rechter muis klik doet verschijnt er "add database". Dit gaat er dus voor zorgen dat je jou mongoDB database kan gaan beheren met Java Script 
![afbeelding](https://github.com/user-attachments/assets/ce9c9c0b-6e59-4a6c-b029-4454d5450814)

- Ik vond het makkelijker met JavaScript te werken dus deed ik dat.
1. Ik maakte een nieuwe database aan en een collection name met de volgende commando's:

const database = 'paki'
const collectionName = 'Hazoor'

2. Nadien heb ik een array gemaakt met de voornaam en achternaam van football spelers en voeg ze toe als 1 opdracht.
- Ik doe dit met de volgende commando's:
- hier staan de objects in = **_const hazoor []_**
- Zorgt er voor dat meerdere documenten tegelijk worden gevoegd als 1 opdracht = _**collection.insermany(hazoor)**_

- is een commando dat de gevoegde objecten gaat opzoeken. = _**collection.find()**_

<img src=" 
https://github.com/user-attachments/assets/3def601b-e729-4332-a4ff-a586626c900d
 " width="400"/>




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





