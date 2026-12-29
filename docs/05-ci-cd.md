# 05 – CI/CD

## 1. Inleiding

Voor NovaDesk Request Tracker werd een CI/CD-pipeline geïmplementeerd met GitHub Actions.

Het doel van deze pipeline is om wijzigingen aan de applicatie automatisch te controleren, de Docker-image reproduceerbaar te bouwen en een bruikbare versie van de applicatie beschikbaar te stellen via GitHub Container Registry (GHCR).

Hierdoor wordt de afhankelijkheid van handmatige buildprocessen verminderd en kunnen ontwikkelaars sneller controleren of wijzigingen problemen veroorzaken.

## 2. Doelstellingen

De CI/CD-implementatie heeft de volgende doelstellingen:

- Automatisch uitvoeren van Python-tests.
- Vroegtijdig detecteren van regressies.
- Automatisch bouwen van de Docker-image.
- Publiceren van Docker-images naar GitHub Container Registry.
- Beschikbaar stellen van een reproduceerbare applicatieomgeving.
- Beveiligen van de toegang tot gepubliceerde images.
- Verifiëren dat de gepubliceerde image daadwerkelijk kan worden uitgevoerd.
- Ondersteunen van toekomstige ontwikkelaars en IT Support.

## 3. Gebruikte technologieën

| Technologie | Functie |
|---|---|
| GitHub | Versiebeheer en centrale bronrepository |
| GitHub Actions | Automatisering van de CI/CD-pipeline |
| Python 3.12 | Uitvoeringsomgeving van de applicatie en tests |
| pytest | Automatische applicatietests |
| Docker | Containerisatie van de applicatie |
| Docker Buildx | Bouwen van Docker-images |
| GitHub Container Registry | Opslag en distributie van Docker-images |
| GitHub Token | Authenticatie van de automatische publicatie |
| Personal Access Token (classic) | Lokale authenticatie voor het downloaden van de private image |
| SQLite | Database van de applicatie |
| Gunicorn | WSGI-server voor de containeromgeving |

## 4. Continuous Integration en Continuous Delivery

### 4.1 Continuous Integration

Continuous Integration (CI) zorgt ervoor dat wijzigingen aan de broncode automatisch worden gecontroleerd.

Binnen NovaDesk bestaat CI uit:

- Ophalen van de broncode.
- Configureren van Python.
- Installeren van dependencies.
- Uitvoeren van pytest.
- Bouwen van de Docker-image.

Wanneer de automatische tests mislukken, mag de daaropvolgende Docker-build niet worden uitgevoerd.

### 4.2 Continuous Delivery

Continuous Delivery (CD) zorgt ervoor dat een gecontroleerde applicatieversie beschikbaar wordt gesteld voor verdere distributie en deployment.

Binnen NovaDesk gebeurt dit door de Docker-image automatisch te publiceren naar GitHub Container Registry.

De gepubliceerde image kan vervolgens worden gedownload en uitgevoerd op een geschikte Docker-omgeving.

Er werd geen automatische deployment naar een productieomgeving geïmplementeerd. Het starten van de gepubliceerde container gebeurde handmatig als onderdeel van de technische verificatie.

## 5. Architectuur van de pipeline

```mermaid
flowchart TD
    A[Ontwikkelaar] --> B[GitHub repository]
    B --> C[GitHub Actions]
    C --> D[Python dependencies installeren]
    D --> E[Pytest uitvoeren]
    E --> F{Tests succesvol?}
    F -->|Nee| G[Pipeline mislukt]
    F -->|Ja| H[Docker-image bouwen]
    H --> I{Publicatie toegestaan?}
    I -->|Nee| J[Buildcontrole afgerond]
    I -->|Ja| K[Publiceren naar GHCR]
    K --> L[Docker pull]
    L --> M[Afzonderlijke testcontainer]
    M --> N[Functionele verificatie]
```

De pipeline vormt een verbinding tussen versiebeheer, automatische kwaliteitscontrole, containerisatie en distributie.

## 6. Lokale automatische tests

Voor de implementatie van GitHub Actions werden de bestaande Python-tests lokaal uitgevoerd.

De Python-omgeving werd geactiveerd met:

```bash
source .venv/bin/activate
```

De dependencies werden geïnstalleerd met:

```bash
python -m pip install -r requirements.txt
```

De automatische tests werden uitgevoerd met:

```bash
python -m pytest -v
```

### 6.1 Testresultaten

| Controle | Resultaat |
|---|---|
| Lokale uitvoering van pytest | Succesvol |
| Aantal geslaagde pytest-tests | 15 |
| Pytest-waarschuwingen bij de vastgelegde testuitvoer | 7 |
| Automatische uitvoering via GitHub Actions | Succesvol |

De bestaande tests vormen een basiscontrole voor de applicatie. De zeven pytest-waarschuwingen verhinderden de succesvolle testuitvoering niet. De 15 automatische tests staan los van de acht handmatige controles van de GHCR-container (zie hoofdstuk 13).

Een succesvolle testuitvoering betekent niet dat alle mogelijke gebruikersscenario's of bekende klachten zijn opgelost. De eerder gedocumenteerde gebruikersklachten blijven daarom afzonderlijk geregistreerd in GitHub Issues.

### 6.2 Bewijsstuk

![Lokale pytest-resultaten](../screenshots/ci-cd/01-local-pytest.png)

## 7. GitHub Actions-configuratie

De workflow bevindt zich in:

```text
.github/workflows/ci-cd.yml
```

De workflow heeft als naam:

```text
NovaDesk CI/CD
```

De volledige actuele configuratie is beschikbaar in de repository:

[CI/CD-workflow bekijken](../.github/workflows/ci-cd.yml)

### 7.1 Workflowtriggers

De workflow werd opgezet voor de volgende gebeurtenissen:

| Trigger | Functie |
|---|---|
| Push naar main | Automatische controle en publicatie van wijzigingen |
| Pull request naar main | Automatische controle van voorgestelde wijzigingen |
| Workflow dispatch | Handmatig starten van de pipeline |

De publicatie van Docker-images wordt beperkt tot toegestane uitvoeringen op de main-branch.

Hierdoor kunnen pull requests worden gecontroleerd zonder automatisch een nieuwe versie van de private package te publiceren.

### 7.2 Workflowjobs

De pipeline bestaat uit twee belangrijke jobs:

| Job | Functie |
|---|---|
| test | Installeren van dependencies en uitvoeren van pytest |
| docker-build | Bouwen en, indien toegestaan, publiceren van de Docker-image |

De testjob gebruikt Python 3.12 en installeert de dependencies uit requirements.txt. De Docker-job is afhankelijk van de testjob. De workflow configureert Docker Buildx voor linux/amd64 en linux/arm64. Publicatie gebeurt met de latest-tag en een tag op basis van de commit-SHA.

Deze afhankelijkheid zorgt ervoor dat de Docker-job pas wordt uitgevoerd nadat de automatische tests succesvol zijn afgerond.

### 7.3 Bewijsstuk

![GitHub Actions-workflowconfiguratie](../screenshots/ci-cd/02-workflow-config.png)

![Aanvullende workflowconfiguratie](../screenshots/ci-cd/02.2-workflow-config.png)

## 8. Automatische CI-resultaten

De oorspronkelijke CI-pipeline werd succesvol uitgevoerd na wijzigingen aan de main-branch.

### 8.1 Workflowhistoriek

| Workflow | Commit | Resultaat |
|---|---|---|
| Implement GitHub Actions CI pipeline | cada0c3 | Succesvol |
| Add successful CI pipeline evidence | a54a3d5 | Succesvol |

De concrete workflowuitvoeringen zijn beschikbaar via:

- [Workflow #1 – Implement GitHub Actions CI pipeline](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51336648741)
- [Workflow #2 – Add successful CI pipeline evidence](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51338309531)

Na uitbreiding van de pipeline met GHCR-publicatie werden eveneens succesvolle workflowuitvoeringen vastgesteld.

Aanvullende directe referenties:

- [GHCR-workflow – run 51347339517](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51347339517)
- [Docker-build- en publicatiejob – run 51342125929, job 158616098658](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51342125929/job/158616098658)

De joblink verwijst naar een andere workflowuitvoering dan de bovenstaande runlink.

Het actuele overzicht is beschikbaar via:

[GitHub Actions-overzicht](https://github.com/veronikabiegel/novadesk-request-tracker/actions)

### 8.2 Resultaten

| Onderdeel | Resultaat |
|---|---|
| Installatie van Python-dependencies | Succesvol |
| Automatische pytest-uitvoering | Succesvol |
| Geslaagde Python-tests volgens het verzamelde testbewijs | 15 |
| Automatische Docker build | Succesvol |
| Uitgebreide pipeline met GHCR-publicatie | Succesvol |

### 8.3 Bewijsstukken

![GitHub Actions-overzicht](../screenshots/ci-cd/03-actions-overview.png)

![Succesvolle CI-pipeline](../screenshots/ci-cd/04-successful-pipeline.png)

![Automatische Python-testresultaten](../screenshots/ci-cd/05-test-results.png)

![Automatische Docker build](../screenshots/ci-cd/06-docker-build.png)

### 8.4 Definitieve pipelineverificatie

Op 28 december 2026 werd de CI/CD-pipeline opnieuw uitgevoerd na het corrigeren van bestandsnamen en screenshotpaden.

| Controle | Resultaat |
|---|---|
| Workflow | NovaDesk CI/CD |
| Pipeline-run | #7 |
| Commit | d697bf9 |
| Branch | main |
| Python tests | Succesvol |
| Docker image build | Succesvol |
| GHCR-publicatie | Succesvol |
| Totale uitvoeringsduur | 2 minuten en 32 seconden |
| Eindstatus | Success |

[Bekijk succesvolle pipeline-run #7](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/52300497296)

Na deze succesvolle uitvoering werden verdere documentatieverbeteringen doorgevoerd. Ook de volgende uitvoeringen werden succesvol afgerond:

- [Pipeline-run #8 – Enhance CI/CD documentation with new sections](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/52303073440)
- [Pipeline-run #9 – Add test results overview](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/52303661950)
- [Pipeline-run #10 – Enhance CI/CD documentation with screenshots and links](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/52304203114)
- [Pipeline-run #16 – Update CI/CD documentation for repository access](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/52306573547)
- [Pipeline #32 – Successful tests, Docker build and GHCR publishing](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/52320859677)

Bij de documentatiecontrole op 28 december 2026 waren minstens 16 succesvolle runs vastgesteld. Het actuele aantal kan wijzigen bij nieuwe commits: [GitHub Actions-overzicht](https://github.com/veronikabiegel/novadesk-request-tracker/actions).

GitHub Actions rapporteerde waarschuwingen over verouderde Node.js-versies binnen gebruikte Actions. Deze waarschuwingen verhinderden de succesvolle uitvoering niet. Het actualiseren van de betrokken Actions-versies vormt een mogelijk onderhoudspunt.

### 8.5 Interpretatie van pipeline-resultaten

- **Groene pipeline:** de geconfigureerde stappen zijn succesvol uitgevoerd. Bij een toegestane publicatie op main worden tests, Docker-build en GHCR-publicatie uitgevoerd. Dit is geen bewijs dat alle functionaliteiten of bekende klachten zijn opgelost.
- **Rode pipeline:** minimaal één geconfigureerde stap is mislukt. Open de specifieke run in GitHub Actions, identificeer de mislukte job en stap, lees de foutmelding en logs, en vergelijk de betrokken commit met een eerdere succesvolle run. De docker-build-job is afhankelijk van de testjob en wordt niet uitgevoerd als de testjob faalt.
- **Waarschuwing:** een aandachtspunt dat niet noodzakelijk leidt tot een gefaalde job, bijvoorbeeld de Node.js-waarschuwingen of pytest-waarschuwingen.

Het GHCR-toegangsprobleem uit hoofdstuk 17 betrof de lokale authenticatie en download van de private image; het wordt niet voorgesteld als een mislukte GitHub Actions-run.

### 8.6 Overzicht van de verschillende controles

| Type controle | Vastgesteld resultaat |
|---|---|
| Automatische pytest-tests | 15 geslaagd volgens de verzamelde testuitvoer |
| Pytest-waarschuwingen | 7 |
| Handmatige GHCR-controles | 8/8 geslaagd |
| Succesvolle CI/CD-pipelines bij documentatiecontrole | Minstens 16 op 28 december 2026 |

De automatische tests, de handmatige functionele controles en de afzonderlijke pipeline-uitvoeringen vormen verschillende bewijsstukken.

## 9. GitHub Container Registry

### 9.1 Doel

GitHub Container Registry wordt gebruikt om gebouwde Docker-images centraal op te slaan en beschikbaar te stellen.

Hierdoor hoeven gebruikers de applicatie niet noodzakelijk lokaal vanuit de broncode te bouwen.

Een reeds gebouwde image kan rechtstreeks worden gedownload en uitgevoerd.

### 9.2 Gepubliceerde image

De gepubliceerde image is beschikbaar onder:

```text
ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

| Eigenschap | Waarde |
|---|---|
| Registry | ghcr.io |
| Eigenaar | veronikabiegel |
| Image | novadesk-request-tracker |
| Gecontroleerde tag | latest |
| Visibility tijdens het GHCR-onderzoek | Private |
| Bronrepository | veronikabiegel/novadesk-request-tracker |

De workflow werd ontworpen om zowel een latest-tag als een commitgebonden tag te gebruiken.

Een commitgebonden tag ondersteunt de traceerbaarheid van een image naar een specifieke versie van de broncode.

De latest-tag werd gebruikt tijdens de lokale runtimeverificatie.

De tijdens het onderzoek private package is beschikbaar via [NovaDesk Request Tracker – GitHub Package](https://github.com/veronikabiegel/novadesk-request-tracker/pkgs/container/novadesk-request-tracker). Toegang vereist de noodzakelijke rechten.

### 9.3 Publicatieproces

De automatische publicatie bestaat uit:

1. Ophalen van de broncode.
2. Uitvoeren van de automatische tests.
3. Configureren van de Docker-buildomgeving.
4. Authenticatie bij GitHub Container Registry.
5. Bouwen van de Docker-image.
6. Publiceren van de image.
7. Beschikbaar stellen van de image via GitHub Packages.

De uitvoeringslogs zijn beschikbaar via de [Docker-build- en publicatiejob](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51342125929/job/158616098658).

### 9.4 Bewijsstukken

![Automatische GHCR-publicatie](../screenshots/ci-cd/07-ghcr-publish.png)

![GitHub Container Registry-package](../screenshots/ci-cd/08-github-packages.png)

## 10. Authenticatie en toegangsbeheer

### 10.1 Automatische authenticatie

De GitHub Actions-workflow maakt gebruik van het door GitHub beschikbaar gestelde GITHUB_TOKEN.

Voor de publicatiejob werden de noodzakelijke package-rechten voorzien.

De workflow gebruikt hiervoor onder andere:

```yaml
permissions:
  contents: read
  packages: write
```

Hierdoor hoeft geen persoonlijk wachtwoord of persoonlijk toegangstoken rechtstreeks in de workflowconfiguratie te worden opgenomen.

### 10.2 Package-toegangsrechten

De gepubliceerde package werd gekoppeld aan de bronrepository.

De volgende instellingen werden gecontroleerd:

| Instelling | Vaststelling |
|---|---|
| Repository source | Correct gekoppeld |
| Manage Actions access | Bronrepository aanwezig |
| Inherited access | Ingeschakeld |
| Package visibility | Private |

Tijdens het onderzoek was overgeërfde toegang vanuit de gekoppelde repository ingeschakeld. Toegang tot de package moet afzonderlijk worden gecontroleerd; een openbare bronrepository betekent niet automatisch een openbare container-package.

De package werd niet openbaar gemaakt om het downloaden van de image mogelijk te maken.

### 10.3 Lokale authenticatie

Voor het lokaal downloaden van de private image werd een Personal Access Token (classic) gebruikt.

Het token beschikt over het noodzakelijke recht:

```text
read:packages
```

De authenticatie gebeurde met:

```bash
docker login ghcr.io -u veronikabiegel
```

Het persoonlijke toegangstoken werd ingevoerd bij de wachtwoordprompt.

Het token wordt om veiligheidsredenen niet opgenomen in deze documentatie, screenshots, broncode of GitHub Issues.

## 11. Downloaden van de gepubliceerde image

Na succesvolle authenticatie werd de gepubliceerde image gedownload met:

```bash
docker pull ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

De lokaal beschikbare Docker-images werden gecontroleerd met:

```bash
docker images
```

### 11.1 Resultaat

De Docker pull werd succesvol uitgevoerd.

Hiermee werd aangetoond dat de automatisch gepubliceerde private image beschikbaar is voor een gebruiker met de noodzakelijke toegangsrechten.

### 11.2 Bewijsstuk

![Succesvolle Docker pull vanuit GHCR](../screenshots/ci-cd/09-image-pull.png)

## 12. Uitvoeren van de gepubliceerde image

Om de werking van de gepubliceerde image te controleren, werd een afzonderlijke testomgeving aangemaakt.

Hierbij werd vermeden dat de bestaande Docker Compose-omgeving of eerder verzamelde onderzoeksgegevens werden overschreven.

### 12.1 Vergelijking van de omgevingen

| Eigenschap | Bestaande Docker-omgeving | GHCR-testomgeving |
|---|---|---|
| Image | Lokaal gebouwde image | Gepubliceerde GHCR-image |
| Container | novadesk-app | novadesk-ghcr-test |
| Hostpoort | 5001 | 5002 |
| Containerpoort | 5000 | 5000 |
| Databasevolume | novadesk-data | novadesk-ghcr-test-data |
| Database | SQLite | SQLite |

### 12.2 Afzonderlijk databasevolume

Het testvolume werd aangemaakt met:

```bash
docker volume create novadesk-ghcr-test-data
```

De beschikbare volumes werden gecontroleerd met:

```bash
docker volume ls
```

### 12.3 Initialisatie van de testdatabase

De demonstratiegegevens werden aangemaakt met:

```bash
docker run --rm \
  --env-file .env \
  -e DATABASE_URL=sqlite:////app/instance/novadesk.db \
  -v novadesk-ghcr-test-data:/app/instance \
  ghcr.io/veronikabiegel/novadesk-request-tracker:latest \
  python seed.py
```

Het seed-script initialiseert de database met demonstratiegegevens.

Dit commando mag niet onnodig worden herhaald, aangezien bestaande gegevens in de geselecteerde database kunnen worden verwijderd.

### 12.4 Starten van de container

De gepubliceerde image werd gestart met:

```bash
docker run -d \
  --name novadesk-ghcr-test \
  -p 127.0.0.1:5002:5000 \
  --env-file .env \
  -e DATABASE_URL=sqlite:////app/instance/novadesk.db \
  -v novadesk-ghcr-test-data:/app/instance \
  ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

De containerstatus werd gecontroleerd met:

```bash
docker ps
```

De applicatie was vervolgens bereikbaar via:

```text
http://127.0.0.1:5002
```

### 12.5 Isolatie van de testomgeving

Door gebruik te maken van een afzonderlijke container, hostpoort en databasevolume kon de gepubliceerde image worden getest zonder de oorspronkelijke database te wijzigen.

De binding aan 127.0.0.1 beperkt de toegang tot de lokale machine.

## 13. Functionele verificatie

Na het starten van de gepubliceerde image werden verschillende functionaliteiten handmatig gecontroleerd.

### 13.1 Testresultaten

| Test | Verwacht resultaat | Vastgesteld resultaat |
|---|---|---|
| Login | Gebruiker kan inloggen | Succesvol |
| Dashboard | Dashboard wordt weergegeven | Succesvol |
| Requests | Aanvragenlijst wordt weergegeven | Succesvol |
| Request Detail | Detailpagina wordt geopend | Succesvol |
| Users | Gebruikersoverzicht wordt weergegeven | Succesvol |
| Nieuwe aanvraag | Aanvraag kan worden aangemaakt | Succesvol |
| Healthcheck | Health-endpoint is bereikbaar | Succesvol |
| Metrics | Prometheus-metrics zijn zichtbaar | Succesvol |

Aantal geslaagde functionele controles: 8 van 8.

Deze controles tonen aan dat de gepubliceerde image bruikbaar is voor de geteste basisscenario's.

Ze vormen geen volledige regressietest van alle applicatiefunctionaliteiten.

### 13.2 Bewijsstuk

![Gepubliceerde GHCR-image actief op poort 5002](../screenshots/ci-cd/10-published-image-running.png)

## 14. Runtimeverificatie

Naast de functionele controles werden de containerlogs en de gebruikte image gecontroleerd.

### 14.1 Containerlogs

```bash
docker logs novadesk-ghcr-test
```

Hiermee kunnen onder andere servermeldingen, applicatielogs en HTTP-verzoeken worden onderzocht.

### 14.2 Gebruikte image

```bash
docker inspect --format='{{.Config.Image}}' novadesk-ghcr-test
```

De controle werd uitgevoerd om te verifiëren dat de testcontainer daadwerkelijk de gepubliceerde GHCR-image gebruikte.

### 14.3 Imagearchitectuur

De architectuur van de gedownloade image werd gecontroleerd met:

```bash
docker image inspect \
  ghcr.io/veronikabiegel/novadesk-request-tracker:latest \
  --format '{{.Os}}/{{.Architecture}}'
```

De gepubliceerde image werd succesvol uitgevoerd op de gebruikte Mac.

De geregistreerde architectuur is `linux/arm64`. Dit is de Linux ARM64-architectuur die geschikt is voor Apple Silicon. Deze controle betreft de lokaal gedownloade image en bewijst op zichzelf niet welke andere architecturen in GHCR beschikbaar zijn. De workflow configureert zowel linux/amd64 als linux/arm64; de lokale runtimecontrole is uitgevoerd met de ARM64-image.

### 14.4 Bewijsstuk

![Runtimeverificatie van de GHCR-image](../screenshots/ci-cd/13-ghcr-runtime-verification.png)

## 15. Healthcheck en metrics

Tijdens de verificatie van de gepubliceerde image werden ook de bestaande monitoring-endpoints gecontroleerd.

| Endpoint | Functie | Resultaat |
|---|---|---|
| /health | Basiscontrole van de applicatie | Bereikbaar |
| /metrics | Beschikbaar stellen van Prometheus-metrics | Bereikbaar |

De succesvolle bereikbaarheid van deze endpoints betekent niet automatisch dat alle interne applicatiecomponenten correct functioneren.

De mogelijkheden en beperkingen van de bestaande monitoring worden verder onderzocht in:

[06 – Logging en monitoring](06-logging-monitoring.md)

## 16. Stoppen van de testomgeving

Na het afronden van de verificatie werd de afzonderlijke testcontainer gestopt:

```bash
docker stop novadesk-ghcr-test
```

De testcontainer werd vervolgens verwijderd:

```bash
docker rm novadesk-ghcr-test
```

De lokale authenticatie bij GHCR werd beëindigd met:

```bash
docker logout ghcr.io
```

De bestaande Docker Compose-omgeving en databasevolumes werden niet verwijderd.

Hierdoor blijven eerder verzamelde onderzoeksgegevens beschikbaar.

## 17. Troubleshooting

### 17.1 Probleem: toegang tot private GHCR-image geweigerd

Tijdens het downloaden van de gepubliceerde image werd aanvankelijk een authenticatie- en toegangsprobleem vastgesteld.

Bij de eerste aanmeldpoging verscheen:

```text
Error response from daemon: denied: denied
```

Een volgende aanmeldpoging resulteerde in:

```text
Login Succeeded
```

Het downloaden van de image mislukte echter nog steeds met:

```text
Error response from daemon: error from registry: denied
denied
```

### 17.2 Onderzoek

De volgende onderdelen werden gecontroleerd:

- Bestaan van de GitHub Package.
- Koppeling met de bronrepository.
- GitHub Actions-toegang.
- Overgeërfde repositoryrechten.
- Private package visibility.
- Gebruikte authenticatiemethode.
- Type persoonlijk toegangstoken.

Een succesvolle Docker-login bleek op zichzelf onvoldoende om toegang tot de private package te garanderen.

### 17.3 Oplossing

Voor de lokale authenticatie werd een Personal Access Token (classic) met het recht read:packages aangemaakt.

De bestaande Docker-authenticatie werd verwijderd met:

```bash
docker logout ghcr.io
```

Vervolgens werd opnieuw aangemeld met het classic token:

```bash
docker login ghcr.io -u veronikabiegel
```

Daarna werd het downloadcommando opnieuw uitgevoerd:

```bash
docker pull ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

### 17.4 Resultaat

Na authenticatie met het classic token kon de image succesvol worden gedownload.

De package bleef private en de bestaande package-toegangsrechten werden behouden.

Het probleem werd praktisch opgelost door de authenticatiemethode aan te passen. De exacte technische oorzaak van de oorspronkelijke weigering werd niet onafhankelijk vastgesteld.

### 17.5 Geleerde lessen

- Authenticatie en autorisatie zijn verschillende controles.
- Een succesvolle login garandeert niet automatisch toegang tot een specifieke package.
- Het juiste tokentype en de noodzakelijke rechten zijn belangrijk.
- Een private package hoeft niet openbaar te worden gemaakt om een authenticatieprobleem op te lossen.
- Toegangstokens moeten veilig worden behandeld.

## 18. Security en governance

Bij de CI/CD-implementatie werd rekening gehouden met beveiliging en toegangsbeheer.

| Maatregel | Doel |
|---|---|
| Openbare GitHub-repository | De broncode en documentatie zijn toegankelijk voor de lector; gevoelige configuratiegegevens en toegangstokens worden niet gepubliceerd |
| Private GHCR-package | Beperken van toegang tot Docker-images |
| GITHUB_TOKEN | Automatische authenticatie zonder hardcoded persoonlijk token |
| Jobgebonden package-rechten | Beperken van workflowrechten |
| read:packages | Minimale noodzakelijke rechten voor lokale downloads |
| .env-bestand | Lokale configuratie buiten de broncode houden |
| .dockerignore | Uitsluiten van onnodige en gevoelige bestanden uit de buildcontext |
| Afzonderlijk databasevolume | Beschermen van bestaande onderzoeksgegevens |
| Lokale poortbinding | Beperken van netwerktoegang tot de testomgeving |
| Docker logout | Beëindigen van lokale registry-authenticatie |

Persoonlijke toegangstokens mogen nooit worden toegevoegd aan de repository.

Wanneer een token niet langer nodig is, kan het worden ingetrokken via de GitHub-accountinstellingen.

De GitHub-repository werd openbaar gemaakt om de broncode, documentatie, issues en CI/CD-resultaten toegankelijk te maken voor de lector. Tijdens het GHCR-onderzoek bleef de container-package private. Toegang tot deze package wordt afzonderlijk beheerd. Voor de eindindiening moet worden gecontroleerd of de lector toegang heeft tot het GitHub Project Board en de gepubliceerde container-image.

## 19. Overzicht van bewijsstukken

Alle CI/CD-screenshots bevinden zich in:

```text
screenshots/ci-cd/
```

| Bestand | Beschrijving |
|---|---|
| 01-local-pytest.png | Lokale automatische tests |
| 02-workflow-config.png | GitHub Actions-configuratie |
| 02.2-workflow-config.png | Aanvullende workflowconfiguratie |
| 03-actions-overview.png | Overzicht van workflowuitvoeringen |
| 04-successful-pipeline.png | Succesvolle CI-pipeline |
| 05-test-results.png | Automatische Python-testresultaten |
| 06-docker-build.png | Automatische Docker build |
| 07-ghcr-publish.png | Publicatie naar GitHub Container Registry |
| 08-github-packages.png | Gepubliceerde GitHub Package |
| 09-image-pull.png | Succesvolle download van de gepubliceerde image |
| 10-published-image-running.png | Werkende applicatie vanuit de GHCR-image |
| 13-ghcr-runtime-verification.png | Aanvullende runtimeverificatie |

In totaal zijn twaalf afbeeldingsbestanden beschikbaar in de bewijsmap. De screenshots zijn rechtstreeks bij de bijbehorende onderdelen opgenomen.

## 20. Projectmanagement

De CI/CD-implementatie werd opgevolgd via GitHub Issues en het GitHub Project Board.

| Onderdeel | Referentie |
|---|---|
| CI/CD, logging en monitoring | [Issue #8](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8) |
| Docker-implementatie | [Issue #7](https://github.com/veronikabiegel/novadesk-request-tracker/issues/7) |
| Project Board | [NovaDesk Project Board](https://github.com/users/veronikabiegel/projects/2) |
| Workflowhistoriek | [GitHub Actions](https://github.com/veronikabiegel/novadesk-request-tracker/actions) |
| Workflowconfiguratie | [ci-cd.yml](../.github/workflows/ci-cd.yml) |
| GHCR-workflow | [Run 51347339517](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51347339517) |
| Docker-build- en publicatiejob | [Job 158616098658](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51342125929/job/158616098658) |
| GitHub Package | [NovaDesk Request Tracker](https://github.com/veronikabiegel/novadesk-request-tracker/pkgs/container/novadesk-request-tracker) |

Issue #8 omvat naast CI/CD ook logging, monitoring en alerting. De actuele opvolging is terug te vinden via het gekoppelde issue en Project Board; documentatie van vastgestelde problemen betekent niet dat alle onderliggende softwarefouten zijn opgelost.

De technische CI/CD-implementatie en runtimeverificatie zijn afgerond.

## 21. Beperkingen en mogelijke verbeteringen

Hoewel de CI/CD-pipeline succesvol functioneert, blijven verschillende uitbreidingen mogelijk.

| Verbetering | Meerwaarde |
|---|---|
| Uitgebreidere automatische tests | Grotere testdekking |
| Regressietests voor gebruikersklachten | Detecteren van bekende problemen |
| Automatische security scanning | Detecteren van kwetsbare dependencies en images |
| Geautomatiseerde smoke tests | Automatische controle van een gebouwde container |
| Versiebeheer met release-tags | Duidelijkere identificatie van releases |
| Deployment naar een testomgeving | Automatische beschikbaarstelling voor testers |
| Geautomatiseerde rollback | Herstel naar een vorige applicatieversie |
| Uitgebreidere monitoring | Snellere detectie van operationele problemen |

Deze verbeteringen worden beschouwd als mogelijke toekomstige uitbreidingen en zijn niet allemaal geïmplementeerd binnen het huidige project.

## 22. Conclusie

Voor NovaDesk Request Tracker werd een werkende CI/CD-pipeline opgezet met GitHub Actions, pytest, Docker en GitHub Container Registry. De tekststructuur en Markdown-opmaak werden met AI-ondersteuning hersteld op basis van de eigen tests, logs en screenshots.

De automatische tests werden succesvol uitgevoerd en de Docker-image werd automatisch gebouwd en gepubliceerd.

De gepubliceerde private image werd vervolgens succesvol gedownload en uitgevoerd in een afzonderlijke lokale testomgeving.

Alle acht handmatige functionele controles werden succesvol afgerond.

Tijdens de implementatie werd een GHCR-toegangsprobleem onderzocht en opgelost door gebruik te maken van een Personal Access Token (classic) met de noodzakelijke package-rechten.

De CI/CD-implementatie draagt bij aan reproduceerbaarheid, kwaliteitscontrole, traceerbaarheid en gecontroleerde distributie van de applicatie.

De verdere monitoring- en incidentanalyse staat in [06 – Logging en monitoring](06-logging-monitoring.md).

## 23. Bronnen

- [GitHub Actions-documentatie](https://docs.github.com/en/actions)
- [GitHub Container Registry-documentatie](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Docker-documentatie](https://docs.docker.com/)
- [Docker Buildx-documentatie](https://docs.docker.com/build/)
- [Pytest-documentatie](https://docs.pytest.org/)
- Eigen uitgevoerde automatische tests.
- Eigen GitHub Actions-workflowuitvoeringen: [GHCR-workflow](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51347339517) en [Docker-build- en publicatiejob](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51342125929/job/158616098658).
- Eigen [GitHub Container Registry-package](https://github.com/veronikabiegel/novadesk-request-tracker/pkgs/container/novadesk-request-tracker).
- Eigen Docker- en GHCR-verificaties.
- Eigen screenshots en technische onderzoeksresultaten.

