# Developer onboarding – NovaDesk Request Tracker

## 1. Doel en doelgroep

NovaDesk Request Tracker is een interne Flask-demoapplicatie voor het registreren, bekijken en opvolgen van klantaanvragen. Medewerkers kunnen aanvragen aanmaken, zoeken en, afhankelijk van hun rol, wijzigen. Het dashboard geeft een overzicht van de aanvragen.

Deze handleiding is bedoeld voor een nieuwe developer of student die de applicatie wil opstarten, testen, begrijpen en verder onderhouden. De applicatie bevat gekende beperkingen die tijdens de projectopdracht IT Landscape werden onderzocht. De bijbehorende issues zijn niet automatisch opgeloste softwareproblemen.

- [Repository en README](../README.md)
- [Applicatieverkenning](01-applicatieverkenning.md)
- [Organisatiecontext](02-organisatiecontext.md)

## 2. Technologie en vereisten

| Technologie | Functie |
|---|---|
| Python 3.12 | Uitvoeringsomgeving gebruikt bij de projectsetup |
| Flask 3.0.3 | Webapplicatie en routes |
| Flask-SQLAlchemy 3.1.1 en SQLite | Databasetoegang en lokale gegevensopslag |
| Flask-Login 0.6.3 | Authenticatie en gebruikerssessies |
| Jinja2, HTML en CSS | Gebruikersinterface |
| python-dotenv | Lokale configuratie |
| pytest en pytest-flask | Automatische tests |
| Gunicorn | Webserver binnen Docker |
| prometheus-client | Technische metrics |
| Docker en Docker Compose | Containeromgeving |
| Git, GitHub Actions en GHCR | Versiebeheer, CI/CD en containerpublicatie |

Installeer Python 3.12, Git en, voor containergebruik, Docker Desktop of Docker Engine met de Compose-plugin. Een editor zoals VS Code is aanbevolen. De installatiecommando's hieronder zijn gericht op macOS en Linux.

Controleer de beschikbare versies:

```bash
python3.12 --version
git --version
docker --version
docker compose version
```

## 3. Projectstructuur

| Bestand of map | Functie |
|---|---|
| app/__init__.py | Applicatiefactory, initialisatie van extensies en registratie van blueprints |
| app/auth.py | Aanmelden, afmelden en controle van rollen |
| app/routes.py | Routes voor dashboard, aanvragen en gebruikers |
| app/services.py | Functionele verwerking, zoekfunctie, statusupdates en auditregistraties |
| app/models.py | SQLAlchemy-modellen |
| app/errors.py | Foutpagina's en HTTP-errorhandlers |
| app/monitoring.py | Healthcheck en metrics |
| app/templates/ | HTML-templates |
| app/static/ | CSS en andere statische bestanden |
| config.py | Applicatie- en testconfiguratie |
| run.py | Startpunt van de applicatie |
| seed.py | Initialisatie van demoaccounts en testaanvragen |
| instance/ | Lokale SQLite-opslag |
| requirements.txt | Python-dependencies |
| .env.example | Voorbeeld van lokale configuratie |
| tests/ | Geautomatiseerde tests en fixtures |
| Dockerfile | Containerimage bouwen |
| compose.yaml | Container, netwerk, volume en configuratie beheren |
| .github/workflows/ci-cd.yml | CI/CD-workflow |
| docs/ | Technische en gebruikersdocumentatie |
| screenshots/ | Bewijsstukken van het project |

## 4. Opstarten zonder Docker

### 4.1 Repository ophalen

```bash
git clone https://github.com/veronikabiegel/novadesk-request-tracker.git
cd novadesk-request-tracker
ls -a
```

Wanneer de repository al lokaal aanwezig is, open dan die bestaande projectmap. Controleer dat requirements.txt en run.py aanwezig zijn voordat je installatiecommando's uitvoert.

### 4.2 Virtual environment en dependencies

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Activeer de virtual environment opnieuw wanneer je later vanuit een nieuwe terminal wilt werken.

### 4.3 Configuratie

Maak alleen bij een eerste installatie een lokaal configuratiebestand aan:

```bash
cp .env.example .env
```

Open .env in de editor en stel een eigen geheime SECRET_KEY in. Een willekeurige waarde kan lokaal worden gegenereerd met:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Bewaar de gegenereerde waarde uitsluitend in de lokale .env. Deel ze niet via GitHub, screenshots of issues.

| Variabele | Lokale configuratie |
|---|---|
| FLASK_APP | run.py |
| FLASK_ENV | development in het oorspronkelijke voorbeeldbestand; Flask 3 gebruikt deze variabele niet om debugmodus te activeren |
| SECRET_KEY | Eigen geheime waarde voor sessies |
| DATABASE_URL | sqlite:///novadesk.db voor lokaal gebruik; in de container sqlite:////app/instance/novadesk.db |

Zonder DATABASE_URL gebruikt config.py een SQLite-bestand in instance/. De ingebouwde ontwikkelsleutel in config.py is niet geschikt voor productie. Een bestaande .env mag bij het volgen van deze handleiding niet worden overschreven.

### 4.4 Database en seed data

Bij een nieuwe, lege testdatabase:

```bash
python seed.py
```

**Waarschuwing:** seed.py verwijdert de bestaande tabellen en maakt ze opnieuw aan. Gebruik dit uitsluitend voor een nieuwe of bewust te resetten testdatabase. Maak zo nodig eerst een back-up. Voer het niet standaard bij iedere start uit.

De oorspronkelijke seed data bevat 25 aanvragen en vijf demoaccounts, waarvan één inactief is.

| Account | Rol |
|---|---|
| alice.admin@novadesk.local | admin |
| amir.agent@novadesk.local | agent |
| sara.support@novadesk.local | agent |
| victor.viewer@novadesk.local | viewer |
| nina.inactive@novadesk.local | inactieve viewer |

Vraag het demowachtwoord aan de lector. Gebruik geen echte klantgegevens in deze testomgeving.

### 4.5 Applicatie starten

```bash
python -m flask run --port 5001
```

Open [http://127.0.0.1:5001](http://127.0.0.1:5001). Meld je aan met een actief demoaccount en controleer het dashboard en de aanvragenlijst. Stop de ontwikkelserver met Ctrl+C.

Poort 5001 wordt hier bewust gekozen om conflicten met andere lokale processen, zoals een service die poort 5000 op macOS gebruikt, te vermijden.

![Lokaal opstartbewijs](../screenshots/07-local-startup.png)

## 5. Opstarten via Dockerfile

Stop eerst een eventuele lokale Flask-server of Compose-omgeving op dezelfde poort. Zorg dat Docker draait en dat .env aanwezig is.

```bash
docker build -t novadesk-request-tracker .
docker volume create novadesk-data
```

Initialiseer alleen een nieuwe, lege database in het volume:

```bash
docker run --rm \
  --env-file .env \
  -e DATABASE_URL=sqlite:////app/instance/novadesk.db \
  -v novadesk-data:/app/instance \
  novadesk-request-tracker python seed.py
```

Start vervolgens de container:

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

De hostpoort 5001 verwijst naar de containerpoort 5000. Open de applicatie via http://127.0.0.1:5001.

Stop en verwijder de afzonderlijk gestarte container voordat je Compose met dezelfde containernaam gebruikt:

```bash
docker stop novadesk-app
docker rm novadesk-app
```

Het volume blijft behouden. Verwijder het niet als je de gegevens wilt bewaren.

## 6. Opstarten via Docker Compose

De Compose-service heet app. Het externe volume novadesk-data wordt gemount op /app/instance. Deze werkwijze is aanbevolen voor herhaalbaar lokaal containergebruik.

```bash
docker volume create novadesk-data
docker compose config --quiet
docker compose build
```

Alleen indien de database in dit volume nog niet geïnitialiseerd is:

```bash
docker compose run --rm app python seed.py
```

Start de omgeving en controleer de status:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 app
curl -i http://127.0.0.1:5001/health
```

Open de applicatie via http://127.0.0.1:5001. Stop de omgeving met:

```bash
docker compose down
```

Het externe volume blijft behouden. Gebruik geen verwijdercommando's voor het volume zonder back-up en expliciete bedoeling om gegevens te wissen.

![Applicatie via Docker Compose](../screenshots/docker/12-compose-app.png)

Alle opstartmethodes, poortconfiguraties en eerdere bewijsstukken staan in [04 – Docker](04-docker.md).

## 7. Automatische tests

Voer de tests uit vanuit de projecthoofdmap in de geactiveerde virtual environment:

```bash
python -m pytest -v
```

| Testbestand | Onderwerp |
|---|---|
| tests/conftest.py | Testconfiguratie en fixtures |
| tests/test_auth.py | Authenticatie |
| tests/test_health.py | Monitoringendpoints |
| tests/test_permissions.py | Rechten |
| tests/test_requests.py | Aanvragen en zoekgedrag |

De TestingConfig gebruikt SQLite in het geheugen, zodat de tests de gewone lokale database niet hoeven te resetten.

Het eerder verzamelde CI-bewijs rapporteert 15 geslaagde automatische tests. Dit aantal staat los van de acht handmatige controles van de vanuit GHCR opgehaalde image. Een succesvolle testrun betekent niet dat alle gemelde klachten opgelost zijn.

![Lokale pytest-resultaten](../screenshots/ci-cd/01-local-pytest.png)

## 8. CI/CD en GitHub Container Registry

De [GitHub Actions-workflow](../.github/workflows/ci-cd.yml) automatiseert de installatie van dependencies, pytest, Docker-build en containerpublicatie naar GHCR op toegestane runs.

Controleer bij een wijziging eerst de lokale tests. Na een commit en push raadpleeg je het tabblad Actions. Een groene run toont dat de geconfigureerde stappen succesvol zijn; bij een rode run open je de mislukte job en bekijk je de logregels.

- [GitHub Actions-overzicht](https://github.com/veronikabiegel/novadesk-request-tracker/actions)
- [Eerder succesvolle GHCR-run](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51347339517)
- [Docker-build en publicatiejob](https://github.com/veronikabiegel/novadesk-request-tracker/actions/runs/51342125929/job/158616098658)
- [GitHub Package](https://github.com/veronikabiegel/novadesk-request-tracker/pkgs/container/novadesk-request-tracker)

De gepubliceerde image:

```text
ghcr.io/veronikabiegel/novadesk-request-tracker:latest
```

Indien de package private is, moet de developer beschikken over leesrechten. Meld je zo nodig aan met je eigen GitHub-gebruikersnaam en een classic personal access token met read:packages. Gebruik het token als wachtwoord in de loginprompt en neem het nooit op in de documentatie.

```bash
docker login ghcr.io -u JOUW_GITHUB_GEBRUIKERSNAAM
docker pull ghcr.io/veronikabiegel/novadesk-request-tracker:latest
docker image inspect ghcr.io/veronikabiegel/novadesk-request-tracker:latest --format '{{.Os}}/{{.Architecture}}'
docker logout ghcr.io
```

Controleer op Apple Silicon de imagearchitectuur. Gebruik een compatibele image of de beschikbare Docker-emulatie als dat nodig is. Raadpleeg [05 – CI/CD](05-ci-cd.md) voor de eerdere publicatie-, pull- en runtimecontroles.

## 9. Logging, monitoring en troubleshooting

### 9.1 Technische endpoints

| Endpoint | Functie | Beperking |
|---|---|---|
| /health | Basiscontrole van bereikbaarheid, geeft JSON met status ok | Controleert de database en individuele functies niet |
| /metrics | Prometheus-metrics, waaronder HTTP-requestteller per method en path | Geen statuscodelabel in de bestaande requestteller |

```bash
curl -i http://127.0.0.1:5001/health
curl -s http://127.0.0.1:5001/metrics
docker compose logs --timestamps --tail=50 app
```

Bij lokaal Flask-gebruik verschijnen logs in de terminal waarin de server draait. Bij Docker zijn technische logs beschikbaar via docker logs of docker compose logs. De detailpagina bevat daarnaast een auditoverzicht van aanvraagactiviteiten.

### 9.2 Foutscenario en reikwijdte

Tijdens het eerdere monitoringonderzoek veroorzaakte het opslaan van een aanvraag met lege titel een HTTP 500-fout en de melding ValueError: title is required. De healthcheck bleef HTTP 200 retourneren. Een gezonde container is dus geen bewijs dat alle functies werken.

![Foutlog bij lege titel](../screenshots/monitoring/03-error-log.png)

De bestaande metrics bieden geen directe telling van HTTP 500-responses op basis van statuscode. Een alert voor herhaalde HTTP 500-fouten kan de operationele opvolging verbeteren, maar vereist geschikte log- of statuscodemetrics. Het alertingvoorstel en de governanceafspraken staan in [06 – Logging en monitoring](06-logging-monitoring.md).

### 9.3 Veelvoorkomende problemen

| Probleem | Eerste controle of actie |
|---|---|
| requirements.txt niet gevonden | Controleer de huidige map met pwd en ls |
| ModuleNotFoundError | Activeer de virtual environment en installeer dependencies |
| Poort al in gebruik | Stop de andere lokale server of container; controleer de gekozen poort |
| ERR_CONNECTION_REFUSED | Controleer of Flask of Docker draait, de URL en de juiste hostpoort |
| Docker containernaam al in gebruik | Controleer docker ps -a; stop en verwijder alleen de bedoelde oude container |
| Extern volume ontbreekt | Maak novadesk-data aan met docker volume create novadesk-data |
| SQLite-fout of HTTP 500 | Bekijk de traceback, controleer DATABASE_URL en database-initialisatie; reset geen bestaande database zonder toestemming |
| HTTP 403 | Controleer de rol van de gebruiker en de uitgevoerde actie |
| GHCR pull denied | Controleer package-rechten, imageadres en tokenrechten; deel het token nooit |
| Pipeline rood | Open de mislukte job en onderzoek de eerste relevante foutmelding |

## 10. Bekende problemen en projectopvolging

De volgende klachten werden tijdens het project onderzocht en als issues geregistreerd. De aanwezigheid van documentatie of een afgesloten onderzoeksissue betekent niet dat de softwarefout werd opgelost.

| Klacht | Onderwerp | GitHub Issue |
|---|---|---|
| K-003 | Zoekfunctie en terugkeren naar volledig overzicht | [#1](https://github.com/veronikabiegel/novadesk-request-tracker/issues/1) |
| K-006 | Statuswijziging en feedback | [#2](https://github.com/veronikabiegel/novadesk-request-tracker/issues/2) |
| K-002 | Ontbrekende bevestiging en formulierfeedback | [#3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) |
| K-004 | Viewerrechten en zichtbaarheid van acties | [#4](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4) |
| K-011 | Beperkingen van healthcheck en monitoring | [#5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5) |

Andere werkpunten:

- [#6 – Documentatie en onboarding](https://github.com/veronikabiegel/novadesk-request-tracker/issues/6)
- [#7 – Docker en setup](https://github.com/veronikabiegel/novadesk-request-tracker/issues/7)
- [#8 – CI/CD, logging en monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)
- [Alle GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)

Volg de werkstatus op het projectboard. Voeg bij nieuwe problemen reproduceerstappen, verwacht en effectief resultaat, impact, prioriteit en eigen bewijs toe.

## 11. Eerste controles voor een nieuwe developer

- [ ] Repository lokaal geopend, projectstructuur bekeken.
- [ ] Lokale .env veilig geconfigureerd.
- [ ] Python-dependencies geïnstalleerd.
- [ ] Database beschikbaar zonder onbedoelde gegevensreset.
- [ ] Applicatie gestart via een gekozen opstartmethode.
- [ ] Demoaccount en belangrijkste schermen gecontroleerd.
- [ ] Pytest uitgevoerd en resultaat gecontroleerd.
- [ ] Healthcheck, metrics en logs bekeken.
- [ ] Gekende problemen en projectboard geraadpleegd.
- [ ] Bij wijzigingen: eigen branch, tests en review van de CI/CD-run.

Deze checklist is bedoeld voor de nieuwe developer en wordt bij een nieuwe installatie ingevuld. Er wordt hiermee geen nieuwe testuitvoering geclaimd.

## 12. Verdere documentatie

- [01 – Applicatieverkenning](01-applicatieverkenning.md)
- [02 – Organisatiecontext](02-organisatiecontext.md)
- [03 – Analyse gebruikersklachten](03-analyse-gebruikersklachten.md)
- [04 – Docker](04-docker.md)
- [05 – CI/CD](05-ci-cd.md)
- [06 – Logging en monitoring](06-logging-monitoring.md)
- [README](../README.md)

Deze handleiding is gestructureerd met AI-ondersteuning op basis van de oorspronkelijke broncode en de eerder verzamelde projectresultaten. De bestaande bewijsstukken en gekoppelde documentatie vormen de basis voor de technische controles. De instructies moeten bij wijzigingen in de applicatie of configuratie opnieuw worden nagekeken.
