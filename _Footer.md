# Docker Introduction
Welcome to my Docker Introduction

## 1. Inleiding tot Docker
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/ae1dcf0c-57ec-4edf-9a49-7f806222ffea" alt="Docker-Logo" width="150"/>
</p>

### Wat is Docker?
Docker is een open-source platform dat de ontwikkeling, verzending en uitvoering van applicaties in containers mogelijk maakt. Containers zijn lichte, geïsoleerde omgevingen die alle benodigde componenten bevatten om een applicatie te laten draaien, zoals code, runtime, systeemtools en bibliotheken. Dit maakt het mogelijk om applicaties consistent en betrouwbaar uit te voeren, ongeacht de omgeving waarin ze worden ingezet.

### Waarom wordt Docker gebruikt?
* **Consistentie:** Applicaties draaien hetzelfde op elke machine.
* **Efficiëntie:** Containers gebruiken minder bronnen dan virtuele machines.
* **Snellere ontwikkeling en inzet:** Snel opzetten, testen en implementeren.
* **Schaalbaarheid:** Eenvoudig schalen om aan de vraag te voldoen.

### Belangrijkste concepten van Docker
* **Container:** Docker-containers zijn lichtgewicht en draagbare omgevingen die worden gebruikt om applicaties uit te voeren.
* **Images:** Docker-images zijn pakketten die alle bestanden, bibliotheken en andere afhankelijkheden bevatten die nodig zijn om een applicatie uit te voeren. Een afbeelding wordt gebruikt om een of meer containers te starten.
* **Dockerfile:** Dockerfile is een tekstbestand dat wordt gebruikt om Docker-images te bouwen. In het dockerbestand wordt stap voor stap uitgelegd hoe een image moet worden geconfigureerd.
* **Docker Hub:** Docker Hub is een cloudgebaseerde service voor het opslaan, ontdekken en delen van Docker-images. Docker Hub biedt een grote collectie afbeeldingen en stelt gebruikers in staat hun eigen afbeeldingen te delen.

## 2. Installatie-instructies
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/d6d6db53-5543-4662-b036-2969164a885a" alt="instalatie docker" width="400"/>
</p>

### Voor Windows:
### Installatie stappen:
1. Ga naar de [Docker Desktop](https://www.docker.com/products/docker-desktop/) downloadpagina.
2. Maak een account aan als je er nog geen hebt.
3. Download Docker Desktop voor je besturingssysteem.
4. Volg de installatiehandleiding.
5. Start Docker Desktop.

## Aan de slag met Docker - Tutorial
Als je Docker voor de eerste keer gebruikt, is het sterk aanbevolen om de tutorial te volgen.

1. Open Docker Desktop.
2. Als je Docker Desktop opent, zou je dit scherm moeten zien:
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/169570f1-9c41-403e-b351-28d03e34a50f" width="300"/>
</p>

3. Aan de linkerkant heb je een navigatiebalk waar je naar containers, images, volumes of builds kunt gaan.
4. Typ het volgende commando in je terminal:
    ```sh
    docker run -dp 80:80 docker/getting-started
    ```
5. Open je browser en ga naar: [http://localhost/](http://localhost/)
6. Volg de alle stappen
### Voor macOS:
1. Ga naar de [Docker Desktop voor Mac](https://docs.docker.com/desktop/install/mac-install/) downloadpagina.
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/bf6a7bfc-6afe-4ed6-b76d-7c34daea24dd" alt="instalatie docker" width="400"/>
</p>
2. Download het .dmg bestand en open het.
3. Sleep het Docker icoon naar de Applications map.
4. Start Docker Desktop vanuit de Applications map.

### Voor Linux:
1. Open een terminalvenster en voer de volgende commando's uit om Docker te installeren:
    ```sh
    sudo apt update
    sudo apt install docker.io
    ```
2. Controleer of Docker correct is geïnstalleerd door het volgende commando uit te voeren:
    ```sh
    docker –version
    ```

### Hulp en Probleemoplossing:
1. **Docker Community Forums:** De Docker Community is een forum waar gebruikers vragen kunnen stellen en kunnen leren van de ervaringen van andere gebruikers.
2. **Docker-documentatie:** De officiële documentatie van Docker omvat basisconcepten en geavanceerde gebruiksscenario's, te beginnen met de installatie.
3. **Stack Overflow:** U kunt vragen over Docker zoeken en stellen op online communityplatforms zoals Stack Overflow.
4. **Officiële Documentatie:** Bezoek de [Docker Documentation](https://docs.docker.com/) voor uitgebreide installatiegidsen en probleemoplossing.

## 3. Basiscommando's
### Image Commando's:
* `docker images`: Geeft een lijst van beschikbare images.
* `docker pull [image_naam]`: Haalt een image op van het Docker Hub-register.
* `docker rmi [image_naam]`: Verwijdert een image van het lokale systeem.

### Container Commando's:
* `docker ps`: Toont alle actieve containers.
* `docker ps -a`: Toont alle containers, zowel actieve als gestopte.
* `docker run [opties] [image_naam] [commando] [args]`: Start een nieuwe container.
* `docker start [container_id] of docker restart [container_id]`: Start of herstart een gestopte container.
* `docker stop [container_id]`: Stopt een draaiende container.
* `docker rm [container_id]`: Verwijdert een container.
* `docker exec [opties] [container_id] [commando] [args]`: Voert een commando uit in een draaiende container.

### Overige Commando's:
* `docker info`: Geeft informatie over het Docker-systeem.
* `docker version`: Geeft de versie van Docker weer.
* `docker network`: Beheert Docker-netwerkconfiguraties.
* `docker volume`: Beheert Docker-datavolumes.

## 4. Dockerfile
Een Dockerfile is een configureerbaar tekstbestand dat instructies bevat om een Docker-image te maken. Het beschrijft stap voor stap hoe een image moet worden opgebouwd, van de basisimage tot aan de specifieke configuraties en toepassingen die moeten worden geïnstalleerd. Dockerfiles maken het eenvoudig om consistente ontwikkelomgevingen te creëren en te delen.
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/3800e7d1-1a02-49ea-bab0-ddc732232599" width="300"/>
</p>
Door gebruik te maken van Dockerfiles kunnen ontwikkelaars geautomatiseerde en reproduceerbare builds maken, wat zorgt voor efficiëntie en betrouwbaarheid in het ontwikkel- en implementatieproces. Dit helpt om ervoor te zorgen dat de applicatie overal op dezelfde manier draait, ongeacht de onderliggende infrastructuur.
## Hoe gebruik je een Dockerfile?

Om een Dockerfile op je computer te gebruiken, kun je er zelf een maken, er een downloaden uit je repository, of er een kopiëren.

#### Zelf een maken:
De eenvoudigste manier is om een bestand zonder extensie aan te maken met de naam `Dockerfile`. In dit bestand zet je de commando's die je wilt gebruiken.

#### Downloaden:
Om een Dockerfile of repository te klonen, moet je [git](https://gitforwindows.org/) geïnstalleerd hebben. Open daarna je terminal, ga naar de map waar je de repository wilt klonen, en gebruik het commando:

git clone <repository-url>

# Voorbeelden van een Dockerfile
**Als je een teksteditor of code-editor gebruikt om een Dockerfile te openen, zie je bijvoorbeeld het volgende:**
![Screenshot 2024-05-30 174615](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/da9bfa41-5851-43b7-b6a2-8b632f6fc2f8)


**Zodra je een Dockerfile hebt, kun je beginnen met het bouwen van images door het volgende commando te gebruiken:**

`docker build -t mijn-image .
`

## Docker Images & Containers

Welkom bij mijn wiki over Docker Images & Containers.

### 5.Wat is een Docker Image?

Een Docker image is een gestandaardiseerd bestand dat nodig is om applicaties binnen een Docker container te draaien. Het fungeert als een blauwdruk voor het maken van Docker containers, met specifieke instructies over hoe de container moet worden samengesteld. Docker images bevatten alle essentiële componenten zoals applicatiecode, bibliotheken, hulpmiddelen, afhankelijkheden en andere benodigde bestanden.

Docker images zijn opgebouwd uit meerdere lagen. Elke laag bouwt voort op de vorige laag, met toevoegingen of wijzigingen. Wanneer een container wordt gemaakt op basis van een image, wordt er een schrijfbare laag toegevoegd bovenop de bestaande lagen van de image, zodat de gebruiker wijzigingen kan aanbrengen.

Kortom, een Docker image is een kant-en-klaar uitvoerbaar pakket dat alles bevat wat nodig is om een softwaretoepassing te draaien, en dient als de basis voor Docker containers.

### Wat is een Docker Container?

Een Docker container is een lichtgewicht, draagbare en zelfvoorzienende softwareomgeving die alle benodigde componenten bevat om een applicatie te draaien. Containers isoleren de applicatie en afhankelijkheden van het onderliggende systeem, waardoor ze consistent en reproduceerbaar zijn.

Containers draaien als aparte processen op dezelfde machine en delen de kernel van het besturingssysteem met andere containers, terwijl ze tegelijkertijd geïsoleerd blijven in hun eigen gebruikersruimte. Dit zorgt ervoor dat meerdere containers naast elkaar kunnen draaien zonder elkaar te beïnvloeden.

Met Docker containers kun je applicaties op een consistente manier verpakken, waardoor de implementatie en het draaien van applicaties voorspelbaar en betrouwbaar worden. Docker containers kunnen op zowel Linux- als Windows-hosts draaien, zolang de Docker runtime is geïnstalleerd.

### Een Docker Image maken

Je kunt een Docker image op verschillende manieren maken, bijvoorbeeld met behulp van een Dockerfile of vanuit een bestaande container.

#### Met een Dockerfile:
Een Docker image maken met een Dockerfile doe je met het volgende commando:

`docker build -t mijn-image .`

## Vanuit een Container:
Een image maken van een bestaande container doe je met:
`docker commit <container id> mijn-image`
Controleer daarna of de image is gemaakt met:
`docker images`
## Een Docker Image pushen
Om je image naar Docker Hub te pushen, gebruik je:
`docker push mijngebruikersnaam/mijn-image`

Het pushen van images maakt het mogelijk om ze te delen met anderen, samenwerking binnen een team te bevorderen en de implementatie van je applicatie te automatiseren. Dit is ook nuttig bij gegevensverlies of systeemfouten, omdat bijdragers eenvoudig toegang kunnen krijgen tot de images.

## Een Docker Container draaien
Na het bouwen van een image kun je een container draaien met:
`docker run -d -p 8080:3000 mijn-image`

**Als je naar http://localhost:8080 navigeert, stuur je een verzoek naar de Docker container die op poort 3000 draait.**

# 6. Wat is Docker Compose?

Docker Compose is een hulpmiddel waarmee je meerdere Docker containers kunt definiëren en beheren als één enkele applicatie. Het maakt gebruik van een YAML-bestand om de services, netwerken en volumes te configureren die voor je applicatie nodig zijn. Met Docker Compose kun je eenvoudig meerdere containers tegelijkertijd starten, stoppen en beheren.

## Belangrijkste kenmerken van Docker Compose:
* **Services definiëren:** Je kunt alle benodigde services (zoals een webserver, database, cache, enz.) in één YAML-bestand definiëren.
* **Netwerken en volumes:** Eenvoudige configuratie van netwerken en volumes voor communicatie tussen services en persistente opslag.
* **Eenvoudig beheer:** Start en stop alle services met simpele commando's zonder elk commando afzonderlijk te geven.
* **Consistentie:** Identieke configuratie van ontwikkel- en productieomgevingen voor betrouwbare en consistente uitvoering van je applicatie.
## YAML-bestand
Een YAML-bestand (Yet Another Markup Language) wordt gebruikt om configuraties voor Docker Compose op een eenvoudige en leesbare manier te definiëren. In een Docker Compose YAML-bestand kun je de services, netwerken en volumes beschrijven die nodig zijn voor je applicatie.

**Voorbeeld van een YAML-bestand:**
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/815e8b4e-9052-452a-8bc8-b60baefd9d4e)

## Docker Compose Installeren
**Installatie van de Docker Compose plugin**
1. Installeer Docker Desktop:
* Als je Docker Desktop nog niet hebt, installeer het eerst via [install Docker](https://www.docker.com/products/docker-desktop).
Installeer de Compose plugin:

2. Open een terminal en voer de volgende commando's uit om de Compose plugin te installeren:
`sudo apt-get update`
`sudo apt-get install docker-compose-plugin`

3. Controleer de installatie:
* Controleer of Docker Compose correct is geïnstalleerd door het volgende commando uit te voeren:
`docker compose version`

## Docker Compose Inrichten
1. Definieer de services:
* Definieer de verschillende services die je applicatie nodig heeft in het bestand docker-compose.yml.
2. Controleer draaiende containers:
* Controleer of er geen andere exemplaren van de containers draaien. Gebruik het commando docker ps om de containers te lijst en docker rm -f <container id> om ze te verwijderen.

3. Start de applicatie:
* Start de applicatie met het commando: `docker compose up`
* Gebruik de optie -d om de applicatie op de achtergrond te laten draaien: `docker compose up -d`
4. Bekijk de logs: 
* Bekijk de logs om te zien wat er gebeurt met het commando: `docker compose logs -f`
5. Open de applicatie:
* Open je applicatie in de browser door naar http://localhost:<poortnummer> te gaan.

