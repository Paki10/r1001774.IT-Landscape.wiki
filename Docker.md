# Docker
##  1. Wat is Docker eigenlijk?

![IT-er_Dockerdenker](https://github.com/user-attachments/assets/7df7da1f-1e9d-407a-8340-c279db1d736a)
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


### 1.2 Docker
Docker is een tool die je kunt vergelijken met VMware, maar dan veel lichter en sneller. In plaats van complete virtuele machines gebruikt Docker containers.

Een container bevat alles wat je nodig hebt om een applicatie te bouwen én te draaien: de code, instellingen, libraries enzovoort.

Opgelet! Anders dan bij een VM, installeer je in Docker geen volledig besturingssysteem.

Stel je werkt aan een project en je collega wil helpen. Het maakt dan niet uit of hij op Windows, macOS of Linux zit – de container werkt overal hetzelfde, zolang Docker geïnstalleerd is.

## 2. Waarom word Docker gebruikt?

Het word gebruikt om Softwarepakketten uit te voeren die 'containers' worden genoemd. ze worden dus uitgevoerd door een kernel van het besturingssysteem en zijn dus lichter dan een VM. Deze containers worden gemaakt van images.  

Docker heeft verschillende voordelen:

- Docker is zeer makkelijk om te verplaatsen:
Je kan je docker eerst testen op een lokale machine voor dat je het effectief op server kan gaan zetten

- Je kan het makkelijk opruimen:
Je kan alles makkelijk verwijderen en deleten, zonder enig probleem.

- Er word niet al te veel gebruikt van je geheugen

- De snelheid word meestal niet beïnvloed. Als je bijvoorbeeld een didactische dekstop gebruikt dus een VM, dan kan het zijn dat het wat trager werkt als vele mensen het tegelijkertijd gebruiken. Bij Docker is dat niet zo. Er kunnen veel mensen het gebruiken en de snelheid blijft hetzelfde.

### 2.1) Containers

![Docker Containers](https://github.com/user-attachments/assets/50e3075f-4461-459d-9e70-6217b50c30dd)


Containers bevatten verschillende onderdelen of programma's, en elk onderdeel heeft een specifieke taak. Alles draait volledig geïsoleerd van elkaar, dus als je iets verwijdert of wijzigt in de ene container, heeft dat geen invloed op de andere.

Zonder Docker zou je applicatie op je eigen machine draaien, met alle risico’s van conflicten en afhankelijkheden. Als iemand anders jouw project wil opstarten, moet hij exact dezelfde setup hebben – en dat is vaak lastig.

Met Docker is dat probleem opgelost. Alles is netjes verpakt en overdraagbaar.


 het zorgt ervoor dat je applicatie veilig, snel en betrouwbaar draait, waar je hem ook inzet.

Wat is het verschil dan tussen Containers en een Virtual Machine?
![1_choU2ZN14HZThwbqRFzlHg](https://github.com/user-attachments/assets/b25953d3-1812-4f2d-8773-c1cf7ebb6f82)

Je kan het zien als een appartement en een huis. een Container kan je vergelijken met een nieuw bouw appartement waar als 90% van je huis is afgemaakt en waar al een deel van de meubels al in zitten. Hiervoor word er geen extra bedrag bij gerekend alles is inclusief in het prijs dat je direct betaald of per maand.

Een VM (Vitrual Machine) kan je vergelijken met een vrijstaand huis. je moet hiervoor alle faciliteiten en nutsvoorzieningen zelf regelen, ook zou je moeten zorgdragen voor tijdig onderhoud van het huis en tuin en alle andere bijzaken. De daadwerkelijke analogie moet hierin nog komen: het enige wat je in feite verlangt is een plaats waar je kan eten, drinken, slapen en je kleren kunt hangen zonder dat je je zorgen hoeft te maken over het onderhoud van het huis, tuin, ... .

Uit dit vergelijking kunnen we de conclusie trekken dat het gebruiken van Docker veel beter en makkelijker is dan het gebruik van VM.

Docker Images vs Docker Container

![docker-vs-docker-container](https://github.com/user-attachments/assets/891c098f-07b8-4c8b-980f-ace07fab6a9a)


Je hebt dit wel vaker gedaan. Stel dat een vriend of vriendin, je een file zil doorsturen, maakt niet uit welke file Hoe ze het meestal doen is ze maken er een zip file van zodat het makkelijk gedownload kan worden in je laptop. In die Zip file zitten verschillende packages, bijvoorbeeld JS, BackEnd, CSS? HTML, ... . Deze kan je dan later gaan unzippen zodat je al de inhoud van de file hebt op je laptop. 

In Docker heb noemen we zulke Zip file **Docker Image**

Docker Image:

- De Docker Image heeft alle packages al, dus je hoeft ze zelf allemaal niet te installeren.
Als je een JS app wilt maken dan heeft het al de bendoigde services zoals node, npm, enz... en het heeft ook een OS laag van Linux. Stel dat je een andere soort application wilt maken, dan kan je nog andere Services gaan toevoegen. 

Een standaard package heet een Docker Image.

Docker Container:

Als je een package hebt dus een Docker Image hebt, als een programeur wil je die package laten runnen zodat je een resultaat kan zien en dus een beeld hebt. Wanneer je een Docker Image laat runnen en de applicatie start, dan maak je een docker container.

Uit 1 image kunnen eer meerdere containers afgevuurd worden.

## 3 Stap - Voor - Stap opstellen en installeren van Docker

## 3.1 Installatie Docker

### 3.1.1 Je surft naar Docker Dekstop op je browser
![afbeelding](https://github.com/user-attachments/assets/7ce9628a-dd7c-4044-b026-9e0ada17d6d9)

### 3.1.2 Je klikt op de juiste link. 
![afbeelding](https://github.com/user-attachments/assets/d19bdf2f-4fa4-4781-9746-5a3de944d86c)
(Ik heb Windows, dus ik installeer het voor windows maar je kan het ook installeren voor Mac en Linux)

### 3.1.3 Installeer Docker
(Het is belangrijk dat je de nieuwste versie van Docker installeert zodat er geen enkel probleem kan zijn tijdens het gebruiken van Docker)
Als alles goed is verlopen verschijnt er in je browser bij downloads zo iets
![afbeelding](https://github.com/user-attachments/assets/b86d3ea9-0342-43d6-8771-d1b6002eba04)

### 3.3.4 Als alles goed is verlopen verschijnt er dit op je scherm
![afbeelding](https://github.com/user-attachments/assets/d6d9443a-f839-4c66-a9ed-ad5fe134aa24)


### 3.3.5 Vervolgens druk je op ja en unpackt hij de files
![afbeelding](https://github.com/user-attachments/assets/7f302856-5695-46b7-a8bc-9bd7715dbc72)

### 3.3.6 Je krijgt ten slotte een succes melding samen met een sluit knopje
![afbeelding](https://github.com/user-attachments/assets/42633308-3e30-4ebb-bcd5-4173122485f6)

### 3.3.7 Normaal zou je dan de Docker Dekstop moeten zien 
![afbeelding](https://github.com/user-attachments/assets/2458119a-78d9-4445-a5f1-f3814586e866)

# 3.3.8 Je Docker Applicatie zou er zo moeten uit zien als je het opent.
![afbeelding](https://github.com/user-attachments/assets/c27cc464-2d6e-4484-b532-e69fb8652b34)

### Ik heb al de turtorial gedaan daarmee dat je het volgende ziet:
- Container ID
- Een Image
- Poorten

