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

1. Maak een nieuwe directory aan

`mkdir mongo-express-docker`
`cd mongo-express-docker`
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/0e062156-7630-4c8f-ad8e-e849e92fa89f" width="300"/>
</p>

2. Open de directory in Visual Studio Code
`code .`
<p align="center">
  <img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/bd163210-1a00-46d9-8e49-08817a196b20" width="300"/>
</p>

* `docker compose up`
![3](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/c057bb0a-d93f-4f9c-84b1-b0d55b23e938)

* Ga naar [localhost8082](http://localhost:8002/) en gebruikersnaam en wachtwoord invoeren.
![Screenshot 2024-05-23 141416](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/be088b76-af92-47b9-85ef-a1ddeaf8e733)


* user name: root
* password : root
![4](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/ecfb54dd-f386-4b1e-9c7a-a09d7233c36f)

* Create Database
![Screenshot 2024-04-21 021710](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/3bd8bab2-b9cf-4717-afe9-8e5ef10af97a)

* Create Collections
![Screenshot 2024-04-21 022044](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/c42a5d0a-fae1-4920-9ae0-e3fa2b884a81)

![Screenshot 2024-04-21 022127](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/bf1cba93-9de4-4311-a987-861b058477de)
![Screenshot 2024-04-21 022139](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/15a7ec0a-00cf-4780-b92c-0368c9f66a7a)
![Screenshot 2024-04-21 022205](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/84b2aed7-0de6-47e1-aef6-fcaa461d82b2)






