**1. Inleiding tot Docker:**

# Wat is Docker?
 Docker is een open-source platform dat de ontwikkeling, verzending en uitvoering van applicaties in containers mogelijk maakt. Containers zijn lichte, geïsoleerde omgevingen die alle benodigde componenten bevatten om een applicatie te laten draaien, zoals code, runtime, systeemtools en bibliotheken. Dit maakt het mogelijk om applicaties consistent en betrouwbaar uit te voeren, ongeacht de omgeving waarin ze worden ingezet.
# Waarom wordt Docker gebruikt?
* **Consistentie:** Applicaties draaien hetzelfde op elke machine.
* **Efficiëntie:** Containers gebruiken minder bronnen dan virtuele machines.
* **Snellere ontwikkeling en inzet:** Snel opzetten, testen en implementeren.
* **Schaalbaarheid:** Eenvoudig schalen om aan de vraag te voldoen.
**# Belangrijkste concepten van Docker**
* **Containers: **Geïsoleerde omgevingen voor applicaties en afhankelijkheden.
* **Images:** Uitvoerbare pakketten met alles wat nodig is om software te draaien.
* **Dockerfile:** Tekstbestand met instructies om een Docker-image te maken.
* **Docker Hub:** Cloudgebaseerde service om Docker-images op te slaan en te delen.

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
# Image Commando's:
* `docker images`: Geeft een lijst van beschikbare images.
* `docker pull [image_naam]`: Haalt een image op van het Docker Hub-register.
* `docker rmi [image_naam]`: Verwijdert een image van het lokale systeem.
# Container Commando's:
* `docker ps`: Toont alle actieve containers.
* `docker ps -a`: Toont alle containers, zowel actieve als gestopte.
* `docker run [opties] [image_naam] [commando] [args]`: Start een nieuwe container.
* `docker start [container_id] of docker restart [container_id]`: Start of herstart een gestopte container.
* `docker stop [container_id]`: Stopt een draaiende container.
* `docker rm [container_id]`: Verwijdert een container.
* `docker exec [opties] [container_id] [commando] [args]`: Voert een commando uit in een draaiende container.

# Overige Commando's:

* `docker info`: Geeft informatie over het Docker-systeem.
* `docker version`: Geeft de versie van Docker weer.
* `docker network`: Beheert Docker-netwerkconfiguraties.
* `docker volume`: Beheert Docker-datavolumes.

**4. Dockerfile:**
Een Dockerfile is een tekstbestand dat wordt gebruikt om Docker-images te bouwen. Bijvoorbeeld, de volgende Dockerfile bouwt een image met een eenvoudige Flask-webserver.

**5. Docker Compose:**
Docker Compose is een tool waarmee meerdere Docker-containers kunnen worden beheerd met behulp van een enkel configuratiebestand.
Hier is een voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services:
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/ee84fee6-3e59-4b26-83d8-96c783bbbe2d)



