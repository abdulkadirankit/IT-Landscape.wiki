### CI/CD Wat is het?
![CI-CD](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/ebff2be5-14f0-4a30-8d9c-b651274f8704)

CI/CD (Continuous Integration/Continuous Delivery/Continuous Deployment) is een toepassing die wordt gebruikt om softwareontwikkelingsprocessen te automatiseren en te versnellen. CI/CD heeft als doel de samenwerking tussen ontwikkelings- en operationele teams te verbeteren en het leveringsproces van software te optimaliseren. De belangrijkste componenten van CI/CD zijn:

#### Continuous Integration (CI)
**Doel:** Zorgt ervoor dat ontwikkelaars regelmatig kleine codewijzigingen doorvoeren en deze voortdurend integreren.

**Toepassingen:** Elke codewijziging wordt automatisch getest en gebouwd wanneer deze wordt samengevoegd.

**Voordelen:** Vroege detectie van fouten, minimalisatie van integratieproblemen, verbetering van de codekwaliteit.

#### Continuous Delivery (CD)
**Doel:** Bovenop CI-processen ervoor zorgen dat code altijd klaar is om in productie te worden genomen.

**Toepassingen:** Na automatische test- en buildprocessen wordt de code met handmatige goedkeuring in productie genomen.

**Voordelen:** Frequente en veilige releases, hoge kwaliteitsnormen, flexibele releasebeheer.

#### Continuous Deployment (CD)
**Doel:** Een stap verder dan Continuous Delivery, waarbij elke wijziging automatisch in productie wordt genomen.

**Toepassingen:** Codewijzigingen worden na automatische test- en buildprocessen direct in productie genomen.

**Voordelen:** De snelste feedbackcyclus, hoge betrouwbaarheid, volledige automatisering.

### Gebruiksgebieden
- **Webapplicaties:** Projecten die frequente updates en voortdurende integratie vereisen.
- **Mobiele Applicaties:** Voor snelle releases en vroege foutdetectie.
- **Microservices Architecturen:** Voor het onafhankelijk bijwerken en integreren van elke service.
- **IoT-apparaten:** Apparaten die voortdurende software-updates vereisen.

### Voordelen
- **Snellere Ontwikkeling en Levering:** Codewijzigingen worden snel in productie genomen.
- **Kwaliteitsverbetering:** Vroege detectie van fouten door automatische tests.
- **Minder Risico:** Kleinere en frequentere updates verminderen het risico.
- **Team Samenwerking:** Verbeterde samenwerking tussen ontwikkelaars en operationele teams.

### Uitdagingen
- **Complexiteit:** Het opzetten en beheren van CI/CD-processen kan complex zijn.
- **Culturele Verandering:** Het kan tijd kosten voor teams om deze nieuwe manier van werken te omarmen.
- **Kosten voor Hulpmiddelen en Infrastructuur:** De kosten van CI/CD-hulpmiddelen en infrastructuur kunnen hoog zijn.
- **Aanpassingsvereisten:** Processen moeten mogelijk worden aangepast voor verschillende projecten en behoeften.

### Hulp en Ondersteuning
- **Documentatie en Handleidingen:** Officiële documentatie van hulpmiddelen en platforms (bijv. Docker en GitHub Actions).
- **Gemeenschappen en Fora:** Stack Overflow, Reddit, GitHub-gemeenschappen.
- **Trainingen en Cursussen:** CI/CD-trainingen op platforms zoals Udemy, Coursera.
- **Professionele Ondersteuning:** Ondersteuningsdiensten aangeboden door de providers van CI/CD-hulpmiddelen.

## Een Docker-image maken

### 1. Docker Installeren
Als [Docker](https://docs.docker.com/engine/install/) niet is geïnstalleerd, installeer het dan.

### 2. Voorbeeld-Node.js-toepassing Klonen
Maak een GitHub repository en kloon de voorbeeld-Node.js-toepassing:


`git clone https://github.com/docker/getting-started-app.git`
`cd getting-started-app`

![Screenshot 2024-06-01 091525](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/205b668c-2abb-41ce-9922-4710f6a7943b)

### 3. Dockerbestand Maken
#### Voor Windows (PowerShell)
Gebruik het volgende commando om een nieuw Dockerbestand te maken:

`New-Item -Path . -Name "Dockerfile" -ItemType "file"`

![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/24a9b425-3aa3-472a-a0af-2d0765f7ea60)

### 4. Dockerfile-inhoud Toevoegen
Vervolgens openen we de Kladblok-pagina en voegen de volgende code toe en slaan deze op (Ctrl + S):

```Dockerfile
# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
````
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/577c374c-671d-4724-808f-a0f9b0f770f6)

## De Docker-image maken en uitvoeren

### 1. Docker-image Maken

Voer de volgende opdracht uit om de Docker-installatiekopie te maken:

```bash
docker build -t getting-started .
```
## 2. Docker-image Uitvoeren

Gebruik de volgende opdracht om de Docker-installatiekopie uit te voeren:

```bash
docker run -dp 127.0.0.1:3000:3000 getting-started
```
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/3067cb18-6803-468f-a89f-1b027e0c5bbd)
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/563e8845-1730-4f6e-b943-6122f835d6c8)

### 3. Applicatie Verifiëren

Controleer of de app werkt door vanuit uw browser naar [http://localhost:3000](http://localhost:3000) te gaan.

![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/7288b39f-795f-4e66-86db-440788127e7c)

## GitHub Actions Gebruikend een CI/CD Pipeline Opzetten

### 1. GitHub Actions Workflow Bestanden Aanmaken

#### Stap 1.1: .github/workflows Directory Aanmaken

Maak een `.github` directory in de hoofdmap van uw project. Maak binnen deze directory een subdirectory genaamd `workflows`.
Deze directories zullen de GitHub Actions workflow bestanden bevatten.

**Commando:**

```bash
mkdir -p .github/workflows
```
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/53662e73-2d13-4922-9dc0-202da36e0e0f)

#### Stap 1.2: docker-image.yml Bestanden Aanmaken

Maak binnen de `.github/workflows` directory een bestand genaamd `docker-image.yml`.

**Commando:**

```powershell
New-Item -Path .github/workflows -Name "docker-image.yml" -ItemType "file"
```
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/2645cfc9-27b5-49ba-aad9-1777019bebea)

### 2. Workflow Bestanden Toevoegen

#### Stap 2.1: docker-image.yml Bestand Bewerken

Open het `docker-image.yml` bestand en voeg de volgende inhoud toe:
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/dc317dfc-6c89-42ff-9a97-bf7e9bf76208)


```yaml
name: Publish Docker image

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write
      actions: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v1
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v2
        with:
          context: .
          tags: ghcr.io/abdulkadirankit/ci-cd/getting-started:latest
          push: true

```
Deze inhoud creëert onze Docker-image en creëert een pijplijn die deze naar de GitHub Container Registry pusht met behulp van GitHub Actions.
### 3. Bestanden Opslaan en Committen

#### Stap 3.1: docker-image.yml Bestanden Opslaan
Sla het `docker-image.yml` bestand op in de `.github/workflows/` directory.

## Allereerst moeten we een nieuwe repository op Github maken

### Stap 1: Een nieuwe repository maken

1. Log in op uw GitHub-account.
2. Open de pagina Nieuwe repository
![Screenshot 2024-06-01 101928](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/5ae8ea5b-3752-48cc-aa6f-645b07a6dac9)

3. Voer een naam in voor de repository (bijvoorbeeld `CI-CD`).
![Screenshot 2024-06-01 102717](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/40565c62-6291-4f26-b8f9-dd74eaefcfc7)

4. Pas andere instellingen aan uw behoeften aan. Over het algemeen kunt u het op Openbaar laten staan.
5. Klik op de knop `Repository maken`.

#### Stap 3.2: Wijzigingen Committen en Pushen
Open een terminal of opdrachtregel in uw projectdirectory en voer de volgende commando's uit om uw wijzigingen te committen en te pushen:

```bash
git remote set-url origin https://github.com/abdulkadirankit/CI-CD.git
git add .github/workflows/docker-image.yml Dockerfile
git commit -m "Add Dockerfile and GitHub Actions workflow for Docker image build and push"
git push origin main
```
![Screenshot 2024-06-01 104137](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/3661d22e-a865-49af-b102-8ba8fbdae16a)

### 4. CI/CD Pipeline Verifiëren

#### Stap 4.1: Naar de GitHub Actions Tab Gaan

1. **Ga naar uw GitHub repository:**
   - Log in op uw GitHub-account.
   - Klik op uw profielfoto rechtsboven en selecteer "Your repositories".
![Screenshot 2024-06-01 104836](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/d1abf659-ea02-40a6-87a9-0352b75f5008)
![Screenshot 2024-06-01 105012](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/4feb5c74-9dbf-4e29-b97a-01bc10dd7ae2)

   - Selecteer de repository genaamd `CI-CD`.

2. **Klik op de Actions tab bovenaan uw repository pagina:**
   - In de repository pagina, klik op de `Actions` tab bovenaan de pagina.
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/1d3dd28e-84e3-4418-8693-3ab983adbdeb)


#### Stap 4.2: Uw Workflow Controleren

1. **Workflow Listesini Görüntüleme:**
   - In de `Actions` tab, zult u een lijst van alle workflows zien die in uw repository zijn gedefinieerd.
   - Zoek de workflow die is geactiveerd door uw laatste commit.

2. **Workflow'un Detaylarını Kontrol Etme:**
   - Klik op de specifieke workflow om de details te bekijken.
   - Controleer of de workflow succesvol is uitgevoerd en of de Docker-image succesvol is opgebouwd en naar de GitHub Container Registry is gepusht.

![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/a8eb48ea-4925-43da-a428-d765dd56527b)
![image](https://github.com/abdulkadirankit/IT-Landscape/assets/78101484/aca00010-1800-46a2-9217-c6d12d6b9ce0)

