#** Inleiding tot jouw gekozen CMS:**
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




