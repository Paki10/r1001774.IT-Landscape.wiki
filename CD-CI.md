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


### 1.1.2 Hoe is dit nu mogelijk?

- Continious Integratie: De CI vraagt dat programmeurs code gaan gaan pushen in een gezamenlijke repository verschillende keren in een dag. Al de code die in de repository word gezet, word  nagekeken of geverifieerd door een automatische build. Zo kan de product owner, programmeurs, andere werknemers al in het begin kijken of dat er eventuele fouten zijn.

Er worden verschillende test codes uitgevoerd nadat de code gepusht wordt in een repository in github of gitlab. Deze testen worden gemaakt in de wokflow.  Ik zal er 3 weergeven:

1. Unit testen
2. Validation testen
3. Format testen


***


### 1.1.3 Waarom zou je CI/CD gebruiken?

Het is veel simpeler en handiger. Het automatiseert werkt en bespaart bedrijven uren veel tijd. Als het niet zou bestaan zouden bedrijven al dit werk handmatig moeten doen. Het detecteert daarnaast heel snel errors en fouten voordat het uberhaupt wordt gereleased. Stel je maar voor dat je code pusht naar miljoenen medewerkers vol met bugs en problemen. Ik denk niet dat ze dat leuk gaan vinden. Daarnaast beschermt het ons van Technische schuld. Technische schuld is een metafoor waarbij problemen in de code of in het ontwerp gelijk wordt gesteld aan financiële schulden, doordat technische onderwerp- of ontwikkelingskeuzes zijn gemaakt voor korte termijn winst met lange termijn gevolgen. 

![afbeelding](https://github.com/user-attachments/assets/096c5372-d9d3-46e9-a4a7-82fd356dae7c)


***


### 1.1.4 Wat zijn de voordelen van CI/CD?
1. De tijd om een cyclus te vervoledigen verloopt sneller
2. Tevreden werknemers. Je werknemers gaan minder werk moeten doen en kunnen sneller een project afronden, wat gaat zorgen voor tevreden werknemers en een toename in cijfers.
3. Maakt sneller geld voor bedrijven, code die door een pipeline runt en in productie maakt geld, dan een code die ergens in een harde schijf zit.

# 2.0 Opzetten CI/CD Pipeline

## 2.1 Ik maak eerst een map aan.

<img src="https://github.com/user-attachments/assets/efb8e034-de1e-4c7b-b683-00486aec87bc" width="600"/>


## 2.2 Opening map
### Deze map ga ik openen in VS Code en ik ga de volgende files aanmaken:
- Dockerfile
- app.js
- package.json
- .github/workflows/ docker-image.yml

<img src="https://github.com/user-attachments/assets/8ee6393f-ff77-4759-a342-2f407bcc3ed0" width="600"/>



***

## 2.3 App.js en localhost

Vervolgens ga ik de app.js file gaan vullen. Dit code gaat een node.js webserver aanmaken met poort 4586. Als ik dat ga op zoeken op mijn browser met localhost dan kan ik er op. Indien het loopt en werkt krijg ik mijn rest tekst te lezen.


<img src="https://github.com/user-attachments/assets/e81443e4-5886-49cb-93ce-6f26d2abaf9b" width="600"/>


***


## 2.4 node.js en dependencies
Hier ga ik in de dockerfile een code schrijven dat een node.js docker image dat opgestart gaat worden , dependencies installeert en draait op poort 4586

<img src="https://github.com/user-attachments/assets/d91d550f-416b-4d6d-ac63-aee7dfde8f2d" width="600"/>


***


## 2.5 Ik maak de dependencies en package.json aan

Dit gebeurd door npm install-y

<img src="https://github.com/user-attachments/assets/460385f7-2153-436e-bc73-c65e59dab523" width="600"/>


## 2.6 repo en data inisalisatie

Ik ga een repository gaan initialiseren en de gemaakte data er in gaan steken(pushen).

<img src="https://github.com/user-attachments/assets/6f4ccf6a-bfa6-4c65-8305-ad825353fa18" width="600"/>

***


## 2.7 branch master -> main

Soms kan het gebeuren dat het bij het pushen problemen kan veroorzaken, dus dan kan je van branch veranderen en uiteindelijk wanneer de project helemaal is kan je  de branches mergen voor de gehele applicatie om master te zetten. Ik heb de branch veranderd van master naar main, omdat het anders niet wilde pushen. 

<img src="https://github.com/user-attachments/assets/7094b824-462f-4afe-b2be-484fad8cfda7" width="600"/>
***


## 2.8 folder aanmaken + GitHub Action
Vervolgens ga ik een folder aanmaken in een  repository en deze repository gaan linken aan mijn GitHub Action.

deze code zorgt er voor dat Github automatisch een Docker image aanmaakt en het pusht naar mijn Github Container.

<img src="https://github.com/user-attachments/assets/c4aff511-37d0-485b-a652-92d58ad77e62" width="600"/>


***


## 2.9 einde CD/CI

Als alles goed verlopen is moet je ten slotte gewoon een git push doen en dan moet je dit zien in je github repo.


<img src="https://github.com/user-attachments/assets/974f2397-ffaa-43e5-88c4-8281088e0a4d" width="600"/>

***


Dit is de link naar de apparte repo dat ik heb gemaakt
https://github.com/Paki10/CI-CD-Pipeline.git


***


# 3.0 De bronnen dat ik heb gebruikt:

https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images


***


https://www.google.com/search?client=firefox-b-d&q=Github+Pipeline+maken+met+Docker#fpstate=ive&vld=cid:fea38058,vid:6Roj4l4MdtE,st:0

***

https://www.youtube.com/watch?v=M4CXOocovZ4


***
https://www.redhat.com/en/topics/devops/what-is-ci-cd

***
https://www.blackduck.com/glossary/what-is-cicd.html

***
https://asana.com/nl/resources/technical-debt

***
https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/

***
https://docs.github.com/en/actions/publishing-packages/publishing-docker-images

***
https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions