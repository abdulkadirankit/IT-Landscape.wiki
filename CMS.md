# 1. Inleiding tot jouw gekozen CMS:

## Wat is Drupal?

Drupal is een krachtig open-source content management systeem (CMS) dat speciaal is ontworpen voor het beheren van webinhoud en digitale ervaringen. Het wordt vaak gekozen voor grootschalige en complexe websites vanwege zijn robuuste functionaliteiten en flexibiliteit.

## Waarom gekozen:
Drupal is gekozen vanwege zijn kracht, flexibiliteit en aanpasbaarheid. Het is geschikt voor het bouwen van grote en complexe websites en biedt robuuste functionaliteiten die aansluiten bij uiteenlopende behoeften, van blogs tot bedrijfsportalen.

### Belangrijkste Kenmerken:

**Flexibiliteit en Aanpasbaarheid:**  
Drupal is bijzonder flexibel dankzij zijn modulaire structuur. Gebruikers kunnen eenvoudig functies toevoegen of verwijderen en hun websites aanpassen aan specifieke behoeften. Dit maakt Drupal geschikt voor een breed scala aan toepassingen, van eenvoudige blogs tot complexe bedrijfsportalen.

**Gebaseerd op PHP:**  
Drupal is geschreven in PHP, een veelgebruikte programmeertaal voor webontwikkeling. Dit betekent dat het goed integreert met andere PHP-gebaseerde tools en frameworks.

**WYSIWYG Editors:**  
Drupal biedt verschillende WYSIWYG (What You See Is What You Get) editors. Deze editors maken het eenvoudig voor gebruikers om inhoud te creëren en te bewerken zonder technische kennis van codering. Gebruikers kunnen tekst formatteren, afbeeldingen invoegen en lay-outs aanpassen met een visuele interface.

**Gemeenschap en Ondersteuning:**  
Drupal heeft een grote en actieve gemeenschap. Deze gemeenschap bestaat uit ontwikkelaars, ontwerpers, vertalers en gebruikers die samenwerken om Drupal voortdurend te verbeteren. Ze beantwoorden vragen, ontwikkelen nieuwe functies en dragen bij aan de algemene groei van het CMS. Deze actieve betrokkenheid maakt het makkelijker om ondersteuning te vinden en oplossingen voor problemen te ontdekken.

**Populaire Websites die Drupal Gebruiken:**

Veel grote en bekende websites gebruiken Drupal vanwege de betrouwbaarheid en aanpasbaarheid. Enkele voorbeelden zijn:

- **The Economist:** Een internationaal nieuws- en zakenblad.
- **Tesla Motors:** De officiële website van de bekende autofabrikant.
- **Harvard University:** Een van de meest prestigieuze universiteiten ter wereld.
- **Het Witte Huis:** De officiële website van het presidentieel kantoor van de Verenigde Staten.
Deze websites kiezen waarschijnlijk voor Drupal vanwege de krachtige functies, de mogelijkheid om grote hoeveelheden verkeer te verwerken en de ondersteuning van een actieve gemeenschap.

Drupal's combinatie van flexibiliteit, schaalbaarheid en actieve ondersteuning maakt het een uitstekende keuze voor organisaties die op zoek zijn naar een robuuste en aanpasbare CMS-oplossing.


# 2. Opstart-instructies:

1. **Installeer Docker:**

   Zorg ervoor dat Docker geïnstalleerd is op je systeem. Je kunt Docker downloaden en installeren vanaf de officiële Docker website: [Docker Installatie](https://www.docker.com/get-started).

2. **Start de MySQL Database Container:**

   Open een terminal of PowerShell en voer het volgende commando uit om een MySQL container te starten:

   ```bash
   docker run -d --name mysqldatabase -e MYSQL_ROOT_PASSWORD=root mysql:latest

3. Start de Drupal Container:
Na het starten van de MySQL container, voer je het volgende commando uit om de Drupal container te starten:

`docker run -d --name drupalcontainer -p 8080:80 --link mysqldatabase -e MYSQL_DATABASE=drupal -e MYSQL_USER=root -e MYSQL_PASSWORD=root drupal:latest`

4. Toegang tot Drupal:

Ga naar de volgende URL in je webbrowser om toegang te krijgen tot je Drupal installatie: http://localhost:8080/.
Hier kun je beginnen met de installatie en configuratie van Drupal door de stappen in de webinterface te volgen.

## Verwijzing naar bronnen waar je hulp kan vinden bij het opstartproces

**Officiële Drupal Documentatie:**  
De officiële documentatie van Drupal biedt uitgebreide gidsen en referenties voor installatie, configuratie en gebruik: [Drupal Documentation](https://www.drupal.org/documentation).

**Drupal Forums en Gemeenschappen:**  
Drupal heeft actieve forums en gemeenschappen waar je vragen kunt stellen en antwoorden kunt vinden van andere gebruikers: [Drupal Forums](https://www.drupal.org/forum).

**Docker Documentatie:**  
Voor specifieke problemen met Docker, biedt de officiële Docker documentatie gedetailleerde informatie en oplossingen: [Docker Documentation](https://docs.docker.com/).

**Online Tutorials en Blogs:**  
Er zijn veel online tutorials en blogs beschikbaar die stap-voor-stap instructies bieden voor het opzetten van Drupal met Docker.

**Sociale Media, YouTube en Discord-kanalen:**  
Platforms zoals YouTube bieden video-tutorials die je door het proces kunnen leiden. Ook zijn er Discord-kanalen en andere sociale mediaplatforms waar je terecht kunt voor hulp.

Door deze stappen te volgen en de beschikbare bronnen te gebruiken, zou je Drupal succesvol aan de slag moeten kunnen krijgen met Docker.



<img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/2695e3de-359a-4193-b515-90a5e5c4db65" width="500">
<img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/c3b31902-f7c7-4a79-82ed-2e15e7fbb9c1" width="500">
<img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/8fa708e1-a12f-4faa-8a53-4f17a61a9788" width="500">
<img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/114da53c-2b0d-4746-8033-97fc7d97d314" width="500">
<img src="https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/095524bc-5d53-40bd-bb5e-a5b51acb0611" width="500">




**3.Mijn CV Pagina**
* Add content
![Screenshot 2024-04-12 094806](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/297ded72-0305-49cd-8984-435fa699becb)
* Edit Content
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/2d563f2a-e266-4999-b216-563e95e92549)
* Promote content to prompt page en apply to selected items
![Screenshot 2024-04-21 034729](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/3dacb259-8bc3-46cc-8245-82c3a7c0a189)

* Mijn CV pagina
### Jouw CV Pagina

**Stappen om jouw CV pagina te maken:**

1. **Inloggen op je Drupal site:**
   Ga naar de URL waar je Drupal is geïnstalleerd (bijvoorbeeld [http://localhost:8080](http://localhost:8080)) en log in met je beheerdersaccount.

2. **Inhoud toevoegen:**
   Navigeer naar de inhoudssectie van je Drupal dashboard.
   Klik op "Add content" om een nieuw artikel of pagina toe te voegen.

   ![Add Content](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/297ded72-0305-49cd-8984-435fa699becb)

3. **Inhoud bewerken:**
   Selecteer het type inhoud dat je wilt toevoegen (bijvoorbeeld "Article" of "Basic page").
   Vul de velden in met jouw CV informatie, zoals je naam, contactgegevens, opleiding, werkervaring, vaardigheden, enzovoort.

   ![Edit Content](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/2d563f2a-e266-4999-b216-563e95e92549)

4. **Inhoud promoten naar voorpagina:**
   Markeer je CV pagina als "Promote to front page" en "Sticky at top of lists" om ervoor te zorgen dat deze prominent wordt weergegeven op de voorpagina.

   ![Promote Content](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/3dacb259-8bc3-46cc-8245-82c3a7c0a189)

5. **Inhoud opslaan en publiceren:**
   Klik op "Save" om je wijzigingen op te slaan en de pagina te publiceren.

6. **Controleer het eindresultaat:**
   Ga naar de voorpagina van je Drupal site om de gepubliceerde CV pagina te bekijken en te controleren of alle informatie correct is weergegeven en de pagina er professioneel uitziet.

   ![CV Page](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/81b2b2ed-ab47-440a-9909-a9308f400dba)

   ![CV Page](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/31713c21-9685-4ddb-b478-be62b9a68189)







