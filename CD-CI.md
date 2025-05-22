# 1.0 Voor wat staat CI/CD

CI/CD staat voor Continue Integratie(CI) en Continue implementatie/Deployement(CD)

Het ontwikkelen van software kan soms wel complex zijn en traag verlopen. Wij programmeurs hebben dit niet zo graag. CI/CD is niet uitgevonden door één bepaalde persoon maar zijn ontstaan als praktijken binnen de softwareontwikkeling die zich over de tijd hebben ontwikkeld

## 1.1 Wat is dit nu eigenlijk?
CI/CD kan je vergelijken met een oneindige lus.

Vroeger moesten bedrijven  een product programmeren, zelf bouwen, zelf testen en zelf feedback geven. Dit duurde meestal ongeveer 2 uren om te vervoledigen, wat enorm veel tijd in nam. Vandaag de dag willen we steeds simpler en makkelijker werken. Hier komt CI/CD de wereld binnen, die het mogelijk maakt om dit allemaal te doen in 8 minuten


### 1.1.1 Hoe verloopt dit lus?

1. Programmeurs schrijven de code

2. Vervolgens word de code gebouwd of allemaal samen gecompiled

3. Ten derde word de code getest voor bugs en problemen.

4. Het word daarna geïmplementeert en word het gebruik door de werknemers of de klanten zelf

5. Daarna word het werk en code geobserveerd en op basis van wat er word gezien word er feedback gemaakt.

6. Uiteindelijk worden er verbeteringen gemaakt op basis van de feedback dat er werd gegeven.


![afbeelding](https://github.com/user-attachments/assets/d25c5cad-7a8b-4e58-b569-c7c5bbd457b8)

***


### 1.2 Hoe is dit nu mogelijk?

- Continious Integratie: De CI vraagt dat programmeurs code gaan gaan pushen in een gezamenlijke repository verschillende keren in een dag. Al de code die in de repository word gezet, word  nagekeken of geverifieerd door een automatische build. Zo kan de product owner, programmeurs, andere werknemers al in het begin kijken of dat er eventuele fouten zijn.

Er worden verschillende test codes uitgevoerd nadat de code gepusht wordt in een repository in github of gitlab. Deze testen worden gemaakt in de wokflow.  Ik zal er 3 weergeven:

1. Unit testen
2. Validation testen
3. Format testen


***


### 1.3 Waarom zou je CI/CD gebruiken?

Het is veel simpeler en handiger. Het automatiseert werkt en bespaart bedrijven uren veel tijd. Als het niet zou bestaan zouden bedrijven al dit werk handmatig moeten doen. Het detecteert daarnaast heel snel errors en fouten voordat het uberhaupt wordt gereleased. Stel je maar voor dat je code pusht naar miljoenen medewerkers vol met bugs en problemen. Ik denk niet dat ze dat leuk gaan vinden. Daarnaast beschermt het ons van Technische schuld. Technische schuld is een metafoor waarbij problemen in de code of in het ontwerp gelijk wordt gesteld aan financiële schulden, doordat technische onderwerp- of ontwikkelingskeuzes zijn gemaakt voor korte termijn winst met lange termijn gevolgen. 

![afbeelding](https://github.com/user-attachments/assets/096c5372-d9d3-46e9-a4a7-82fd356dae7c)


***


### 1.4 Wat zijn de voordelen van CI/CD?
1. De tijd om een cyclus te vervoledigen verloopt sneller
2. Tevreden werknemers. Je werknemers gaan minder werk moeten doen en kunnen sneller een project afronden, wat gaat zorgen voor tevreden werknemers en een toename in cijfers.
3. Maakt sneller geld voor bedrijven, code die door een pipeline runt en in productie maakt geld, dan een code die ergens in een harde schijf zit.

2.0 Opzetten CI/CD Pipeline

2.1 Ik maak eerst een map aan.
![afbeelding](https://github.com/user-attachments/assets/efb8e034-de1e-4c7b-b683-00486aec87bc)

2.2 Deze map ga ik openen in VS Code ik ga de volgende files aanmaken:
- Dockerfile
- app.js
package.json
.github/workflows/ docker-image.yml

![afbeelding](https://github.com/user-attachments/assets/8ee6393f-ff77-4759-a342-2f407bcc3ed0)



