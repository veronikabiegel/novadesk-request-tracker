# 04. Docker en Docker Compose

## 1. Inleiding

Voor NovaDesk Request Tracker werd een Docker-configuratie uitgewerkt om de applicatie op een reproduceerbare manier te kunnen installeren en uitvoeren.

Door gebruik te maken van Docker worden de applicatie, Python-versie en benodigde dependencies samengebracht in een gestandaardiseerde omgeving.

Docker Compose wordt gebruikt om de applicatieconfiguratie, netwerkpoorten, omgevingsvariabelen en permanente databaseopslag centraal te beheren.

## 2. Technische omgeving

| Onderdeel | Technologie |
|---|---|
| Besturingssysteem ontwikkelomgeving | macOS |
| Containerplatform | Docker Desktop |
| Programmeertaal | Python 3.12 |
| Webframework | Flask |
| Applicatieserver | Gunicorn |
| Database | SQLite |
| Containerbeheer | Docker Compose |
| Interne applicatiepoort | 5000 |
| Lokale toegangspoort | 5001 |

### 2.1 Docker-installatie

De beschikbaarheid van Docker en Docker Compose werd gecontroleerd met:

```bash
docker --version
docker compose version
docker info
```

![Docker-versies](../screenshots/docker/01-docker-version.png)

## 3. Dockerfile

De Dockerfile bevindt zich in de hoofdmap van de repository.

De Dockerfile bevat de instructies waarmee de Docker-image wordt opgebouwd.

### 3.1 Opbouw van de Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN mkdir -p /app/instance

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "1", "--threads", "4", "--timeout", "60", "--access-logfile", "-", "--error-logfile", "-", "run:app"]
```

### 3.2 Toelichting

| Instructie | Functie |
|---|---|
| FROM | Selecteert een Python 3.12-basisimage |
| WORKDIR | Definieert de werkmap binnen de container |
| ENV | Configureert het gedrag van Python |
| COPY requirements.txt | Kopieert de dependencieslijst |
| RUN pip install | Installeert de benodigde Python-packages |
| COPY . . | Kopieert de applicatiebestanden |
| RUN mkdir | Voorziet een map voor de SQLite-database |
| EXPOSE | Documenteert de interne applicatiepoort |
| CMD | Start de applicatie via Gunicorn |

![Dockerfile](../screenshots/docker/02-dockerfile.png)

## 4. Dockerignore

Het bestand `.dockerignore` voorkomt dat onnodige of gevoelige lokale bestanden in de Docker-image terechtkomen.

Onder andere de volgende bestanden worden uitgesloten:

- Lokale Python-omgeving.
- Git-bestanden.
- Lokale omgevingsvariabelen.
- Lokale SQLite-database.
- Python-cachebestanden.
- Documentatie en screenshots.

Hierdoor blijft de Docker-image overzichtelijk en wordt vermeden dat lokale configuratiegegevens onbedoeld worden verspreid.

## 5. Omgevingsvariabelen

De applicatie maakt gebruik van een lokaal `.env`-bestand.

| Variabele | Functie |
|---|---|
| FLASK_APP | Definieert het startbestand |
| FLASK_ENV | Beschrijft de ontwikkelomgeving |
| SECRET_KEY | Wordt gebruikt voor applicatiebeveiliging en sessies |
| DATABASE_URL | Definieert de databaseverbinding |

Het `.env`-bestand wordt niet opgenomen in GitHub of in de Docker-image.

Het bestand `.env.example` dient als voorbeeldconfiguratie voor nieuwe developers.

De gebruikte lokale ontwikkelconfiguratie is niet bedoeld als productieconfiguratie.

## 6. Docker-image bouwen

De Docker-image werd gebouwd met:

```bash
docker build -t novadesk-request-tracker .
```

![Docker build](../screenshots/docker/03-docker-build.png)

De beschikbaarheid van de image werd gecontroleerd met:

```bash
docker images
```

![Docker images](../screenshots/docker/04-docker-images.png)

## 7. Permanente databaseopslag

Voor de SQLite-database werd een afzonderlijk Docker-volume voorzien.

```bash
docker volume create novadesk-data
```

Het volume wordt gekoppeld aan `/app/instance` binnen de container.

De database werd eenmalig geïnitialiseerd met:

```bash
docker run --rm \
  --env-file .env \
  -v novadesk-data:/app/instance \
  novadesk-request-tracker \
  python seed.py
```

Het seed-script initialiseert de database met demonstratiegegevens.

Dit script mag niet opnieuw worden uitgevoerd wanneer bestaande gegevens behouden moeten blijven.

De lokale SQLite-database en de database binnen Docker worden afzonderlijk beheerd.

## 8. Docker-container uitvoeren

De applicatie werd aanvankelijk gestart met een afzonderlijk Docker-commando.

```bash
docker run -d \
  --name novadesk-app \
  -p 127.0.0.1:5001:5000 \
  --env-file .env \
  -v novadesk-data:/app/instance \
  novadesk-request-tracker
```

De containerstatus werd gecontroleerd met:

```bash
docker ps
```

![Docker-container](../screenshots/docker/05-docker-container.png)

De applicatie is lokaal bereikbaar via:

http://127.0.0.1:5001

![Applicatie binnen Docker](../screenshots/docker/06-docker-app.png)

De applicatiepoort binnen de container is 5000. Via port mapping wordt deze beschikbaar gesteld op poort 5001 van de lokale computer.

## 9. Docker-logging

De containerlogs kunnen worden geraadpleegd met:

```bash
docker logs novadesk-app
```

Voor live logging:

```bash
docker logs -f novadesk-app
```

De logs bevatten informatie over de applicatieserver, HTTP-requests en applicatiemeldingen.

![Docker-logs](../screenshots/docker/07-docker-logs.png)

## 10. Healthcheck

De health-endpoint is bereikbaar via:

http://127.0.0.1:5001/health

De endpoint retourneert:

```json
{
  "app": "NovaDesk Request Tracker",
  "status": "ok"
}
```

![Healthcheck](../screenshots/docker/08-docker-health.png)

De healthcheck toont aan dat de endpoint bereikbaar is.

Zoals vastgesteld tijdens het onderzoek van klacht K-011, biedt deze healthcheck geen volledige garantie dat alle applicatiefuncties correct werken.

## 11. Docker Compose

### 11.1 Doel

Docker Compose vereenvoudigt het starten en beheren van de applicatie.

In plaats van afzonderlijke Docker-commando's wordt de configuratie centraal bijgehouden in `compose.yaml`.

### 11.2 Configuratie

De Compose-configuratie bevat:

- De applicatieservice.
- De Dockerfile en imageconfiguratie.
- De containernaam.
- Port mapping.
- Omgevingsvariabelen.
- Permanente databaseopslag.
- Restartbeleid.
- Automatische healthcheck.

![Docker Compose-configuratie](../screenshots/docker/09-compose-config.png)

### 11.3 Applicatie bouwen en starten

```bash
docker compose up -d --build
```

![Docker Compose build](../screenshots/docker/10-compose-build.png)

### 11.4 Containerstatus

```bash
docker compose ps
```

De containerstatus kan hiermee worden gecontroleerd.

![Docker Compose containerstatus](../screenshots/docker/11-compose-ps.png)

### 11.5 Applicatietoegang

De applicatie blijft bereikbaar via:

http://127.0.0.1:5001

De login, het dashboard, de aanvragenlijst, aanvraagdetails, het gebruikersoverzicht en het aanvraagformulier werden gecontroleerd.

![Applicatie via Docker Compose](../screenshots/docker/12-compose-app.png)

### 11.6 Docker Compose-logging

```bash
docker compose logs app
```

Voor live logging:

```bash
docker compose logs -f app
```

![Docker Compose-logs](../screenshots/docker/13-compose-logs.png)

### 11.7 Automatische healthcheck

Docker Compose controleert periodiek of de health-endpoint bereikbaar is.

De healthstatus kan worden gecontroleerd met:

```bash
docker inspect --format='{{.State.Health.Status}}' novadesk-app
```

Tijdens het onderzoek werd de status `healthy` vastgesteld.

## 12. Databasepersistentie

### 12.1 Doel van de test

Het doel van deze test was controleren of databasegegevens behouden blijven wanneer de Docker-container wordt verwijderd en opnieuw aangemaakt.

### 12.2 Uitgevoerde stappen

1. Een nieuwe testaanvraag aanmaken.
2. Controleren of de aanvraag werd opgeslagen.
3. Het aanvraagnummer registreren.
4. Docker Compose stoppen met `docker compose down`.
5. Controleren of het Docker-volume behouden blijft.
6. Docker Compose opnieuw starten met `docker compose up -d`.
7. Dezelfde aanvraag opnieuw openen.

### 12.3 Resultaat

Tijdens het onderzoek werd aanvraag #26 aangemaakt.

De applicatielogs bevestigden dat deze aanvraag succesvol werd opgeslagen.

Na het opnieuw aanmaken van de container werd gecontroleerd of dezelfde aanvraag nog beschikbaar was.

De persistentietest bevestigde dat de databasegegevens behouden bleven dankzij het afzonderlijke Docker-volume.

![Databasepersistentie](../screenshots/docker/14-database-persistence.png)

## 13. Vastgestelde technische problemen

### 13.1 Gunicorn worker timeouts

Tijdens het testen van de applicatie binnen Docker Compose traden meerdere Gunicorn worker timeouts op.

De volgende meldingen werden vastgesteld:

```text
[CRITICAL] WORKER TIMEOUT
[ERROR] Error handling request (no URI read)
```

De logs toonden dat Gunicorn de betrokken worker stopte en automatisch een nieuwe worker startte.

![Gunicorn worker timeout](../screenshots/docker/15-gunicorn-worker-timeout.png)

### 13.2 Impact

De timeouts kunnen leiden tot:

- Tijdelijke vertragingen.
- Onderbroken HTTP-requests.
- Verminderde beschikbaarheid.
- Een negatieve gebruikerservaring.

Ondanks deze meldingen bleef de health-endpoint HTTP-status 200 retourneren tijdens verschillende controles.

Dit sluit aan bij de eerder vastgestelde beperkingen van de healthcheck in klacht K-011.

### 13.3 Technische aanpassing

De oorspronkelijke Gunicorn-configuratie werd aangepast.

| Parameter | Nieuwe waarde |
|---|---|
| Workers | 1 |
| Threads | 4 |
| Timeout | 60 seconden |

Het gebruik van meerdere threads maakt gelijktijdige verwerking van requests mogelijk.

Na de aanpassing werd de Docker-image opnieuw gebouwd en werd de applicatie opnieuw getest.

De database bleef behouden tijdens het opnieuw aanmaken van de container.

De exacte oorzaak van de oorspronkelijke timeouts werd niet definitief vastgesteld. Langdurige monitoring is nodig om te beoordelen of de aanpassing het probleem structureel verhelpt.

## 14. Overzicht van Docker-commando's

| Commando | Functie |
|---|---|
| docker build | Docker-image bouwen |
| docker images | Beschikbare images bekijken |
| docker ps | Actieve containers bekijken |
| docker logs | Containerlogs bekijken |
| docker volume ls | Docker-volumes bekijken |
| docker compose up -d --build | Applicatie bouwen en starten |
| docker compose up -d | Applicatie starten |
| docker compose ps | Compose-containerstatus bekijken |
| docker compose logs app | Applicatielogs bekijken |
| docker compose stop | Applicatie stoppen |
| docker compose restart | Applicatie herstarten |
| docker compose down | Container en netwerk verwijderen |
| docker compose config --quiet | Compose-configuratie valideren |

## 15. Beveiliging en aandachtspunten

Bij de Docker-implementatie werd rekening gehouden met:

- Het uitsluiten van lokale configuratiebestanden.
- Het uitsluiten van de lokale database uit de Docker-image.
- Het afzonderlijk beheren van databasegegevens.
- Het beperken van de gepubliceerde applicatiepoort tot localhost.
- Het gebruik van omgevingsvariabelen.
- Het beschikbaar maken van applicatielogs.

Voor een productieomgeving zijn bijkomende maatregelen nodig, zoals sterkere secrets, HTTPS, toegangsbeheer, een niet-root containergebruiker, databaseback-ups en uitgebreidere monitoring.

## 16. Gekoppelde GitHub Issues

| Issue | Onderwerp |
|---|---|
| [#7](https://github.com/veronikabiegel/novadesk-request-tracker/issues/7) | Docker containerization and setup |
| [#5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5) | Healthcheck en monitoring |
| [#8](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8) | CI/CD, logging en monitoring |

De opvolging gebeurt via het [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2).

## 17. Conclusie

De NovaDesk Request Tracker werd gecontaineriseerd met Docker en Docker Compose.

De implementatie voorziet een gestandaardiseerde applicatieomgeving, reproduceerbare installatie-instructies, permanente databaseopslag, containerlogging en een automatische healthcheck.

Tijdens het testen werden bijkomende technische aandachtspunten vastgesteld met betrekking tot Gunicorn worker timeouts en de beperkte functionaliteit van de bestaande healthcheck.

De Docker-implementatie vormt de basis voor de verdere automatisering van het project via CI/CD en GitHub Container Registry.
