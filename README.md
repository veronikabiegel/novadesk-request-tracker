# NovaDesk Request Tracker

Interne demoapplicatie voor het registreren, bekijken en opvolgen van klantaanvragen bij NovaDesk.

Dit project maakt deel uit van de individuele projectopdracht IT Landscape. De oorspronkelijke Flask-applicatie werd ter beschikking gesteld als starterproject. De werkzaamheden omvatten applicatieverkenning, klachtenonderzoek, projectmanagement, lokale installatie, containerisatie, CI/CD, logging, monitoring en documentatie.

De applicatie bevat gekende beperkingen. Het onderzoeken en documenteren van een klacht betekent niet automatisch dat de betreffende softwarefout werd opgelost.

## Documentatie

| Document | Inhoud |
|---|---|
| [01 – Applicatieverkenning](docs/01-applicatieverkenning.md) | Schermen, functies en observaties |
| [02 – Organisatiecontext](docs/02-organisatiecontext.md) | Rollen, verantwoordelijkheden en bedrijfsprocessen |
| [03 – Analyse gebruikersklachten](docs/03-analyse-gebruikersklachten.md) | Vijf onderzochte klachten en eigen bewijs |
| [04 – Docker](docs/04-docker.md) | Lokale setup, Dockerfile, Compose en troubleshooting |
| [05 – CI/CD](docs/05-ci-cd.md) | Tests, GitHub Actions, Docker-build en GHCR-publicatie |
| [06 – Logging en monitoring](docs/06-logging-monitoring.md) | Foutscenario, logs, healthcheck, metrics en alertingvoorstel |
| [07 – AI-gebruik en reflectie](docs/07-ai-gebruik-en-reflectie.md) | AI-ondersteuning, eigen bijdrage en controle van de resultaten |
| [Developer onboarding](docs/developer-onboarding.md) | Uitgebreide technische installatie- en onderhoudsinstructies |
| [User manual](docs/user-manual.md) | Nederlandstalige handleiding voor eindgebruikers |

- [Screenshots en bewijsstukken](screenshots/)
- [GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)
- [GitHub Actions](https://github.com/veronikabiegel/novadesk-request-tracker/actions)
- [Gepubliceerde containerimage](https://github.com/veronikabiegel/novadesk-request-tracker/pkgs/container/novadesk-request-tracker)

## Technologie

| Technologie | Functie |
|---|---|
| Python 3.12 en Flask | Webapplicatie |
| Flask-SQLAlchemy en SQLite | Database en persistente opslag |
| Flask-Login | Authenticatie |
| HTML, Jinja2 en CSS | Gebruikersinterface |
| pytest | Automatische tests |
| Gunicorn | Webserver binnen Docker |
| Docker en Docker Compose | Containerisatie |
| GitHub Actions en GHCR | CI/CD en containerpublicatie |
| prometheus-client | Technische metrics |

## Projectstructuur

| Bestand of map | Functie |
|---|---|
| app/ | Flask-applicatie: routes, services, modellen, templates, authenticatie en monitoring |
| config.py | Configuratie en testinstellingen |
| run.py | Startpunt van Flask en Gunicorn |
| seed.py | Initialisatie van de demo-database |
| requirements.txt | Python-dependencies |
| .env.example | Voorbeeld van lokale configuratie |
| instance/ | Lokale SQLite-opslag |
| tests/ | Geautomatiseerde tests |
| Dockerfile | Containerimage |
| compose.yaml | Docker Compose-configuratie |
| .github/workflows/ci-cd.yml | CI/CD-workflow |
| docs/ | Projectdocumentatie |
| screenshots/ | Eigen bewijsstukken |

## Lokaal opstarten (macOS en Linux)

Vereisten: Git, Python 3.12 en een terminal. Docker is niet nodig voor deze opstartmethode.

```bash
git clone https://github.com/veronikabiegel/novadesk-request-tracker.git
cd novadesk-request-tracker
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Maak alleen bij een eerste installatie een lokaal configuratiebestand aan:

```bash
cp .env.example .env
```

Vul een eigen geheime SECRET_KEY in. Overschrijf geen bestaande .env en commit geen geheimen.

Initialiseer alleen een nieuwe testdatabase:

```bash
python seed.py
```

**Waarschuwing:** het seed-script verwijdert bestaande tabellen en maakt ze opnieuw aan. Voer dit niet uit wanneer bestaande gegevens behouden moeten blijven.

Start de applicatie:

```bash
python -m flask run --port 5001
```

Open [http://127.0.0.1:5001](http://127.0.0.1:5001). Stop de lokale server met Ctrl+C voordat je een container op dezelfde hostpoort start.

### Environment variables

| Variabele | Functie |
|---|---|
| FLASK_APP | Startpunt, run.py |
| FLASK_ENV | Aanwezig in het oorspronkelijke voorbeeldbestand; Flask 3 gebruikt deze variabele niet om debugmodus te activeren |
| SECRET_KEY | Geheime waarde voor sessies |
| DATABASE_URL | sqlite:///novadesk.db voor lokaal gebruik; in Docker sqlite:////app/instance/novadesk.db |

### Testaccounts en seed data

De oorspronkelijke seed data bevat 25 aanvragen en vijf demoaccounts, waarvan één inactief is.

| Account | Rol |
|---|---|
| alice.admin@novadesk.local | admin |
| amir.agent@novadesk.local | agent |
| sara.support@novadesk.local | agent |
| victor.viewer@novadesk.local | viewer |
| nina.inactive@novadesk.local | inactieve viewer |

Vraag het demowachtwoord aan de lector. Gebruik geen echte klantgegevens voor de demo.

## Dockerfile

Zorg dat Docker actief is en dat .env correct geconfigureerd is.

```bash
docker build -t novadesk-request-tracker .
docker volume create novadesk-data
```

Alleen bij een nieuwe database in dit volume:

```bash
docker run --rm \
  --env-file .env \
  -e DATABASE_URL=sqlite:////app/instance/novadesk.db \
  -v novadesk-data:/app/instance \
  novadesk-request-tracker python seed.py
```

```bash
docker run -d \
  --name novadesk-app \
  -p 127.0.0.1:5001:5000 \
  --env-file .env \
  -e DATABASE_URL=sqlite:////app/instance/novadesk.db \
  -v novadesk-data:/app/instance \
  novadesk-request-tracker
docker ps
docker logs --tail=50 novadesk-app
```

Open http://127.0.0.1:5001. De hostpoort 5001 verwijst naar de containerpoort 5000.

Stop en verwijder de afzonderlijk gestarte container voordat je Compose met dezelfde containernaam gebruikt:

```bash
docker stop novadesk-app
docker rm novadesk-app
```

Het databasevolume blijft behouden.

## Docker Compose

De Compose-configuratie staat in [compose.yaml](compose.yaml), het equivalent van docker-compose.yml in de projectopdracht. De service heet app en gebruikt het externe volume novadesk-data.

```bash
docker volume create novadesk-data
docker compose config --quiet
docker compose build
```

Alleen wanneer de database in het volume nog niet geïnitialiseerd is:

```bash
docker compose run --rm app python seed.py
```

Start de omgeving:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 app
```

- Applicatie: [http://127.0.0.1:5001](http://127.0.0.1:5001)
- Healthcheck: [http://127.0.0.1:5001/health](http://127.0.0.1:5001/health)
- Metrics: [http://127.0.0.1:5001/metrics](http://127.0.0.1:5001/metrics)

Stop de Compose-omgeving met:

```bash
docker compose down
```

De gegevens in het externe volume blijven behouden. Verwijder het volume niet zonder de bedoeling om de gegevens te wissen en zo nodig een back-up te maken.

![Applicatie via Docker Compose](screenshots/docker/12-compose-app.png)

Meer informatie: [04 – Docker](docs/04-docker.md).

## Tests en CI/CD

Activeer de virtual environment en voer de automatische tests uit:

```bash
python -m pytest -v
```

De testconfiguratie gebruikt SQLite in het geheugen. Volgens de eerder verzamelde CI-resultaten slaagden 15 automatische tests. De daarnaast uitgevoerde acht handmatige controles van de GHCR-container zijn afzonderlijke controles en geen bijkomende pytest-tests.

De [GitHub Actions-workflow](.github/workflows/ci-cd.yml) installeert Python-dependencies, voert pytest uit en bouwt een Docker-image. Publicatie naar GHCR vindt plaats bij de daarvoor geconfigureerde runs.

- [Overzicht van pipeline-runs](https://github.com/veronikabiegel/novadesk-request-tracker/actions)
- [Eerder succesvolle GHCR-run](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51347339517)
- [Docker-build en publicatiejob](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51342125929/job/158616098658)

![Automatische testresultaten](screenshots/ci-cd/05-test-results.png)

Een groene pipeline betekent dat de geconfigureerde stappen slagen. Ze toont niet aan dat alle gekende gebruikersproblemen zijn opgelost.

### GitHub Container Registry

Image:

```text
ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

De publicatie en het ophalen van de image werden tijdens het project aangetoond. Wanneer de package private is, zijn toegangsrechten en authenticatie vereist. Gebruik voor de lokale pull indien nodig een classic personal access token met read:packages. Deel dit token niet.

```bash
docker login ghcr.io -u JOUW_GITHUB_GEBRUIKERSNAAM
docker pull ghcr.io/veronikabiegel/novadesk-request-tracker:latest
docker logout ghcr.io
```

Zie de [GitHub Package](https://github.com/veronikabiegel/novadesk-request-tracker/pkgs/container/novadesk-request-tracker) en [05 – CI/CD](docs/05-ci-cd.md).

## Logging en troubleshooting

```bash
docker compose logs --timestamps --tail=50 app
docker compose ps
curl -i http://127.0.0.1:5001/health
curl -s http://127.0.0.1:5001/metrics
```

| Probleem | Eerste controle |
|---|---|
| requirements.txt ontbreekt | Controleer de huidige projectmap |
| Applicatie niet bereikbaar | Controleer server, containerstatus en poort |
| HTTP 403 | Controleer de gebruikersrol en rechten |
| HTTP 500 | Bekijk de relevante foutmelding en logs |
| GHCR pull denied | Controleer package-rechten en tokenrechten |
| Pipeline mislukt | Bekijk de mislukte job in GitHub Actions |

De huidige healthcheck controleert de bereikbaarheid, maar niet de database of alle gebruikersfunctionaliteiten. De requestmetric bevat method- en path-labels, maar geen HTTP-statuscodelabel.

Zie [06 – Logging en monitoring](docs/06-logging-monitoring.md) voor de uitgevoerde incidentanalyse, de beperkingen en het alertingvoorstel.

## Gekende problemen

| Klacht | Onderwerp | Issue |
|---|---|---|
| K-003 | Zoekfunctie | [#1](https://github.com/veronikabiegel/novadesk-request-tracker/issues/1) |
| K-006 | Statuswijzigingen | [#2](https://github.com/veronikabiegel/novadesk-request-tracker/issues/2) |
| K-002 | Bevestigingsmelding en formulierfeedback | [#3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) |
| K-004 | Viewerrechten | [#4](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4) |
| K-011 | Healthcheck en monitoring | [#5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5) |

De onderzoeksresultaten staan in [03 – Analyse gebruikersklachten](docs/03-analyse-gebruikersklachten.md).

## Projectmanagement

De werkzaamheden worden opgevolgd via het [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2) en de [GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues).

Naast de vijf klachtenissues zijn er drie werkissues voor documentatie, Docker en CI/CD met monitoring:

- [#6 – Documentatie en onboarding](https://github.com/veronikabiegel/novadesk-request-tracker/issues/6)
- [#7 – Docker en setup](https://github.com/veronikabiegel/novadesk-request-tracker/issues/7)
- [#8 – CI/CD, logging en monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)

Het board ondersteunt de statussen Backlog, Te onderzoeken, In onderzoek, Gedocumenteerd en Afgewerkt. Raadpleeg het live board voor de actuele voortgang. De status van onderzoekswerk staat los van het daadwerkelijk oplossen van softwarefouten.

![GitHub Project Board](screenshots/github/11-project-board.png)

## AI-verantwoording

Bij dit project werd ChatGPT gebruikt voor technische ondersteuning, structurering en het uitwerken van documentatie op basis van de aangeleverde projectinformatie en eigen testresultaten. De precieze bijdrage, controle en reflectie staan in [07 – AI-gebruik en reflectie](docs/07-ai-gebruik-en-reflectie.md).

