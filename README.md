# NovaDesk Request Tracker

Interne demoapplicatie voor het opvolgen en beheren van klantaanvragen bij NovaDesk.

Dit project maakt deel uit van de projectopdracht IT Landscape. De oorspronkelijke starterapplicatie bevat bewust functionele, technische en organisatorische tekortkomingen.

Binnen dit project wordt de applicatie professioneel onderzocht, gedocumenteerd en uitgebreid met reproduceerbare installatieprocedures, containerisatie, CI/CD en operationele monitoring.

## 1. Projectdoelstellingen

- De bestaande applicatie en haar functionaliteiten verkennen.
- De organisatiecontext en gebruikersrollen onderzoeken.
- Gebruikersklachten analyseren en documenteren.
- Problemen registreren en opvolgen via GitHub Issues.
- Projectmanagement organiseren via een GitHub Project Board.
- Een reproduceerbare Docker-omgeving implementeren.
- Automatische tests en Docker-builds configureren.
- Docker-images publiceren via GitHub Container Registry.
- Logging, monitoring en alerting onderzoeken.
- Technische documentatie en gebruikersdocumentatie opstellen.
- Reflecteren over het gebruik van AI tijdens het project.

## 2. Technologieën

| Technologie | Functie |
|---|---|
| Python 3.12 | Programmeertaal en uitvoeringsomgeving |
| Flask | Webframework |
| SQLite | Database |
| Flask-SQLAlchemy | Database-integratie |
| Flask-Login | Authenticatie en sessiebeheer |
| pytest | Automatische tests |
| Gunicorn | WSGI-server |
| Docker | Containerisatie |
| Docker Compose | Containerconfiguratie en uitvoering |
| GitHub | Versiebeheer |
| GitHub Actions | CI/CD-automatisering |
| GitHub Container Registry | Distributie van Docker-images |
| Prometheus Client | Beschikbaar stellen van applicatiemetrics |

## 3. Applicatiefunctionaliteiten

De applicatie ondersteunt onder andere:

- Authenticatie van gebruikers.
- Dashboard met aanvraagstatistieken.
- Overzicht van klantaanvragen.
- Zoeken naar aanvragen.
- Aanmaken van nieuwe aanvragen.
- Bekijken van aanvraagdetails.
- Bewerken van aanvragen volgens gebruikersrechten.
- Beheren van aanvraagstatussen.
- Gebruikersoverzicht.
- Auditlogging.
- Healthcheck.
- Prometheus-metrics.

De beschikbare functionaliteiten zijn afhankelijk van de gebruikersrol en de bestaande applicatie-implementatie.

![NovaDesk Dashboard](screenshots/02-dashboard.png)

## 4. Lokale installatie

### 4.1 Vereisten

- Python 3.12.
- Git.
- Een terminal.
- Een code-editor, bijvoorbeeld Visual Studio Code.

### 4.2 Virtual environment aanmaken

Open een terminal in de hoofdmap van het project.

```bash
python3.12 -m venv .venv
```

Activeer de virtual environment op macOS of Linux:

```bash
source .venv/bin/activate
```

Op Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4.3 Dependencies installeren

```bash
python -m pip install -r requirements.txt
```

### 4.4 Omgevingsvariabelen configureren

Maak een lokaal configuratiebestand aan op basis van het voorbeeldbestand:

```bash
cp .env.example .env
```

Configureer vervolgens een geschikte lokale `SECRET_KEY` in het `.env`-bestand.

Voorbeeldconfiguratie:

```dotenv
FLASK_APP=run.py
FLASK_ENV=development
SECRET_KEY=vervang-door-een-lokale-secret-key
DATABASE_URL=sqlite:///novadesk.db
```

Het `.env`-bestand mag geen onderdeel worden van de GitHub-repository.

### 4.5 Database initialiseren

Initialiseer de database met demonstratiegegevens:

```bash
python seed.py
```

**Let op:** het seed-script reset de database. Voer dit commando alleen uit wanneer de database geïnitialiseerd of bewust gereset moet worden.

### 4.6 Applicatie starten

```bash
python -m flask run --port 5001
```

Open de applicatie via:

http://127.0.0.1:5001

Poort 5001 wordt gebruikt om mogelijke conflicten met andere lokale services op poort 5000 te vermijden.

De lokale Flask-server is bedoeld voor ontwikkeling en testing, niet voor productiegebruik.

## 5. Testaccounts

De seed data bevat verschillende demonstratiegebruikers.

| Gebruiker | E-mailadres | Rol | Accountstatus |
|---|---|---|---|
| Alice | alice.admin@novadesk.local | Admin | Actief |
| Amir | amir.agent@novadesk.local | Agent | Actief |
| Sara | sara.support@novadesk.local | Agent | Actief |
| Victor | victor.viewer@novadesk.local | Viewer | Actief |
| Nina | nina.inactive@novadesk.local | Viewer | Inactief |

Het standaardwachtwoord voor de demonstratieaccounts is:

```text
Password123
```

Het inactieve account van Nina wordt gebruikt om de controle op inactieve gebruikers te onderzoeken.

Deze accounts en wachtwoorden zijn uitsluitend bedoeld voor de lokale demonstratie- en testomgeving. Ze zijn niet geschikt voor productiegebruik.

![NovaDesk Login](screenshots/01-login.png)

## 6. Automatische tests

Activeer indien nodig eerst de virtual environment:

```bash
source .venv/bin/activate
```

Voer de automatische tests uit:

```bash
python -m pytest -v
```

### Testresultaten

| Controle | Resultaat |
|---|---|
| Lokale pytest-uitvoering | Succesvol |
| Aantal geslaagde tests | 8 |
| Automatische pytest via GitHub Actions | Succesvol |

De bestaande tests vormen een basiscontrole voor de applicatie.

Een succesvolle testuitvoering betekent niet dat alle bekende gebruikersklachten of mogelijke regressies zijn opgelost.

![Lokale pytest-resultaten](screenshots/ci-cd/01-local-pytest.png)

## 7. Projectmanagement

De werkzaamheden voor NovaDesk Request Tracker worden opgevolgd via GitHub Issues en een GitHub Project Board.

### 7.1 GitHub-referenties

- [GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)
- [GitHub Labels](https://github.com/veronikabiegel/novadesk-request-tracker/labels)

### 7.2 Project Board

Het Project Board bestaat uit vijf statussen:

- Backlog
- Te onderzoeken
- In onderzoek
- Gedocumenteerd
- Afgewerkt

Deze statussen ondersteunen de opvolging van gebruikersklachten, technische implementaties en documentatiewerkzaamheden.

![GitHub Project Board](screenshots/github/11-project-board.png)

### 7.3 Onderzochte gebruikersklachten

| Klacht | Onderwerp | GitHub Issue |
|---|---|---|
| K-003 | Zoekfunctionaliteit | [Issue #1](https://github.com/veronikabiegel/novadesk-request-tracker/issues/1) |
| K-006 | Wijzigen van aanvraagstatus | [Issue #2](https://github.com/veronikabiegel/novadesk-request-tracker/issues/2) |
| K-002 | Ontbrekende bevestiging na aanmaken van een aanvraag | [Issue #3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) |
| K-004 | Gebruikersrechten en edit-functionaliteit | [Issue #4](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4) |
| K-011 | Healthcheck en monitoring | [Issue #5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5) |

De volledige analyse is beschikbaar in:

[03 – Analyse gebruikersklachten](docs/03-analyse-gebruikersklachten.md)

### 7.4 Technische en documentatie-issues

| Issue | Onderwerp |
|---|---|
| [Issue #6](https://github.com/veronikabiegel/novadesk-request-tracker/issues/6) | Documentatie, developer onboarding en user manual |
| [Issue #7](https://github.com/veronikabiegel/novadesk-request-tracker/issues/7) | Docker en reproduceerbare installatie |
| [Issue #8](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8) | CI/CD, logging en monitoring |

De actuele voortgang wordt bijgehouden in het GitHub Project Board.

## 8. Docker en Docker Compose

De applicatie kan worden uitgevoerd in een reproduceerbare containeromgeving met Docker en Docker Compose.

### 8.1 Vereisten

- Docker Desktop of Docker Engine.
- Docker Compose.
- Een lokaal `.env`-bestand.

### 8.2 Eerste installatie

Maak een lokaal configuratiebestand aan indien dit nog niet bestaat:

```bash
cp .env.example .env
```

Configureer vervolgens een geschikte lokale `SECRET_KEY` in `.env`.

Bouw de Docker-image:

```bash
docker compose build
```

Maak het permanente databasevolume aan:

```bash
docker volume create novadesk-data
```

Initialiseer de database eenmalig:

```bash
docker compose run --rm app python seed.py
```

Start de applicatie:

```bash
docker compose up -d
```

**Let op:** het seed-script reset de database. Voer dit niet opnieuw uit wanneer bestaande gegevens behouden moeten blijven.

### 8.3 Applicatie openen

| Onderdeel | URL |
|---|---|
| Applicatie | http://127.0.0.1:5001 |
| Healthcheck | http://127.0.0.1:5001/health |
| Metrics | http://127.0.0.1:5001/metrics |

De applicatie wordt lokaal beschikbaar gesteld op poort 5001. Binnen de container wordt poort 5000 gebruikt.

![Applicatie via Docker Compose](screenshots/docker/12-compose-app.png)

### 8.4 Containerstatus controleren

```bash
docker compose ps
```

### 8.5 Logs bekijken

Alle beschikbare applicatielogs:

```bash
docker compose logs app
```

De laatste vijftig logregels:

```bash
docker compose logs --tail=50 app
```

Live logging:

```bash
docker compose logs -f app
```

Gebruik `Ctrl + C` om het volgen van de logs te stoppen.

### 8.6 Applicatie stoppen

```bash
docker compose down
```

De databasegegevens blijven behouden in het externe Docker-volume.

### 8.7 Applicatie opnieuw starten

```bash
docker compose up -d
```

De database hoeft hierbij niet opnieuw geïnitialiseerd te worden.

### 8.8 Docker-documentatie

Meer informatie over de implementatie, configuratie, testresultaten en bewijsstukken:

- [04 – Docker](docs/04-docker.md)
- [Developer onboarding](docs/developer-onboarding.md)
- [06 – Logging en monitoring](docs/06-logging-monitoring.md)

## 9. CI/CD

NovaDesk Request Tracker maakt gebruik van GitHub Actions voor automatische tests, Docker-builds en publicatie naar GitHub Container Registry.

### 9.1 Automatische pipeline

De pipeline voert de volgende stappen uit:

1. Ophalen van de broncode.
2. Configureren van Python 3.12.
3. Installeren van Python-dependencies.
4. Uitvoeren van automatische tests met pytest.
5. Bouwen van de Docker-image.
6. Publiceren van de Docker-image naar GHCR bij toegestane workflowuitvoeringen op de main-branch.

De Docker-build wordt pas uitgevoerd nadat de automatische tests succesvol zijn afgerond.

### 9.2 Pipelinearchitectuur

```mermaid
flowchart TD
    A[Ontwikkelaar] --> B[GitHub repository]
    B --> C[GitHub Actions]
    C --> D[Pytest]
    D --> E{Tests succesvol?}
    E -->|Nee| F[Pipeline mislukt]
    E -->|Ja| G[Docker build]
    G --> H{Publicatie toegestaan?}
    H -->|Nee| I[Buildcontrole afgerond]
    H -->|Ja| J[GitHub Container Registry]
    J --> K[Docker pull]
    K --> L[Lokale runtimeverificatie]
```

### 9.3 CI/CD-resultaten

| Controle | Resultaat |
|---|---|
| Lokale pytest | Succesvol |
| Automatische pytest | 8 geslaagde tests |
| Automatische Docker build | Succesvol |
| GHCR-publicatie | Succesvol |
| Docker pull | Succesvol |
| Functionele runtimeverificatie | 8/8 succesvol |
| Gecontroleerde imagearchitectuur | linux/arm64 |
| Package visibility | Private |

![Succesvolle CI-pipeline](screenshots/ci-cd/04-successful-pipeline.png)

### 9.4 GitHub Actions-referenties

- [GitHub Actions-overzicht](https://github.com/veronikabiegel/novadesk-request-tracker/actions)
- [Oorspronkelijke CI-workflow](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51336648741)
- [Tweede succesvolle CI-workflow](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51338309531)
- [Succesvolle GHCR-workflow](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51347339517)
- [Docker-build- en publicatiejob](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51342125929/job/158616098658)
- [Workflowconfiguratie](.github/workflows/ci-cd.yml)

## 10. GitHub Container Registry

### 10.1 Gepubliceerde Docker-image

De automatisch gebouwde Docker-image is beschikbaar via GitHub Container Registry:

```text
ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

| Eigenschap | Waarde |
|---|---|
| Registry | ghcr.io |
| Eigenaar | veronikabiegel |
| Image | novadesk-request-tracker |
| Gecontroleerde tag | latest |
| Lokaal gecontroleerde architectuur | linux/arm64 |
| Visibility | Private |

[GitHub Container Registry-package bekijken](https://github.com/veronikabiegel/novadesk-request-tracker/pkgs/container/novadesk-request-tracker)

![GitHub Container Registry-package](screenshots/ci-cd/08-github-packages.png)

### 10.2 Authenticatie

De package is private. Gebruikers moeten beschikken over de noodzakelijke toegangsrechten.

Voor lokale authenticatie wordt een Personal Access Token (classic) met het recht `read:packages` gebruikt.

```bash
docker login ghcr.io -u JOUW_GITHUB_GEBRUIKERSNAAM
```

Voer het persoonlijke toegangstoken in bij de wachtwoordprompt.

Persoonlijke toegangstokens mogen nooit worden opgenomen in broncode, documentatie, screenshots of GitHub Issues.

### 10.3 Docker-image downloaden

```bash
docker pull ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

Controleer de lokaal beschikbare Docker-images:

```bash
docker images
```

Controleer de imagearchitectuur:

```bash
docker image inspect \
  ghcr.io/veronikabiegel/novadesk-request-tracker:latest \
  --format '{{.Os}}/{{.Architecture}}'
```

Tijdens de lokale verificatie werd de volgende architectuur geregistreerd:

```text
linux/arm64
```

![Succesvolle Docker pull](screenshots/ci-cd/09-image-pull.png)

### 10.4 Runtimeverificatie

De gepubliceerde Docker-image werd succesvol uitgevoerd in een afzonderlijke lokale testomgeving.

| Eigenschap | Waarde |
|---|---|
| Container | novadesk-ghcr-test |
| Hostpoort | 5002 |
| Containerpoort | 5000 |
| Databasevolume | novadesk-ghcr-test-data |
| Database | SQLite |
| Functionele controles | 8/8 succesvol |

De volgende functionaliteiten werden succesvol gecontroleerd:

- Login.
- Dashboard.
- Requests-overzicht.
- Request Detail.
- Users-overzicht.
- Nieuwe aanvraag aanmaken.
- Healthcheck.
- Prometheus-metrics.

Door gebruik te maken van een afzonderlijk databasevolume werden de bestaande onderzoeksgegevens beschermd.

![Gepubliceerde GHCR-image actief op poort 5002](screenshots/ci-cd/10-published-image-running.png)

### 10.5 Continuous Delivery

De pipeline ondersteunt Continuous Integration en Continuous Delivery.

De applicatie wordt automatisch getest, gebouwd en gepubliceerd. Er werd geen automatische deployment naar een productieomgeving geïmplementeerd.

De gepubliceerde image werd handmatig gestart en functioneel gecontroleerd.

### 10.6 Aanvullende CI/CD-documentatie

De volledige documentatie bevat instructies voor authenticatie, database-initialisatie, containeruitvoering, runtimeverificatie, troubleshooting en toegangsbeheer.

- [05 – CI/CD](docs/05-ci-cd.md)
- [CI/CD-bewijsstukken](screenshots/ci-cd/)
- [Issue #8 – CI/CD, logging en monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)

## 11. Logging en monitoring

De applicatie beschikt over bestaande logging- en monitoringfunctionaliteiten.

### 11.1 Logging

De applicatielogs kunnen worden geraadpleegd via Docker Compose:

```bash
docker compose logs app
```

Voor live logging:

```bash
docker compose logs -f app
```

De logs ondersteunen het onderzoeken van applicatiegedrag, waarschuwingen en fouten.

### 11.2 Healthcheck

De healthcheck is beschikbaar via:

http://127.0.0.1:5001/health

De bestaande healthcheck geeft een basisindicatie van de bereikbaarheid van de applicatie.

### 11.3 Metrics

De Prometheus-metrics zijn beschikbaar via:

http://127.0.0.1:5001/metrics

Deze metrics ondersteunen het verzamelen van technische informatie over de applicatie.

### 11.4 Verdere analyse

De mogelijkheden en beperkingen van logging, healthchecks, metrics en alerting worden verder onderzocht en gedocumenteerd.

Zie:

- [06 – Logging en monitoring](docs/06-logging-monitoring.md)
- [Issue #5 – Healthcheck en monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5)
- [Issue #8 – CI/CD, logging en monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)

## 12. Projectstructuur

```text
novadesk-request-tracker/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── app/
│   ├── static/
│   ├── templates/
│   ├── __init__.py
│   ├── auth.py
│   ├── errors.py
│   ├── models.py
│   ├── monitoring.py
│   ├── routes.py
│   └── services.py
├── docs/
│   ├── 01-applicatieverkenning.md
│   ├── 02-organisatiecontext.md
│   ├── 03-analyse-gebruikersklachten.md
│   ├── 04-docker.md
│   ├── 05-ci-cd.md
│   ├── 06-logging-monitoring.md
│   ├── 07-ai-gebruik-reflectie.md
│   ├── developer-onboarding.md
│   └── user-manual.md
├── instance/
├── screenshots/
│   ├── klachten/
│   ├── github/
│   ├── docker/
│   └── ci-cd/
├── tests/
├── .dockerignore
├── .env.example
├── .gitignore
├── compose.yaml
├── config.py
├── Dockerfile
├── README.md
├── requirements.txt
├── run.py
└── seed.py
```

Lokale bestanden zoals `.env`, `.venv` en gegenereerde databasebestanden zijn niet bedoeld voor publicatie.

## 13. Documentatie

De projectdocumentatie bevindt zich in de map `docs`.

| Document | Beschrijving |
|---|---|
| [01 – Applicatieverkenning](docs/01-applicatieverkenning.md) | Onderzoek naar de bestaande applicatie en functionaliteiten |
| [02 – Organisatiecontext](docs/02-organisatiecontext.md) | Organisatie, stakeholders, processen en gebruikersrollen |
| [03 – Analyse gebruikersklachten](docs/03-analyse-gebruikersklachten.md) | Onderzoek en documentatie van vijf gebruikersklachten |
| [04 – Docker](docs/04-docker.md) | Containerisatie, configuratie en reproduceerbare installatie |
| [05 – CI/CD](docs/05-ci-cd.md) | Automatische tests, Docker-builds, GHCR en runtimeverificatie |
| [06 – Logging en monitoring](docs/06-logging-monitoring.md) | Logging, healthchecks, metrics en alerting |
| [07 – AI-gebruik en reflectie](docs/07-ai-gebruik-reflectie.md) | Verantwoording en reflectie over AI-gebruik |
| [Developer onboarding](docs/developer-onboarding.md) | Installatie- en ontwikkelaarsinstructies |
| [User manual](docs/user-manual.md) | Gebruikershandleiding |

De actuele voortgang van de documentatiewerkzaamheden wordt opgevolgd via GitHub Issues en het Project Board.

## 14. Bewijsstukken

Screenshots en technische bewijsstukken worden bijgehouden in de map `screenshots`.

| Map | Inhoud |
|---|---|
| [screenshots](screenshots/) | Applicatieverkenning en gebruikersrollen |
| [screenshots/klachten](screenshots/klachten/) | Bewijsstukken van onderzochte gebruikersklachten |
| [screenshots/github](screenshots/github/) | GitHub Issues, labels en Project Board |
| [screenshots/docker](screenshots/docker/) | Docker-implementatie en runtimeverificatie |
| [screenshots/ci-cd](screenshots/ci-cd/) | Automatische tests, CI/CD, GHCR en runtimeverificatie |

Aanvullende monitoringbewijsstukken worden tijdens de verdere uitvoering van het project toegevoegd.

## 15. Security en governance

Binnen het project wordt rekening gehouden met beveiliging, toegangsbeheer en gegevensbescherming.

Belangrijke maatregelen zijn:

- Gebruik van een private GitHub-repository.
- Gebruik van een private GitHub Container Registry-package.
- Gebruik van omgevingsvariabelen voor lokale configuratie.
- Uitsluiten van gevoelige bestanden uit versiebeheer.
- Gebruik van beperkte workflowrechten.
- Gebruik van persoonlijke toegangstokens met noodzakelijke rechten.
- Beschermen van bestaande gegevens met afzonderlijke Docker-volumes.
- Beperken van lokale containerpoorten tot localhost.
- Onderzoeken van gebruikersrollen en toegangsrechten.
- Documenteren van bekende beveiligings- en governanceproblemen.

De demonstratieaccounts en lokale configuratie zijn niet bedoeld voor productiegebruik.

## 16. Bekende beperkingen

NovaDesk Request Tracker is een educatieve demoapplicatie en bevat bewust verschillende tekortkomingen.

De onderzochte gebruikersklachten zijn geregistreerd in GitHub Issues en gedocumenteerd in de gebruikersklachtenanalyse.

Mogelijke verdere verbeteringen zijn:

- Verbeteren van de zoekfunctionaliteit.
- Verbeteren van statuswijzigingen.
- Toevoegen van duidelijke gebruikersfeedback.
- Verbeteren van de consistentie van gebruikersrechten.
- Uitbreiden van automatische tests.
- Verbeteren van healthchecks en metrics.
- Uitbreiden van operationele monitoring en alerting.
- Toevoegen van automatische security scanning.
- Automatiseren van deployment naar een testomgeving.

Deze verbeteringen zijn niet automatisch onderdeel van de reeds uitgevoerde implementatie.

## 17. Projectstatus

| Onderdeel | Status |
|---|---|
| Applicatieverkenning | Afgerond |
| Organisatiecontext | Afgerond |
| Analyse gebruikersklachten | Afgerond |
| GitHub Issues en Project Board | Afgerond |
| Docker | Afgerond |
| Docker Compose | Afgerond |
| Automatische CI-pipeline | Afgerond |
| GitHub Container Registry | Afgerond |
| GHCR-runtimeverificatie | Afgerond |
| CI/CD-documentatie | Afgerond |
| Logging, monitoring en alerting | In onderzoek |
| Developer onboarding | Gepland |
| User manual | Gepland |
| AI-gebruik en reflectie | Gepland |
| Eindcontrole | Gepland |

De actuele projectstatus is beschikbaar via het [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2).

## 18. Bronnen

- [Python-documentatie](https://docs.python.org/3/)
- [Flask-documentatie](https://flask.palletsprojects.com/)
- [Pytest-documentatie](https://docs.pytest.org/)
- [Docker-documentatie](https://docs.docker.com/)
- [Docker Compose-documentatie](https://docs.docker.com/compose/)
- [GitHub Actions-documentatie](https://docs.github.com/en/actions)
- [GitHub Container Registry-documentatie](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Prometheus-documentatie](https://prometheus.io/docs/)
- Projectbrief IT Landscape.
- Klachtenbundel NovaDesk Request Tracker.
- Beoordelingsrubric IT Landscape.
- Eigen applicatieonderzoek, tests en technische verificaties.

---

**NovaDesk Request Tracker – IT Landscape**

Educatief project gericht op applicatieonderzoek, IT-landschappen, projectmanagement, containerisatie, CI/CD, monitoring en professionele documentatie.