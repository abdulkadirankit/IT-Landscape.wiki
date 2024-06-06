MongoDB is een documentgeoriënteerde NoSQL-database. In tegenstelling tot traditionele relationele databases worden gegevens opgeslagen in JSON-achtig BSON-formaat (Binary JSON). Dankzij deze structuur kunnen datamodellen flexibel en dynamisch zijn. MongoDB is ontworpen voor toepassingen die grote datasets en hoge verwerkingssnelheden vereisen.
* **Positieve punten:**
1. **Flexibiliteit:** MongoDB kan schema-agnostisch draaien, wat betekent dat u de datastructuur niet vooraf hoeft te bepalen. Dit is ideaal voor dynamische en veranderende datamodellen.
2.** Hoge prestaties:** MongoDB biedt snelle lees- en schrijfbewerkingen door gegevens in het geheugen te bewaren.
3. **Horizontale schaalbaarheid:** Met sharding-ondersteuning kunt u uw database horizontaal schalen en grote datasets beheren.
4. Grote community en documentatie: MongoDB heeft een groot gebruikersbestand en gedetailleerde documentatie.
* **Negatieve punten:**
1. **Gegevensintegriteit:** de ACID-garantie (atomiciteit, consistentie, isolatie, duurzaamheid) is beperkt.
2. **Uitdagingen bij het ontwerpen van schema's:** Hoewel een flexibel schema voordelig is, kunnen gegevensverwarring en prestatieproblemen ontstaan ​​als er geen goed schemaontwerp wordt gemaakt.
3. **Beheer in grote datasets:** Beheer- en onderhoudsproblemen kunnen optreden bij het werken met zeer grote datasets.

* **Hulpbronnen om hulp te krijgen:**
1. **Officiële documentatie:** De officiële documentatie van [MongoDB](https://www.mongodb.com/docs/) bevat gedetailleerde informatie en voorbeelden.
2. **Communityforums:** u kunt vragen stellen en antwoorden krijgen op community-gebaseerde sites zoals Stack Overflow en de eigen forums van MongoDB.
3. **Online cursussen en trainingen:** Er zijn cursussen over MongoDB op platforms zoals Udemy en Coursera.

# Installatie en Configuratie van MongoDB met Docker Compose

**1. Maak een nieuwe directory aan**

`mkdir mongo-express-docker`

`cd mongo-express-docker`
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/0e062156-7630-4c8f-ad8e-e849e92fa89f" width="600"/>
</p>

**2. Open de directory in Visual Studio Code**
`code .`
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/bd163210-1a00-46d9-8e49-08817a196b20" width="600"/>
</p>

**3. Maak een Docker Compose bestand:**
Maak een bestand genaamd "docker-compose.yml" en voeg de volgende inhoud toe:
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/c057bb0a-d93f-4f9c-84b1-b0d55b23e938" width="600"/>
</p>

**4.  Start de Docker containers**
 `docker compose up`

<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/c057bb0a-d93f-4f9c-84b1-b0d55b23e938" width="600"/>
</p>

**5.Toegang tot Mongo Express**

Open je browser en ga naar localhost:8081. Log in met de volgende credentials:

* Gebruikersnaam: root
* Wachtwoord: root
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/be088b76-af92-47b9-85ef-a1ddeaf8e733" width="600"/>
</p>

<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/ecfb54dd-f386-4b1e-9c7a-a09d7233c36f" width="600"/>
</p>

**6. Maak een database en collecties aan**

1. Maak een nieuwe database aan.
* Klik op "Add Database" of "Create Database".
* Voer de naam van de nieuwe database in.
* Klik op "Create".

<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/3bd8bab2-b9cf-4717-afe9-8e5ef10af97a" width="600"/>
</p>

2. Maak nieuwe collecties aan binnen de database.
* Selecteer de zojuist aangemaakte database in de zijbalk.
* Klik op "Create Collection".
* Voer de naam van de collectie in.
* Klik op "Create".

<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/c42a5d0a-fae1-4920-9ae0-e3fa2b884a81" width="600"/>
</p>
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/bf1cba93-9de4-4311-a987-861b058477de" width="600"/>
</p>

3. Database Verwijderen via Mongo Express

**Database Selecteren:**
* Log in op Mongo Express zoals eerder beschreven.
* Selecteer de database die je wilt verwijderen uit de lijst aan de linkerkant

**Database Verwijderen:**

* Klik op "Drop Database" of "Delete Database" in de rechterbovenhoek van het scherm

**Bevestiging:**
Bevestig je actie in het pop-up venster om de database permanent te verwijderen.

<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/15a7ec0a-00cf-4780-b92c-0368c9f66a7a" width="600"/>
</p>
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/84b2aed7-0de6-47e1-aef6-fcaa461d82b2" width="600"/>
</p>

## 7. Database Back-up Maken

Volg de onderstaande stappen om een back-up van je MongoDB database te maken:

Verbind met de Docker container:
`docker exec -it mongodb bash
`

Maak een back-up van de database:

`mongodump --db IT_Landscape --out /backup
`
Kopieer het back-up bestand van de container naar je lokale machine:

`docker cp mongodb:/backup/IT_Landscape "C:/Users/ankit/UCLL/2. Semester/IT Landscape/Opdracht/IT-Landscape/database_backup" `

## 8. Back-up Bestand Toevoegen aan GitHub Repository

Gebruik de onderstaande Git-commando's om het back-up bestand aan je repository toe te voegen en te pushen:
`cd "C:/Users/ankit/UCLL/2. Semester/IT Landscape/Opdracht/IT-Landscape"` ,
`git add .env database_backup db.js server.js`,
`git commit -m "Add MongoDB database backup and other untracked files"`, 
`git push origin main`

## 9. Database Herstellen

Volg de onderstaande stappen om je MongoDB database te herstellen:

Repository klonen:

`git clone https://github.com/yourusername/IT-Landscape.git`
`cd IT-Landscape`

Docker containers starten:

`docker-compose up -d`

* Back-up bestand importeren:
Verbind met de Docker container:

`docker exec -it mongodb bash`

Gebruik het mongorestore commando om het back-up bestand te importeren:

`mongorestore /backup/IT_Landscape`

![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/6f677aff-743d-4f08-a360-37e195046ed7)
