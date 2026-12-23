# NovaDesk Request Tracker

Interne demoapplicatie voor het opvolgen van klantaanvragen bij NovaDesk.

Deze starterapp hoort bij de projectopdracht IT Landscape. De applicatie is bewust niet perfect. Je opdracht is om de applicatie professioneel te verkennen, problemen te onderzoeken, issues te maken, Docker/CI/CD op te zetten en documentatie te schrijven.

## Technologie

- Python
- Flask
- SQLite
- Flask-Login
- pytest

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 seed.py
flask run
```

Op Windows kan het activeren van de virtual environment anders verlopen.

## Testaccounts

De seed data bevat enkele gebruikers. Het standaardwachtwoord is ??? (Vraag maar aan Wim)

Voorbeelden:

- alice.admin@novadesk.local
- amir.agent@novadesk.local
- sara.support@novadesk.local
- victor.viewer@novadesk.local

## Tests

```bash
pytest
```

## Projectmanagement

De werkzaamheden voor de NovaDesk Request Tracker worden opgevolgd via GitHub Issues en een GitHub Project Board.

- [GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)
- [GitHub Labels](https://github.com/veronikabiegel/novadesk-request-tracker/labels)

Het Project Board bestaat uit vijf statussen:

- Backlog
- Te onderzoeken
- In onderzoek
- Gedocumenteerd
- Afgewerkt

### Project Board

![GitHub Project Board](screenshots/github/11-project-board.png)


## Docker en Docker Compose

De applicatie kan worden uitgevoerd met Docker Compose.

### Vereisten

- Docker Desktop of Docker Engine.
- Docker Compose.
- Een lokaal `.env`-bestand.

### Eerste installatie

Maak een lokaal configuratiebestand aan:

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

### Applicatie openen

- Applicatie: http://127.0.0.1:5001
- Healthcheck: http://127.0.0.1:5001/health
- Metrics: http://127.0.0.1:5001/metrics

### Containerstatus controleren

```bash
docker compose ps
```

### Logs bekijken

```bash
docker compose logs app
```

### Applicatie stoppen

```bash
docker compose down
```

De databasegegevens blijven behouden in het externe Docker-volume.

### Documentatie

Meer informatie over de implementatie, configuratie, testresultaten en bewijsstukken:

- [Docker-documentatie](docs/04-docker.md)
- [Developer onboarding](docs/developer-onboarding.md)
- [Logging en monitoring](docs/06-logging-monitoring.md)

![Applicatie via Docker Compose](screenshots/docker/12-compose-app.png)