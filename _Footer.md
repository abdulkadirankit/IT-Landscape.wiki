**1. Inleiding tot Docker:**

 Docker is een containerisatieplatform dat wordt gebruikt om softwareapplicaties snel te implementeren, te verpakken en uit te voeren. Docker-containers bieden een lichtgewicht en draagbare omgeving die alle noodzakelijke afhankelijkheden bevat om applicaties onafhankelijk uit te voeren. Docker wordt veel gebruikt om consistentie in ontwikkel-, test- en productieomgevingen te garanderen.

> Basisconcepten van Docker:
 Docker-containers zijn lichtgewicht en draagbare omgevingen die worden gebruikt om applicaties uit te voeren.
* Images : Docker-images zijn pakketten die alle bestanden, bibliotheken en andere afhankelijkheden bevatten die nodig zijn om een applicatie uit te voeren. Een afbeelding wordt gebruikt om een of meer containers te starten.
* Dockerfile: Dockerfile is een tekstbestand dat wordt gebruikt om Docker-images te bouwen. In het dockerbestand wordt stap voor stap uitgelegd hoe een image moet worden geconfigureerd.
* Docker Hub: Docker Hub is een cloudgebaseerde service voor het opslaan, ontdekken en delen van Docker-images. Docker Hub biedt een grote collectie afbeeldingen en stelt gebruikers in staat hun eigen afbeeldingen te delen.

**2. Installatie-instructies:**

> 
 *   Voor Windows:
  1.	Download de Docker Desktop-applicatie hier.
  2.	Voer het gedownloade bestand uit om de installatiewizard te starten.
  3.	Start na voltooiing de Docker Desktop-applicatie

 *   Voor macOS:
  1.	Download de Docker Desktop-applicatie hier.
  2.	Dubbelklik op het gedownloade bestand om de installatie te starten.
  3.	Start na voltooiing de Docker Desktop-applicatie.

 *   Voor Linux:
  1. Open een terminalvenster en voer de volgende commando's uit om Docker te installeren:
  2. sudo apt update
  3. sudo apt install docker.io
  4. Controleer of Docker correct is geïnstalleerd door het volgende commando uit te voeren:
     `docker –version`
> Hulp en Probleemoplossing:
  1. Docker Community Forums: De Docker Community is een forum waar gebruikers vragen kunnen stellen en kunnen leren van de ervaringen van andere 
     gebruikers.
  2. Docker-documentatie: de officiële documentatie van Docker omvat basisconcepten en geavanceerde gebruiksscenario's, te beginnen met de installatie.
     Stack Overflow: U kunt vragen over Docker zoeken en stellen op online communityplatforms zoals Stack Overflow.

**3. Basiscommando's:**
> docker run: `docker run -it ubuntu:latest`
Wordt gebruikt om Docker-containers te starten. Bijvoorbeeld:
`docker run ubuntu`
> docker build
Wordt gebruikt om Docker-images te bouwen. Bijvoorbeeld:
`docker build -t myapp .`
> docker ps:
Geeft een lijst weer van actieve Docker-containers.
Bijvoorbeeld:
`docker ps`
> docker images:
Geeft een lijst weer van lokaal opgeslagen Docker-images. Bijvoorbeeld:
`docker images`

**4. Dockerfile:**
Een Dockerfile is een tekstbestand dat wordt gebruikt om Docker-images te bouwen. Bijvoorbeeld, de volgende Dockerfile bouwt een image met een eenvoudige Flask-webserver.

**5. Docker Compose:**
Docker Compose is een tool waarmee meerdere Docker-containers kunnen worden beheerd met behulp van een enkel configuratiebestand.


