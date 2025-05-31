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

<img src="https://github.com/user-attachments/assets/2bb5bfac-492e-49e7-b76f-93ac937fb647 " width="400"/>

2. Open de folder en maak er een YML bestand in

<img src="https://github.com/user-attachments/assets/7f18fa8a-b0bf-4b97-97d0-d89cf8602738" width="400"/>

3. Open je bestand in Visual Studio Code en open je YAML file
- Geef aan welke Docker Compose versie je wilt (beste versie is 3.8)
- Definieer je containers (deze vormen samen je applicatie)
- Reference welke Docker Image gaat gebruikt worden (WordPress en mySQL)
- Geef een poort aan waar op je applicatie gaat runnen
- Environment: geef je container een naam en wachtwoord, ... .
- Volumes: zorgt ervoor dat alle data blijft opgeslagen.
- Dependencies: Zorgt ervoor dat WordPress gaat starten, nadat de database is geladen.

<img src="https://github.com/user-attachments/assets/dc8bc976-5d95-4d5f-a3ee-817f82a6d7bf" width="400"/>

4. Start de container
- Gebruik de commando ** docker-compose up -d ** om je container te starten.

<img src="https://github.com/user-attachments/assets/ccc086fb-3d9a-44f4-ac16-0ba3a540ca79" width="400"/>

5. Zoek de localhost
- Schrijf https://localhost:"jouw poort nummer"
 Bij poorten in je YAML file heb je een poort nummer gegeven. Gberuik deze poort nummer. Je zou dan dit moeten zien.

<img src="https://github.com/user-attachments/assets/a125598e-9c74-47b5-ba23-2d65d341cbdb" width="400"/>

## 3.2 Installatie WordPress
### 3.2.1 Benodigde informatie geven
- Vul je informatie gegevens in.

<img src="https://github.com/user-attachments/assets/ae2bf812-24ca-4e6c-8845-815c0895f436" width="400"/>

### 3.2.2 Meld je aan
- Nadat je alles hebt ingegeven met je jezelf aan en krijg je het volgende te zien.

<img src="https://github.com/user-attachments/assets/7ec2c396-7237-4d33-bb52-1bee9b195168" width="400"/>

### 3.2.3 Ter controle
- Ga naar je Docker dekstop en kijk of je wordpress-docker er staat.

<img src="https://github.com/user-attachments/assets/df0d8e38-17c9-4011-b9af-d1d2300145db" width="400"/>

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

<img src="https://github.com/user-attachments/assets/c5a1cb65-6f00-43df-87ce-50473b28cf9d" width="400"/>

### 4.1.2 Pagina maken voor mijn CV.
1. Ik klik op de drie-streepjes in de WordPress Dashboard
2. Ik klik op pagina's
3. Ik klik op pagina Toevoegen

<img src="https://github.com/user-attachments/assets/eeb78c1e-be82-4e16-a104-473b729a6445" width="400"/>

4. Ik geef mijn pagina een titel

<img src="https://github.com/user-attachments/assets/43aab5e7-656c-4a14-b85a-6a2c5471aab4" width="400"/>

5. Ik ga naar plugins en zoek op Astra. Ik doe dit zodat ik een mooi template krijg waarop ik mijn CV website kan bouwen.

<img src="https://github.com/user-attachments/assets/c6905dff-0fea-43f0-add1-9ed389557d89" width="400"/>

6. Als ik wilde editen kwam er constant dat ik Elemntor moest instaleren dus heb ik het gedaan.

<img src="https://github.com/user-attachments/assets/8d9126e3-7b44-41ce-9223-229f387107c1" width="400"/>

7. Ik maak een account op Elementor

<img src="https://github.com/user-attachments/assets/894d197c-8ca1-4ec8-82a0-efe7488d2243" width="400"/>

8. Ik heb mijn wordpress en Elementor gelinkd met elkaar

<img src="https://github.com/user-attachments/assets/4eb40981-2795-4d31-8487-eecd91889305" width="400"/>

9. Ik importeer een template waar op ik kan werken met behulp van de plugins

<img src="https://github.com/user-attachments/assets/94fef1bd-5376-4c78-95a8-3c4fe690873f" width="400"/>

10. Ik pas de typografie aan van de tekst, zodat het mooier lijkt

<img src="https://github.com/user-attachments/assets/0ca8fe2b-444b-443a-ba04-abea21b2982b" width="400"/>

11. Ik heb mijn foto geplaatst en ik ga deze stijlen om het in een perfecte formaat te krijgen

<img src="https://github.com/user-attachments/assets/81a950a2-f98d-4a22-9316-0ff76bc51185" width="400"/>

<img src="https://github.com/user-attachments/assets/c036b06b-2c5d-4e3a-9aad-652c91e4a64d" width="400"/>

12. Ik pas de tekst aan en vertel wat meer over mezelf 

<img src="https://github.com/user-attachments/assets/4ab279b8-0346-43de-bca1-6f17ac596371" width="400"/>

13. Ik vul mijn skill sets in en pas deze perfect aan via de inhoud

<img src="https://github.com/user-attachments/assets/bb2c8673-b881-41d4-8839-5f5882ed8d3b" width="400"/>

14. Mijn sterke punten
- Ik vertel hier over mijn sterke punten.
- Deze pas ik aan door gebruik van de tekst velden

<img src="https://github.com/user-attachments/assets/17b09035-af1c-41fb-8f54-7afb15760541" width="400"/>

14.Vaardigheden
- Ik spreek hier over mijn vaardigheden
- Dit doe ik door op de blokjes te klikken en zo de tekst aan te passen.

<img src="https://github.com/user-attachments/assets/8ba314f7-f1cb-47e3-abf1-79664c370b6b" width="400"/>

15. Werk ervaring
- Ik doe dit 3 keer.
- Ik vertel hier over mijn werkervaring.
- Ik vul dit in via de tekst velden
- Door de afbeelding kiezen, zet ik een foto erbij.

<img src="https://github.com/user-attachments/assets/6d9bb273-4b20-48ca-bfe4-cb921fcb3588" width="400"/>

<img src="https://github.com/user-attachments/assets/a9c06e50-19fc-49a6-ba6c-2e5bb67043af" width="400"/>

<img src="https://github.com/user-attachments/assets/10e8dca3-8b2f-4b56-bf66-ee95c941e18e" width="400"/>

16. Portfolio
- Afbeeldingen erin gezet
- De afbeeldingen hebben te maken met mijn persoonlijkheid

<img src="https://github.com/user-attachments/assets/c4964b19-48a2-4e20-b680-53c97aa61db7" width="400"/>


### 4.1.3 Eind resultaat CV Shahzeb

<img src="https://github.com/user-attachments/assets/d733887b-d664-4d44-9acb-5206382a6095" width="400"/>

<img src="https://github.com/user-attachments/assets/23d7eb65-9869-4084-9dbf-8e7c9f722ab9" width="400"/>

<img src="https://github.com/user-attachments/assets/4b55eb49-8263-44bf-975a-97322d69c7bf" width="400"/>

<img src="https://github.com/user-attachments/assets/bca915c9-3603-4c08-abbb-b1933dfd932a" width="400"/>

<img src="https://github.com/user-attachments/assets/005cef0c-fa75-491a-b56c-5ab99c2b2ebd" width="400"/>

<img src="https://github.com/user-attachments/assets/53a31efb-3b0e-414a-acdc-e1851f94c9e4" width="400"/>


<img src="https://github.com/user-attachments/assets/b8d0c13b-7ce8-4a54-8071-a7109a15cebc" width="400"/>

# 5.0 Bronnen
WordPress: https://wordpress.org/

## 5.1 CMS:
https://www.wix.com/blog/what-is-cms-in-web-design?utm_source=google&utm_medium=cpc&utm_campaign=20954991247^179370294203^search%20-%20us&experiment_id=^^752889407508^&gad_source=1&gad_campaignid=20954991247&gclid=Cj0KCQjw0erBBhDTARIsAKO8iqQq7gtrrwTOvYgFqsyQSfntKtzbK1A7J6CtLKRtQE9nneBCD9FbGYgaArOdEALw_wcB

https://www.youtube.com/watch?v=l9BH23n1MNw

## 5.2 Elementor:
https://www.youtube.com/shorts/cp0gM9QwCsg
https://www.youtube.com/watch?v=A0GRvT_WHaQ
https://www.youtube.com/shorts/keKuutjdmUM
https://www.youtube.com/watch?v=vOFY-b8lIWk
CV Builder: https://www.youtube.com/watch?v=A0GRvT_WHaQ
https://elementor.com/
https://elementor.com/blog/programming-language-wordpress/


## 5.3 Docker verbinden met WordPress
https://www.youtube.com/watch?v=gEceSAJI_3s&t=489s
https://www.youtube.com/shorts/ZgZGGRi0-DQ
https://www.hostinger.com/tutorials/run-docker-wordpress?utm_campaign=Generic-Tutorials-DSA|NT:Se|LO:NL-EN&utm_medium=ppc&gad_source=1&gad_campaignid=20814753590&gclid=Cj0KCQjw0erBBhDTARIsAKO8iqT5BzVluwYHBMSF9l3eIaUZckOgom5acO6BjrZXsmhn2qxtnxqjCTQaAsP4EALw_wcB

