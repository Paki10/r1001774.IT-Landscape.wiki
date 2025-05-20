# Content Management System
## 1.0 Wat is CMS?
Een Content Management System (CMS) is een tool waarmee je een website kunt bouwen en deze vervolgens eenvoudig en gemakkelijk zelf kunt aanpassen. Het is dus een systeem waarmee je online content kunt beheren.

Bijvoorbeeld: je kunt berichten en foto’s plaatsen, kleuren aanpassen, enzovoort.

Het belangrijkste is dat je via een dashboard " achter de schermen " blogs en artikelen kunt publiceren.

Het is een vrij eenvoudig systeem om te gebruiken, en voor kleine handelaars of restaurants is het perfect om een website mee op te bouwen.

## 2.0 WordPress
Dit is de CMS dat ik ga gebruiken om mijn kennis te vergaren.

### 2.1 Waarom gebruik ik WordPress?
WordPress is een van de meest populaire Content Management Systemen.
Dit komt doordat WordPress enorm veel thema’s en zeer goede plugins biedt.

Daarnaast gebruik ik het omdat het open source is. WordPress heeft ook een zeer grote community, waardoor je gemakkelijk antwoorden kunt vinden als je ergens vast zit.

Een belangrijke reden waarom WordPress zo’n goed CMS is, is dat je eenvoudig andere applicaties kunt koppelen aan WordPress 

### 2.2 Verschil met andere CMS'en
De reden dat WordPress het meest gebruikte CMS is, is dat je er weinig technische kennis voor nodig hebt.

In vergelijking met CMS’en zoals Drupal, Typo3 en Magento, ligt de technische drempel bij WordPress veel lager. Deze andere systemen zijn moeilijker in gebruik en vereisen een meer diepgaande technische kennis.

### 2.3 Editors

er zijn dus 3 soorteen editors:

1. Gutenberg Editor (Block Editor)
-Default Editor
- Werd geïntroduceerd op 6 december 2018 bij de WordPress versie 5.0
- Blokken : Het werkt met blokken. Elke tekst of afbeelding of video is een blok. Dat je makkelijk kunt aanpassen en verplaatsen.
- Herbruikbaarheid: je kan zelf blokken maken en ze een naam geven en in de categorieën iets kiezen. De grootte en welke lettertype kan je ook bepalen. Je kan deze blokken dan vervolgens hergebruiken als je ze weer nodig hebt.4
- Drag and Drop systeem: je pakt bijvoorbeeld een tekst veld, sleept het op de website dat je hebt en laat het daar vallen. Zo kan je dan daar in iets typen.

2. Classic Editor:

- Oude versie van editen. Je kan het vergelijken met Microsoft Word. 
- Hier heb je wel een klein beetje kennis nodig over HTML en CSS  als je een website wil maken. Bijvoorbeeld je gaat kennis moeten hebben over elementen zoals "div", classes en dan voor de CSS ga je moeten weten wat een display is enz...

3. Page Builders:
- Elementor: Deze tool kan je gebruiken om pagina's te bouwen met nog meer controle dan Gutenberg.

### 2.4 Achterliggende programeertaal en technologie
- De fundamentele code is geschreven met de taal PHP
- PHP runt de pages en laad ze dankzij de data dat is opgeslagen in databases met behulp van mySQL
- Voor de blokken hebben ze HTML gebruikt voor de structuur
-CSS hebben ze gebruikt voor de lay-out
-JavaScript hebben ze gebruikt voor de animaties en interactieve elementen.

# 3.0 Opstart CMS met Docker
## 3.1 Stap voor stap WordPress starten met Docker
### 3.1.1 Aanmaak folder en YML bestand
1. Maak een nieuwe folder aan WordPress-Docker.

<img = "https://github.com/user-attachments/assets/2bb5bfac-492e-49e7-b76f-93ac937fb647) 
2. Open de folder en maak er een YML bestand in

![afbeelding](https://github.com/user-attachments/assets/7f18fa8a-b0bf-4b97-97d0-d89cf8602738)

3. Open je bestand in Visual Studio Code en open je YAML file
- Geef aan welke Docker Compose versie je wilt (beste versie is 3.8)
- Definieer je containers (deze vormen samen je applicatie)
- Reference welke Docker Image gaat gebruikt worden (WordPress en mySQL)
- Geef een poort aan waar op je applicatie gaat runnen
- Environment: geef je container een naam en wachtwoord, ... .
- Volumes: zorgt ervoor dat alle data blijft opgeslagen.
- Dependencies: Zorgt ervoor dat WordPress gaat starten, nadat de database is geladen.
![afbeelding](https://github.com/user-attachments/assets/dc8bc976-5d95-4d5f-a3ee-817f82a6d7bf)
4. Start de container
- Gebruik de commando ** docker-compose up -d ** om je container te starten.
![afbeelding](https://github.com/user-attachments/assets/ccc086fb-3d9a-44f4-ac16-0ba3a540ca79)
5. Zoek de localhost
- Schrijf https://localhost:"jouw poort nummer"
 Bij poorten in je YAML file heb je een poort nummer gegeven. Gberuik deze poort nummer. Je zou dan dit moeten zien.
![afbeelding](https://github.com/user-attachments/assets/a125598e-9c74-47b5-ba23-2d65d341cbdb)

## 3.2 Installatie WordPress
### 3.2.1 Benodigde informatie geven
- Vul je informatie gegevens in.
![afbeelding](https://github.com/user-attachments/assets/ae2bf812-24ca-4e6c-8845-815c0895f436)
### 3.2.2 Meld je aan
- Nadat je alles hebt ingegeven met je jezelf aan en krijg je het volgende te zien.
![afbeelding](https://github.com/user-attachments/assets/7ec2c396-7237-4d33-bb52-1bee9b195168)
### 3.2.3 Ter controle
- Ga naar je Docker dekstop en kijk of je wordpress-docker er staat.
![afbeelding](https://github.com/user-attachments/assets/df0d8e38-17c9-4011-b9af-d1d2300145db)
## 3.3 verwijzing bronnen
Indien je problemen of moeilijkheden had bij de installatie kan je hier een bredere uitleg krijgen.
- voor uitleg over Gutenberg: https://kinsta.com/nl/blog/gutenberg-wordpress-editor/
- Classic Editor: https://www.youtube.com/results?search_query=Classic+editor+wordpress
- Programeer taal: https://elementor.com/blog/programming-language-wordpress/
- Waarom is WordPress? https://www.xel.nl/academy/waarom-wordpress-voordelen-van-wordpress/
- docker-compose.yml file en commando's : https://github.com/docker/awesome-compose/tree/master/wordpress-mysql en https://www.youtube.com/watch?v=gEceSAJI_3s
- hier vind je uitleg over de omgevingsvariabelen: https://hub.docker.com/_/wordpress

# 4.0 CV Shahzeb
## 4.1 Stap per stap uitleg hoe ik mijn CV pagina heb gemaakt
### 4.1.1 Aanmelden
- Als eerste heb ik mezelf aangemeld zodat ik op mijn WordPress Dashboard kon geraken.
![afbeelding](https://github.com/user-attachments/assets/c5a1cb65-6f00-43df-87ce-50473b28cf9d)

### 4.1.2 Pagina maken voor mijn CV.
1. Ik klik op de drie-streepjes in de WordPress Dashboard
2. Ik klik op pagina's
3. Ik klik op pagina Toevoegen
![afbeelding](https://github.com/user-attachments/assets/eeb78c1e-be82-4e16-a104-473b729a6445)
4. Ik geef mijn pagina een titel
![afbeelding](https://github.com/user-attachments/assets/43aab5e7-656c-4a14-b85a-6a2c5471aab4)

5. Ik ga naar plugins en zoek op Astra. Ik doe dit zodat ik een mooi template krijg waarop ik mijn CV website kan bouwen.
![afbeelding](https://github.com/user-attachments/assets/c6905dff-0fea-43f0-add1-9ed389557d89)
6. Als ik wilde editen kwam er constant dat ik Elemntor moest instaleren dus heb ik het gedaan.
![afbeelding](https://github.com/user-attachments/assets/8d9126e3-7b44-41ce-9223-229f387107c1)

7. Ik maak een account op Elementor
![afbeelding](https://github.com/user-attachments/assets/894d197c-8ca1-4ec8-82a0-efe7488d2243)

8. Ik heb mijn wordpress en Elementor gelinkd met elkaar
![afbeelding](https://github.com/user-attachments/assets/4eb40981-2795-4d31-8487-eecd91889305)

9. Ik importeer een template waar op ik kan werken met behulp van de plugins
![afbeelding](https://github.com/user-attachments/assets/94fef1bd-5376-4c78-95a8-3c4fe690873f)

10. Ik pas de typografie aan van de tekst, zodat het mooier lijkt
![afbeelding](https://github.com/user-attachments/assets/0ca8fe2b-444b-443a-ba04-abea21b2982b)

11. Ik heb mijn foto geplaatst en ik ga deze stijlen om het in een perfecte formaat te krijgen
![afbeelding](https://github.com/user-attachments/assets/81a950a2-f98d-4a22-9316-0ff76bc51185)
![afbeelding](https://github.com/user-attachments/assets/c036b06b-2c5d-4e3a-9aad-652c91e4a64d)

12. Ik pas de tekst aan en vertel wat meer over mezelf 
![afbeelding](https://github.com/user-attachments/assets/4ab279b8-0346-43de-bca1-6f17ac596371)

13. Ik vul mijn skill sets in en pas deze perfect aan via de inhoud
![afbeelding](https://github.com/user-attachments/assets/bb2c8673-b881-41d4-8839-5f5882ed8d3b)
14. Mijn sterke punten
- Ik vertel hier over mijn sterke punten.
- Deze pas ik aan door gebruik van de tekst velden
![afbeelding](https://github.com/user-attachments/assets/17b09035-af1c-41fb-8f54-7afb15760541)

14.Vaardigheden
- Ik spreek hier over mijn vaardigheden
- Dit doe ik door op de blokjes te klikken en zo de tekst aan te passen.
![afbeelding](https://github.com/user-attachments/assets/8ba314f7-f1cb-47e3-abf1-79664c370b6b)

15. Werk ervaring
- Ik doe dit 3 keer.
- Ik vertel hier over mijn werkervaring.
- Ik vul dit in via de tekst velden
- Door de afbeelding kiezen, zet ik een foto erbij.
![afbeelding](https://github.com/user-attachments/assets/6d9bb273-4b20-48ca-bfe4-cb921fcb3588)
![afbeelding](https://github.com/user-attachments/assets/a9c06e50-19fc-49a6-ba6c-2e5bb67043af)
![afbeelding](https://github.com/user-attachments/assets/10e8dca3-8b2f-4b56-bf66-ee95c941e18e)

16. Portfolio
- Afbeeldingen erin gezet
- De afbeeldingen hebben te maken met mijn persoonlijkheid
![afbeelding](https://github.com/user-attachments/assets/43ed1b00-ac33-415b-aed2-ee4dc142a760)
![afbeelding](https://github.com/user-attachments/assets/8b378d8d-e01b-4e60-96a3-74938d6a0591)

4.1.3 Eind resultaat CV Shahzeb
![afbeelding](https://github.com/user-attachments/assets/d733887b-d664-4d44-9acb-5206382a6095)
![afbeelding](https://github.com/user-attachments/assets/23d7eb65-9869-4084-9dbf-8e7c9f722ab9)
![afbeelding](https://github.com/user-attachments/assets/4b55eb49-8263-44bf-975a-97322d69c7bf)
![afbeelding](https://github.com/user-attachments/assets/bca915c9-3603-4c08-abbb-b1933dfd932a)
![afbeelding](https://github.com/user-attachments/assets/005cef0c-fa75-491a-b56c-5ab99c2b2ebd)
![afbeelding](https://github.com/user-attachments/assets/53a31efb-3b0e-414a-acdc-e1851f94c9e4)
![afbeelding](https://github.com/user-attachments/assets/1b7111a9-eb5c-44e8-b450-e4a3d74e3f41)


