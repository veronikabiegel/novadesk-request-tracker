# 01 Applicatieverkenning

## 1. Doel van de applicatie

NovaDesk Request Tracker is een interne webapplicatie die gebruikt wordt voor het registreren, beheren en opvolgen van klantaanvragen binnen de fictieve organisatie NovaDesk.

De applicatie wordt gebruikt door verschillende afdelingen, waaronder customer service, sales, teamleads en IT support. Medewerkers kunnen aanvragen bekijken, aanmaken, opzoeken en, afhankelijk van hun gebruikersrechten, aanpassen.

Het doel van de applicatie is om klantaanvragen centraal te beheren en de opvolging ervan overzichtelijker te maken.

## 2. Gebruikte technologieën

De NovaDesk Request Tracker maakt gebruik van verschillende technologieën.

| Technologie | Functie binnen het project |
|---|---|
| Python | Programmeertaal waarin de applicatie ontwikkeld is. |
| Flask | Webframework voor het uitvoeren van de webapplicatie. |
| SQLite | Database voor het opslaan van gebruikers en aanvragen. |
| SQLAlchemy | Communicatie tussen de Python-applicatie en de database. |
| Jinja2 | Genereren van dynamische HTML-pagina's. |
| Flask-Login | Beheren van gebruikerssessies en authenticatie. |
| HTML en CSS | Structuur en vormgeving van de gebruikersinterface. |
| pytest | Uitvoeren van automatische tests. |
| Git | Versiebeheer van de broncode. |
| GitHub | Online beheer van de repository, documentatie en issues. |

## 3. Repository en projectstructuur

Voor deze opdracht gebruik ik een eigen GitHub-repository waarin de broncode, documentatie en bewijsstukken van het project worden bijgehouden.

Voor het beheren van de repository maak ik gebruik van GitHub Desktop en Visual Studio Code.

**Link naar mijn GitHub-repository:** https://github.com/veronikabiegel/novadesk-request-tracker

### Projectstructuur

| Bestand of map | Beschrijving |
|---|---|
| `app/` | Bevat de belangrijkste broncode van de applicatie. |
| `app/templates/` | Bevat de HTML-templates van de verschillende schermen. |
| `app/static/` | Bevat de CSS voor de vormgeving. |
| `instance/` | Bevat de lokale SQLite-database. |
| `tests/` | Bevat de bestaande automatische tests. |
| `docs/` | Bevat de documentatie die ik tijdens deze opdracht opstel. |
| `screenshots/` | Bevat mijn screenshots en bewijsstukken. |
| `config.py` | Bevat de configuratie van de applicatie. |
| `run.py` | Bevat het startpunt van de applicatie. |
| `seed.py` | Initialiseert de database met voorbeeldgegevens. |
| `requirements.txt` | Bevat de benodigde Python-pakketten. |
| `.env.example` | Voorbeeldbestand voor de environment variables. |
| `.gitignore` | Bepaalt welke bestanden niet worden opgenomen in Git. |
| `README.md` | Bevat algemene informatie over het project. |

## 4. Lokale installatie op macOS

Ik voer deze opdracht uit op een MacBook met een Apple Silicon-processor (ARM64).

Voor de lokale installatie gebruik ik de volgende software:

- macOS
- Visual Studio Code
- Python 3.12
- Git 2.39.3
- GitHub Desktop
- Docker Desktop
- Docker Compose

Tijdens de eerste controle bleek dat Python 3.9.6 al geïnstalleerd was. Voor dit project heb ik gekozen om Python 3.12 te gebruiken.

Ik heb eerst geprobeerd Python via Homebrew te installeren. Hierbij kreeg ik een foutmelding omdat de map `/usr/local/Homebrew` niet beschrijfbaar was.

Om onnodige wijzigingen aan de systeemrechten te vermijden, heb ik Python 3.12 rechtstreeks geïnstalleerd via de officiële Python-website.

Vervolgens heb ik de starterapplicatie uitgepakt en geopend in Visual Studio Code.

## 5. Virtual environment en dependencies

Om de Python-pakketten van dit project gescheiden te houden van andere Python-projecten, maak ik gebruik van een virtual environment.

De virtual environment werd aangemaakt met het volgende commando:

```bash
python3.12 -m venv .venv
```

Vervolgens werd de virtual environment geactiveerd:

```bash
source .venv/bin/activate
```

De benodigde dependencies werden geïnstalleerd met:

```bash
python -m pip install -r requirements.txt
```

Het bestand `requirements.txt` bevat de Python-pakketten die nodig zijn om de applicatie en de automatische tests uit te voeren.

Door een virtual environment te gebruiken, worden de dependencies lokaal binnen het project geïnstalleerd en worden conflicten met andere Python-projecten beperkt.

## 6. Environment variables

De applicatie maakt gebruik van environment variables om bepaalde instellingen te configureren.

Hiervoor wordt lokaal een `.env`-bestand gebruikt.

| Environment variable | Waarde of voorbeeld | Functie |
|---|---|---|
| `FLASK_APP` | `run.py` | Verwijst naar het startpunt van de Flask-applicatie. |
| `FLASK_ENV` | `development` | Staat in de meegeleverde voorbeeldconfiguratie, maar heeft in Flask 3 geen effect meer. |
| `SECRET_KEY` | Eigen lokale sleutel | Wordt gebruikt voor het beveiligen van onder andere gebruikerssessies. |
| `DATABASE_URL` | `sqlite:///novadesk.db` | Bepaalt welke database gebruikt wordt. |

Het `.env`-bestand wordt niet opgenomen in de GitHub-repository, omdat het gevoelige configuratiegegevens kan bevatten.

Het bestand `.env.example` dient als voorbeeld voor andere developers die de applicatie lokaal willen installeren.

## 7. Database en seed data

De NovaDesk Request Tracker maakt gebruik van SQLite als database.

In de database worden onder andere gebruikers, klantaanvragen, opmerkingen en auditlogs opgeslagen.

Om de database te initialiseren met voorbeeldgegevens wordt het volgende commando gebruikt:

```bash
python seed.py
```

Het bestand `seed.py` maakt de database opnieuw aan en vult deze met demoaccounts en voorbeeldaanvragen.

Hierdoor kan de applicatie getest worden zonder eerst alle gegevens handmatig te moeten invoeren.

Het opnieuw uitvoeren van dit commando kan bestaande lokale gegevens verwijderen. Daarom moet het voorzichtig gebruikt worden.

## 8. Applicatie lokaal opstarten

De applicatie werd lokaal opgestart zonder gebruik te maken van Docker.

Hiervoor gebruik ik het volgende commando:

```bash
python -m flask run --port 5001
```

Ik gebruik poort 5001 om mogelijke conflicten met andere macOS-diensten op poort 5000 te vermijden.

De applicatie is lokaal bereikbaar via:

http://127.0.0.1:5001

Na het opstarten kon ik de applicatie openen in mijn browser en succesvol inloggen.

### Bewijs van de draaiende applicatie

![Lokaal draaiende Flask-applicatie](../screenshots/07-local-startup.png)

## 9. Beschikbare schermen

### 9.1 Loginscherm

Via het loginscherm kunnen gebruikers zich aanmelden met hun e-mailadres en wachtwoord.

De applicatie controleert de ingevoerde gegevens voordat de gebruiker toegang krijgt tot de andere schermen.

![Loginscherm](../screenshots/01-login.png)

### 9.2 Dashboard

Het dashboard geeft een algemeen overzicht van de klantaanvragen. Gebruikers kunnen hier statistieken over de aanvragen raadplegen.

Het dashboard dient als startpunt na het aanmelden.

![Dashboard](../screenshots/02-dashboard.png)

### 9.3 Aanvragenoverzicht

Het aanvragenoverzicht toont de geregistreerde klantaanvragen.

Gebruikers kunnen vanuit dit scherm aanvragen opzoeken en openen om meer informatie te bekijken.

![Aanvragenoverzicht](../screenshots/03-requests.png)

### 9.4 Detailpagina van een aanvraag

De detailpagina toont meer informatie over een specifieke klantaanvraag.

Hier kan de gebruiker onder andere de titel, omschrijving, status, prioriteit en toegewezen medewerker bekijken.

Afhankelijk van de gebruikersrechten kan een aanvraag ook bewerkt worden.

![Detailpagina van een aanvraag](../screenshots/04-request-detail.png)

### 9.5 Nieuwe aanvraag

Via dit formulier kunnen nieuwe klantaanvragen geregistreerd worden.

De gebruiker kan verschillende gegevens invoeren, zoals de titel, omschrijving, categorie en prioriteit van de aanvraag.

![Formulier voor een nieuwe aanvraag](../screenshots/05-new-request.png)

### 9.6 Gebruikersbeheer

Het scherm voor gebruikersbeheer geeft een overzicht van de geregistreerde gebruikers en hun rollen.

Volgens de broncode is dit scherm uitsluitend toegankelijk voor gebruikers met de Admin-rol.

![Gebruikersbeheer](../screenshots/06-users.png)

## 10. Gebruikersrollen

Binnen de NovaDesk Request Tracker bestaan drie technische gebruikersrollen: Admin, Agent en Viewer.

### Admin

Een administrator beschikt volgens de broncode over rechten om aanvragen te bekijken en te bewerken. Daarnaast heeft een administrator toegang tot het gebruikersoverzicht.

### Agent

Een agent is verantwoordelijk voor het behandelen en opvolgen van klantaanvragen. Volgens de broncode kan een agent aanvragen bekijken en bewerken, maar heeft deze geen toegang tot het gebruikersoverzicht.

### Viewer

Een viewer is bedoeld voor gebruikers die informatie over aanvragen moeten kunnen raadplegen. Volgens de toegangscontrole in de broncode mag een viewer bestaande aanvragen niet bewerken.

### Beschikbare demoaccounts

| Gebruiker | E-mailadres | Rol |
|---|---|---|
| Alice | alice.admin@novadesk.local | Admin |
| Amir | amir.agent@novadesk.local | Agent |
| Sara | sara.support@novadesk.local | Agent |
| Victor | victor.viewer@novadesk.local | Viewer |
| Nina | nina.inactive@novadesk.local | Inactieve Viewer |

### Eigen onderzoek naar gebruikersrechten

Onderstaande tabel wordt ingevuld op basis van mijn eigen tests in de applicatie.

| Functie | Admin | Agent | Viewer |
|---|---|---|---|
| Kan inloggen | Ja | Ja | Ja |
| Kan dashboard bekijken | Ja | Ja | Ja |
| Kan aanvragen bekijken | Ja | Ja | Ja |
| Ziet Edit-knop | Ja | Ja | Nee |
| Kan aanvragen bewerken | Ja | Ja | Nee |
| Kan gebruikersbeheer openen | Ja | Ja | Nee |

### Inactieve gebruiker

Naast de drie gebruikersrollen bevat de applicatie ook een inactief demoaccount.

Resultaat van mijn aanmeldpoging met inactive account: error 403 — Action not allowed

## 11. Eerste observaties en problemen

Tijdens de installatie en eerste verkenning van de applicatie ben ik enkele technische problemen tegengekomen.

### 11.1 Verouderde Python-versie

Op mijn Mac was oorspronkelijk Python 3.9.6 geïnstalleerd.

Ik heb Python 3.12 geïnstalleerd om voor dit project een recentere ontwikkelomgeving te gebruiken.

### 11.2 Probleem met Homebrew

Tijdens de installatie van Python via Homebrew kreeg ik de volgende foutmelding:

```text
/usr/local/Homebrew is not writable.
```

Hierdoor kon ik Python niet via Homebrew installeren.

Ik heb dit opgelost door Python rechtstreeks via de officiële Python-website te installeren, zonder de bestaande systeemrechten te wijzigen.

### 11.3 Verkeerde projectmap

Tijdens het installeren van de dependencies kreeg ik de volgende foutmelding:

```text
ERROR: Could not open requirements file:
[Errno 2] No such file or directory: 'requirements.txt'
```

De oorzaak was dat mijn terminal geopend was in de bovenliggende map `IT-Landscape` in plaats van de eigenlijke projectmap.

Ik heb dit opgelost door naar de juiste projectmap te navigeren:

```bash
cd "novadesk-request-tracker 3"
```

Vervolgens kon ik verdergaan met de installatie van de dependencies.

Hieruit heb ik geleerd dat het belangrijk is om eerst te controleren in welke map de terminal geopend is voordat ik installatiecommando's uitvoer.

### 11.4 Eerste functionele observaties

### 11.4 Eerste functionele observaties

Tijdens de eerste verkenning van de NovaDesk Request Tracker heb ik aandacht besteed aan de functionaliteit, gebruiksvriendelijkheid, navigatie en gebruikersrechten van de applicatie.

#### 11.4.1 Foutmeldingen en gebruiksvriendelijkheid

**Observatie:**  
Sommige foutmeldingen binnen de applicatie zijn te algemeen. De gebruiker krijgt onvoldoende informatie over wat er precies fout is gegaan.

**Impact:**  
Gebruikers zonder technische kennis weten mogelijk niet hoe ze het probleem zelfstandig kunnen oplossen. Hierdoor kunnen onnodige meldingen bij IT support ontstaan.

**Verbeteringsvoorstel:**  
De algemene foutmeldingen vervangen door duidelijke, contextgebonden foutmeldingen die uitleggen wat er misgelopen is en welke actie de gebruiker kan ondernemen.

#### 11.4.2 Gebruikersrechten

**Observatie:**  
Bepaalde actieknoppen zijn mogelijk zichtbaar voor gebruikers die niet over de nodige rechten beschikken om deze acties uit te voeren.

**Impact:**  
Dit kan verwarring en frustratie veroorzaken wanneer een gebruiker een actie probeert uit te voeren die niet toegestaan is.

**Verbeteringsvoorstel:**  
De zichtbaarheid van actieknoppen afstemmen op de rechten van de aangemelde gebruiker.

#### 11.4.3 Feedback na gebruikersacties

**Observatie:**  
De aanwezigheid van bevestigingsmeldingen na het aanmaken of aanpassen van aanvragen is een aandachtspunt.

**Impact:**  
Wanneer een bevestigingsmelding ontbreekt, kan de gebruiker onzeker zijn of een actie succesvol werd uitgevoerd.

**Verbeteringsvoorstel:**  
Duidelijke bevestigingsmeldingen voorzien na het succesvol aanmaken, aanpassen of opslaan van een aanvraag.

#### 11.4.4 Navigatie en structuur

**Positieve observatie:**  
De applicatie beschikt over een eenvoudige navigatiestructuur met afzonderlijke schermen voor het dashboard, het aanvragenoverzicht en het aanmaken van aanvragen.

**Meerwaarde:**  
Deze structuur ondersteunt een overzichtelijke registratie en opvolging van klantaanvragen.

**Verbeteringsvoorstel:**  
De bestaande eenvoudige navigatiestructuur behouden bij toekomstige uitbreidingen van de applicatie.

#### 11.4.5 Algemene conclusie

De NovaDesk Request Tracker biedt een functionele basis voor het beheren en opvolgen van klantaanvragen. Er zijn echter mogelijke verbeterpunten op het gebied van gebruiksvriendelijkheid, foutmeldingen, gebruikersrechten en feedback na gebruikersacties.

Deze aandachtspunten kunnen tijdens de verdere analyse van de gebruikersklachten uitgebreider onderzocht worden.

## 12. Conclusie

Tijdens deze eerste fase heb ik de NovaDesk Request Tracker lokaal geïnstalleerd en opgestart op macOS.

Ik heb de gebruikte technologieën, projectstructuur, configuratie en beschikbare schermen verkend. Daarnaast heb ik screenshots verzameld als bewijs van de lokale werking van de applicatie.

Tijdens de installatie ben ik enkele problemen tegengekomen die ik heb onderzocht en opgelost.

Deze applicatieverkenning vormt de basis voor de volgende onderdelen van het project, waaronder het onderzoeken van gebruikersklachten, het registreren van GitHub Issues en het opzetten van Docker en CI/CD.