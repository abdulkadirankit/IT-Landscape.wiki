Inleiding tot jouw gekozen CMS:

Drupal is een krachtig open-source content management systeem (CMS) voor het beheren van webinhoud en digitale ervaringen. Het wordt vaak gekozen voor grote en complexe websites.

Een belangrijk kenmerk van Drupal is de flexibiliteit en aanpasbaarheid. Dankzij de modulaire structuur kunnen gebruikers functies toevoegen, verwijderen en hun websites aanpassen aan hun behoeften.

Drupal is gebaseerd op PHP en biedt een reeks editors waarmee gebruikers inhoud kunnen bewerken en beheren. WYSIWYG (What You See Is What You Get) editors maken het vaak gemakkelijk voor gebruikers om inhoud te formatteren zonder kennis van codering.

De gemeenschap achter Drupal is groot en actief. Deze gemeenschap komt samen om vragen van gebruikers te beantwoorden, nieuwe functies te ontwikkelen en bij te dragen aan de algehele ontwikkeling van het CMS.

Veel populaire websites maken gebruik van Drupal. Dit omvat nieuwswebsites, e-commerce platforms, onderwijsinstellingen en overheidswebsites. Voorbeelden hiervan zijn The Economist, Tesla Motors, Harvard University en het Witte Huis. Deze websites kiezen waarschijnlijk voor Drupal vanwege de betrouwbaarheid, aanpasbaarheid en de omvangrijke gemeenschap.

# **Opstart-instructies:**
1. Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.
* Installa-e Docker en Lando
1. Installeer Docker desktop : [docker](hHps://www.docker.com/products/docker-desktop)
2. Open in Windows een Powershell als administrator
3. WSL2 installeren > wsl –-install -d Ubuntu
4. Kies een eenvoudige gebruikersnaam en wachtwoord
5. In Docker Desktop ga je naar Docker Desktop se=ngs > Resources > WSL integraAon >
enable integraAon for your distro. Zorg ervoor dat “Ubuntu” aan staat.
6. In Powershell voer uit > wsl -l -v
7. Controleer dat hier Ubuntu in de lijst staat, aangeduid is als default (prefix met *) en op
versie 2 van WSL staat.
8. Indien je reeds een Ubuntu had staan en/of die nog WSL versie 1 heeG, voer dan het
volgende uit > wsl.exe --set-version Ubuntu 2
9. Eventueel kan je Ubuntu naar de laatste versie upgraden > sudo do-release-upgrade -d
10. Je kan nu een Ubuntu shell openen via Start > Ubuntu.
11. In Ubuntu gaan we Lando nu downloaden > wget [lando](hHps://github.com/lando/lando/releases/download/v3.20.4/lando-x64-v3.20.4.deb)
12. Installeer lando > sudo dpkg -i --ignore-depends=docker-ce lando-x64-v3.20.4.deb
13. Test dit door in Ubuntu “lando” uit te voeren.
14. Vanuit windows verkenner kan je nu aan uw Ubuntu home folder >
\\wsl$\Ubuntu\home\<jouw linux username>
15. Maak hier een map “projects”. 

# **Drupal 9 installatie**
1. Aanmaken van de drupal directory
`mkdir my-first-drupal9-app \
&& cd my-first-drupal9-app \
&& lando init \
--source cwd \
--recipe drupal9 \
--webroot web \
--name my-first-drupal9-app`

![Screenshot 2024-04-11 182553](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/b9f53de8-cc8f-4999-8c5a-51428925cb84)
2. Installeren drupal codebase
`lando composer create-project drupal/recommended-project:9.x tmp && cp -r tmp/..&& rm -rf tmp`

![Screenshot 2024-04-11 182649](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/f7c9b627-2e55-4528-a8f5-fdacced33f58)

3. Lando starten
`lando start`
![Screenshot 2024-04-11 182818](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/487d2af4-9c9a-407f-a186-ae6ca6682f65)

4. Drush installeren
`lando composer require drush/drush`
![Screenshot 2024-04-11 182914](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/2c9700dd-efc1-4fe8-960a-178fbfeac824)

5. Drupal installeren
`lando drush site:install --db-url=mysql://drupal9:drupal9@database/drupal9 -y`
![Screenshot 2024-04-11 182936](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/35915306-7102-4c57-bb9d-d69573a18804)

6. Open de Url : http://localhost:53389

7. Ga je naar de login pagina:
Username: admin
User password:mwriimKm5s
![Screenshot 2024-04-12 092950](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/e509cb49-2635-464b-a7d2-bb9b25294cbf)

# Composer
• Composer is een dependency manager voor PHP (de programmeertaal waarin Drupal
is geschreven), waarmee je de bibliotheken waarvan je project axankelijk is, kunt
managen. In de context van Drupal, wordt Composer gebruikt om Drupal-kernen,
modules, thema's en hun dependencies te beheren en bij te werken.

# Drush
• Drush is een scripAng-interface voor Drupal. Het biedt een reeks tools om
veelvoorkomende administraAeve taken in Drupal te automaAseren, zoals het
updaten van de database, het importeren/exporteren van configuraAebestanden, het
beheren van gebruikers, en het uitvoeren van cron-taken. Bijvoorbeeld ‘drush cr’ om
de cache te clearen.

# Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.
*  Officiële documentatie
*  Forums en Gemeenschappen
*  Docker-documentatie
*  Online tutorials en blogs
*  Sociale media, Youtube en Discord-kanalen

8. Add content

![Screenshot 2024-04-12 094806](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/297ded72-0305-49cd-8984-435fa699becb)
 
9. Mijn CV
![Screenshot 2024-04-11 190354](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/ff93c803-7d69-4910-9947-6c14d5dd492c)
![Screenshot 2024-04-11 190412](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/c7dc6985-e2a0-4082-bd44-862285147fe8)
![Screenshot 2024-04-11 190431](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/1e1c0a25-f301-4b61-bebe-faf2fdb0da38)







