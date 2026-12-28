# 06 – Logging en monitoring

## 1. Inleiding

Binnen NovaDesk Request Tracker worden de bestaande logging- en monitoringfunctionaliteiten onderzocht om technische problemen beter te kunnen detecteren, analyseren en opvolgen.

Het onderzoek richt zich op applicatielogs, Docker-logs, healthchecks, Prometheus-metrics en alerting.

De resultaten, beperkingen, bewijsstukken en verbeteringsvoorstellen worden in dit document bijgehouden.

### 1.1 Doelstellingen

- Inzicht verkrijgen in de bestaande loggingconfiguratie.
- Technische fouten gemakkelijker detecteren.
- Gebruikersactiviteiten en waarschuwingen analyseren.
- De beschikbaarheid van de applicatie onderzoeken.
- De bestaande monitoringfunctionaliteiten beoordelen.
- Beperkingen van logging en monitoring identificeren.
- Een concrete alertregel uitwerken.
- IT Support ondersteunen bij incidentonderzoek.
- Technische processen reproduceerbaar documenteren.

## 2. Projectmanagement

Dit onderzoek maakt deel uit van:

- [Issue #8 – Implement CI/CD pipeline, application logging and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)
- [Issue #5 – K-011 – Healthcheck and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5)

Andere relevante gebruikersklachten zijn:

- [Issue #2 – K-006 – Resolved status](https://github.com/veronikabiegel/novadesk-request-tracker/issues/2)
- [Issue #3 – K-002 – Missing confirmation](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3)
- [Issue #4 – K-004 – Viewer permissions](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4)

De voortgang wordt bijgehouden via het [NovaDesk Request Tracker Project Board](https://github.com/users/veronikabiegel/projects/2).

**Status: Onderzoek en documentatie afgerond.** De vastgestelde softwareproblemen en voorgestelde monitoringuitbreidingen zijn niet opgelost of geïmplementeerd; verdere technische opvolging blijft mogelijk via de gekoppelde issues.

### 2.1 Onderzoeksomgeving

Het onderzoek werd uitgevoerd binnen de bestaande Docker Compose-omgeving.

| Onderdeel | Configuratie |
|---|---|
| Applicatie | NovaDesk Request Tracker |
| Programmeertaal | Python |
| Framework | Flask |
| Applicatieserver | Gunicorn |
| Database | SQLite |
| Containerplatform | Docker |
| Containerbeheer | Docker Compose |
| Container | novadesk-app |
| Service | app |
| Databasevolume | novadesk-data |
| Hostpoort | 5001 |
| Containerpoort | 5000 |
| Metrics | Prometheus Client |

### 2.2 Beschikbare endpoints

| Onderdeel | URL |
|---|---|
| Applicatie | http://127.0.0.1:5001 |
| Healthcheck | http://127.0.0.1:5001/health |
| Metrics | http://127.0.0.1:5001/metrics |

Tijdens de voorbereiding werd gecontroleerd of de Docker-container actief was, de applicatie bereikbaar was, het databasevolume behouden bleef en de healthcheck en metrics beschikbaar waren.

De bestaande database werd niet opnieuw geïnitialiseerd.

## 3. Onderzoek van de bestaande loggingconfiguratie

### 3.1 Doelstelling

De bestaande loggingconfiguratie wordt onderzocht om inzicht te krijgen in de technische registratie van gebruikersacties, waarschuwingen en applicatiefouten.

Het onderzoek omvat de volgende bestanden:

| Bestand | Onderzoeksdoel |
|---|---|
| app/__init__.py | Centrale loggingconfiguratie |
| app/auth.py | Authenticatie en toegangscontrole |
| app/routes.py | Applicatieroutes en gebruikersactiviteiten |
| app/services.py | Bedrijfslogica en technische fouten |
| app/errors.py | HTTP-foutafhandeling |
| app/models.py | Auditlogging en databasemodellen |
| Dockerfile | Loggingconfiguratie van Gunicorn |
| compose.yaml | Containeromgeving |

Tijdens het broncodeonderzoek werden geen functionele wijzigingen aangebracht aan de applicatie.

### 3.2 Centrale loggingconfiguratie

De centrale loggingconfiguratie bevindt zich in `app/__init__.py`.

De applicatie gebruikt de standaard loggingmodule van Python.

Het geconfigureerde minimumlogniveau is INFO.

De loggingconfiguratie bevat de volgende onderdelen:

| Onderdeel | Functie |
|---|---|
| logging.basicConfig() | Algemene loggingconfiguratie |
| logging.INFO | Minimumlogniveau |
| %(levelname)s | Logniveau |
| %(name)s | Naam van de logger |
| %(message)s | Inhoud van het logbericht |
| app.logger | Flask-applicatielogger |

Het geconfigureerde Python-logformaat bevat het logniveau, de loggernaam en het logbericht.

Een timestamp is niet expliciet opgenomen in dit logformaat. Andere logginglagen, zoals Gunicorn en Docker, kunnen wel tijdstippen toevoegen.

![Centrale loggingconfiguratie](../screenshots/monitoring/11-logging-configuration.png)

### 3.3 Onderzochte logniveaus

Python ondersteunt verschillende standaardlogniveaus.

| Logniveau | Numerieke waarde | Betekenis |
|---|---:|---|
| DEBUG | 10 | Gedetailleerde technische informatie |
| INFO | 20 | Normale applicatieactiviteiten |
| WARNING | 30 | Onverwachte of ongewenste gebeurtenissen |
| ERROR | 40 | Technische fouten |
| CRITICAL | 50 | Zeer ernstige technische problemen |

De onderzochte NovaDesk-implementatie gebruikt expliciete INFO-, WARNING- en ERROR-aanroepen.

DEBUG-meldingen worden bij het ingestelde minimumlogniveau normaal gefilterd.

#### 3.3.1 Overzicht van loggingaanroepen

De loggingaanroepen kunnen worden opgezocht met:

```bash
grep -Rn --include="*.py" "logger\." app/
```

![Overzicht van loggingaanroepen](../screenshots/monitoring/12-logging-source-overview.png)

Het overzicht van de expliciete loggingaanroepen is:

| Bestand | INFO | WARNING | ERROR |
|---|---:|---:|---:|
| app/__init__.py | 1 | 0 | 0 |
| app/auth.py | 2 | 2 | 0 |
| app/routes.py | 1 | 1 | 0 |
| app/services.py | 2 | 1 | 2 |
| **Totaal** | **6** | **4** | **2** |

De aantallen kunnen worden gecontroleerd met:

```bash
grep -R --include="*.py" "logger\.info(" app/ | wc -l
grep -R --include="*.py" "logger\.warning(" app/ | wc -l
grep -R --include="*.py" "logger\.error(" app/ | wc -l
```

![Aantal expliciete loggingaanroepen](../screenshots/monitoring/17-logging-counts.png)

Deze aantallen hebben betrekking op loggingaanroepen in de broncode en niet op het aantal daadwerkelijk geregistreerde gebeurtenissen.

### 3.4 Authenticatielogging

Het bestand `app/auth.py` bevat logging voor authenticatie en toegangscontrole.

De onderzochte gebeurtenissen omvatten:

| Gebeurtenis | Logniveau |
|---|---|
| Succesvolle login | INFO |
| Mislukte login | WARNING |
| Uitloggen | INFO |
| Ongeoorloofde actie via de role_required-decorator | WARNING |

Deze meldingen ondersteunen IT Support bij het onderzoeken van authenticatieproblemen en ongeoorloofde gebruikersactiviteiten.

De beschikbare gebruikerscontext verschilt per melding.

Sommige meldingen bevatten een e-mailadres, terwijl andere waarschuwingen geen expliciete gebruikersidentificatie bevatten.

De aanwezigheid van een rechtencontrolefunctie betekent niet automatisch dat deze functie door iedere beveiligde applicatieroute wordt gebruikt.

### 3.5 Logging van applicatieroutes

Het bestand `app/routes.py` bevat logging voor bepaalde gebruikersactiviteiten.

#### 3.5.1 Openen van een aanvraag

Wanneer een gebruiker een aanvraag opent, wordt een INFO-melding geregistreerd.

```python
current_app.logger.info(
    "Request %s opened by %s",
    request_id,
    current_user.email
)
```

De melding bevat het aanvraag-ID en het e-mailadres van de gebruiker.

Hierdoor kan IT Support bepaalde gebruikersactiviteiten terugvinden in de technische logs.

#### 3.5.2 Ongeoorloofde bewerkingspoging

Wanneer een gebruiker zonder voldoende rechten een aanvraag probeert te bewerken, wordt een WARNING-melding geregistreerd.

```python
if not can_edit_request(current_user):
    current_app.logger.warning(
        "Unauthorized edit attempt by %s",
        getattr(current_user, "email", "anonymous")
    )
    abort(403)
```

De applicatie weigert vervolgens de toegang met HTTP 403.

Deze logging is rechtstreeks relevant voor gebruikersklacht K-004.

De WARNING-melding bevat het e-mailadres van de gebruiker, maar geen expliciet aanvraag-ID.

![INFO- en WARNING-logging in routes.py](../screenshots/monitoring/16-routes-logging.png)

### 3.6 Logging van bedrijfslogica

Het bestand `app/services.py` bevat logging voor technische validatie en bedrijfsactiviteiten.

#### 3.6.1 Overzicht

| Gebeurtenis | Logniveau |
|---|---|
| Ontbrekende titel | ERROR |
| Ongeldige categorie | ERROR |
| Aanvraag aangemaakt | INFO |
| Statuswijziging geweigerd | WARNING |
| Aanvraag bijgewerkt | INFO |

#### 3.6.2 Technische validatiefouten

Wanneer een aanvraag zonder geldige titel of categorie wordt aangeboden, registreert de applicatie een ERROR-melding.

De servicefunctie veroorzaakt vervolgens een ValueError.

Deze logging is relevant voor het onderzoeken van de eerder vastgestelde HTTP 500-fouten bij onvolledige aanvraagformulieren.

![ERROR-logging in services.py](../screenshots/monitoring/13-service-error-logging.png)

#### 3.6.3 Geweigerde statuswijzigingen

Wanneer een niet-ondersteunde statuswaarde wordt aangeboden, registreert de applicatie een WARNING-melding.

Deze logging is rechtstreeks relevant voor gebruikersklacht K-006.

De melding ondersteunt het identificeren van geweigerde statuswijzigingen.

#### 3.6.4 Succesvolle aanvraagactiviteiten

Het aanmaken en bijwerken van aanvragen genereert INFO-meldingen.

Deze meldingen bevatten onder andere het aanvraag-ID en gebruikersinformatie.

Een algemene INFO-melding over een bijgewerkte aanvraag kan ook verschijnen wanneer een specifieke statuswijziging geweigerd werd.

Andere wijzigingen kunnen namelijk wel opgeslagen worden.

Een algemene succesmelding betekent daardoor niet automatisch dat iedere gevraagde wijziging succesvol werd uitgevoerd.

### 3.7 Error handlers

Het bestand `app/errors.py` bevat foutafhandeling voor verschillende HTTP-statuscodes.

| HTTP-statuscode | Betekenis |
|---|---|
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

De error handlers bepalen welke foutpagina aan de gebruiker wordt getoond.

De onderzochte error handlers bevatten zelf geen expliciete loggingaanroepen.

Dit betekent niet dat de bijbehorende fouten nergens worden geregistreerd. Flask kan technische exceptions registreren en Gunicorn kan HTTP-statuscodes opnemen in zijn accesslogs.

![HTTP-error handlers](../screenshots/monitoring/18-error-handlers.png)

#### 3.7.1 Verschil tussen foutafhandeling en logging

| Onderdeel | Doel |
|---|---|
| Error handler | Een geschikte foutresponse aan de gebruiker tonen |
| Applicatielogging | Technische informatie registreren |
| Accesslogging | HTTP-verzoeken en responses registreren |
| Auditlogging | Gebruikersacties traceerbaar maken |

Deze mechanismen ondersteunen verschillende onderdelen van technische ondersteuning en incidentonderzoek.

### 3.8 Auditlogging

#### 3.8.1 Doelstelling

Naast technische applicatielogging beschikt NovaDesk Request Tracker over auditlogging.

Auditlogging ondersteunt de traceerbaarheid van gebruikersacties en draagt bij aan governance, verantwoordelijkheid en incidentonderzoek.

#### 3.8.2 Databasemodel

Het AuditLog-model bevindt zich in `app/models.py`. De auditregistraties worden opgeslagen in de SQLite-databasetabel `audit_logs`.

| Veld | Functie |
|---|---|
| id | Unieke identificatie van de auditregistratie |
| user_id | Identificatie van de uitvoerende gebruiker |
| action | Uitgevoerde actie |
| entity_type | Type object |
| entity_id | Identificatie van het betrokken object |
| message | Beschrijving van de gebeurtenis |
| created_at | Tijdstip van de gebeurtenis |

![AuditLog-databasemodel](../screenshots/monitoring/19-auditlog-model.png)

#### 3.8.3 Technische implementatie

De functie `write_audit_log()` bevindt zich in `app/services.py`.

Deze functie maakt een AuditLog-object aan en voegt dit toe aan de databasesessie.

De definitieve opslag gebeurt wanneer de aanroepende servicefunctie een databasecommit uitvoert.

![Functie voor auditlogging](../screenshots/monitoring/20-auditlog-function.png)

De werking kan als volgt worden weergegeven:

```mermaid
flowchart TD
    A[Gebruikersactie] --> B[Servicefunctie]
    B --> C[write_audit_log]
    C --> D[AuditLog-object]
    D --> E[Databasesessie]
    E --> F[Databasecommit]
    F --> G[SQLite audit_logs]
```

#### 3.8.4 Geregistreerde acties

De onderzochte servicefuncties voorzien auditregistraties voor het aanmaken en bijwerken van aanvragen.

| Gebeurtenis | Auditactie | Technische logging |
|---|---|---|
| Aanvraag aangemaakt | create | INFO |
| Aanvraag bijgewerkt | update | INFO |

Hierdoor kunnen succesvolle aanvraagactiviteiten zowel via technische logs als via opgeslagen auditregistraties worden onderzocht.

![Auditlogging bij het bijwerken van aanvragen](../screenshots/monitoring/21-auditlog-update.png)

#### 3.8.5 Weergave in de applicatie

De detailpagina van een aanvraag bevat een onderdeel Audit log.

De oorspronkelijke template toont het tijdstip en het bericht van iedere auditregistratie.

Hoewel het gebruikers-ID in het databasemodel wordt opgeslagen, wordt de uitvoerende gebruiker niet expliciet weergegeven in dit auditoverzicht.

![Auditoverzicht in de applicatie](../screenshots/monitoring/23-auditlog-application.png)

#### 3.8.6 Vastgestelde beperkingen

Tijdens het broncodeonderzoek werden de volgende beperkingen geïdentificeerd:

- Bij het toevoegen van commentaar wordt geen afzonderlijke auditregistratie aangemaakt.
- Algemene updateberichten geven niet aan welke specifieke velden gewijzigd werden.
- Oude en nieuwe veldwaarden worden niet afzonderlijk opgeslagen in de onderzochte auditregistraties.
- De uitvoerende gebruiker wordt niet expliciet weergegeven in het auditoverzicht.
- Een geweigerde statuswijziging kan samengaan met een algemene update-auditregistratie.

![Ontbrekende afzonderlijke auditregistratie voor commentaar](../screenshots/monitoring/22-auditlog-limitation.png)

Deze beperkingen verminderen de nauwkeurigheid en volledigheid van de audittrail.

#### 3.8.7 Verschil tussen technische logging en auditlogging

| Eigenschap | Technische logging | Auditlogging |
|---|---|---|
| Doel | Technische diagnose | Traceerbaarheid |
| Opslag | Logoutput | SQLite-database |
| Gebruikerscontext | Afhankelijk van de melding | Gebruikers-ID |
| Gebeurtenissen | INFO, WARNING en ERROR | Bedrijfs- en gebruikersacties |
| Raadplegen | Terminal en Docker | Applicatie en database |
| Doelgroep | IT Support en developers | Beheerders en bevoegde medewerkers |

#### 3.8.8 Verbeteringsvoorstellen

Mogelijke verbeteringen zijn:

- Afzonderlijke auditregistraties voor toegevoegde comments.
- Registratie van specifieke veldwijzigingen.
- Registratie van relevante oude en nieuwe waarden.
- Weergave van de uitvoerende gebruiker voor bevoegde medewerkers.
- Duidelijk onderscheid tussen succesvolle en geweigerde wijzigingen.
- Bescherming van auditgegevens tegen ongeoorloofde toegang en wijzigingen.
- Vastleggen van bewaartermijnen voor auditgegevens.

Bij het uitbreiden van auditregistraties moet rekening worden gehouden met privacy, gegevensminimalisatie en toegangsrechten.

Deze verbeteringen worden voorgesteld, maar werden tijdens dit onderzoek niet geïmplementeerd.

#### 3.8.9 Conclusie

De bestaande applicatie beschikt over een basisimplementatie voor auditlogging.

De auditregistraties ondersteunen de traceerbaarheid van het aanmaken en wijzigen van aanvragen, maar bieden onvoldoende detail om iedere afzonderlijke wijziging volledig te reconstrueren.

Technische logging en auditlogging vullen elkaar aan bij incidentonderzoek en operationele ondersteuning.

Tijdens het broncodeonderzoek werden geen wijzigingen aangebracht aan de applicatiecode of het databaseschema. De praktische tests konden wel gewone testgegevens en auditregistraties aanmaken.

### 3.9 Docker-loggingconfiguratie

#### 3.9.1 Gunicorn

De onderzochte Dockerfile start Flask via Gunicorn met één worker, vier threads en een timeout van 60 seconden. Met `--access-logfile -` en `--error-logfile -` worden de accesslogs en errorlogs naar standaarduitvoer en standaardfoutuitvoer gestuurd. Docker kan beide logstromen verzamelen.

![Gunicorn-loggingconfiguratie](../screenshots/monitoring/24-gunicorn-logging-config.png)

#### 3.9.2 Docker logging driver

De volgende commando's werden uitgevoerd:

```bash
docker inspect novadesk-app --format '{{.HostConfig.LogConfig.Type}}'
docker inspect novadesk-app --format '{{json .HostConfig.LogConfig}}'
docker info --format '{{.LoggingDriver}}'
```

Effectieve terminaloutput:

```text
local
{"Type":"local","Config":{}}
local
```

Zowel de container als de Docker-engine gebruiken de driver `local`. Er waren geen afzonderlijke loggingopties zichtbaar in de inspectie-output. In het onderzochte Compose-bestand werd geen afzonderlijke loggingsectie ingesteld. De driver ondersteunt logrotatie, maar de exacte effectieve bewaartermijn en rotatielimieten werden niet gemeten. De logs vormen geen afzonderlijk centraal logarchief.

![Docker logging driver](../screenshots/monitoring/15-docker-logging-driver.png)

### 3.10 Logging met timestamps

```bash
docker compose logs --timestamps --tail=20 app
docker compose logs --tail=20 app
```

Een effectieve logregel van 23 december 2026:

```text
novadesk-app | 2026-12-23T15:03:21.447157379Z 127.0.0.1 - - [23/Dec/2026:15:03:21 +0000] "GET /health HTTP/1.1" 200 49 "-" "Python-urllib/3.12"
```

Zonder `--timestamps` bleef het Gunicorn-tijdstip aanwezig, maar ontbrak de extra Docker-timestamp. De herhaalde HTTP 200-responses op /health om ongeveer 30 seconden zijn consistent met de periodieke containerhealthcheck. Daarnaast werd een HTTP 304-response voor een CSS-bestand gevonden; dit is op zichzelf geen applicatiefout.

De aanduidingen Z en +0000 verwijzen naar UTC. In december is de Belgische lokale tijd één uur later. Dit biedt ook een mogelijke verklaring voor het verschil van één uur bij K-006. De logregels bewijzen niet dat gegevens verloren gingen. Controleer bij incidentonderzoek de tijdzone en het gebruikte logtype.

### 3.11 Privacy en beveiliging

De applicatielogs kunnen demo-e-mailadressen, aanvraag-ID's, IP-adressen, browserinformatie, HTTP-paden, statuscodes en technische exceptions bevatten. In de getoonde uitvoer van de laatste twintig Docker-logs waren geen wachtwoorden, tokens of geheime configuratiewaarden zichtbaar. Voor het verzamelen en delen van de bewijsstukken werd een privacycontrole uitgevoerd. Dit is geen volledige beveiligingsaudit.

### 3.12 Beperkingen en conclusie van het broncodeonderzoek

- Het Python-logformaat bevat niet expliciet een timestamp.
- Sommige logmeldingen missen aanvraagcontext of details over de uitgevoerde wijzigingen.
- Er is geen aangetoonde centrale logverzameling of formeel bewaarbeleid.
- Een algemene update- of auditmelding bewijst niet dat elk veld succesvol gewijzigd werd.
- Een succesvolle healthcheck bewijst niet dat alle functionaliteiten correct werken.

## 4. Praktisch loggingonderzoek en incidentanalyse

### 4.1 Voorbereiding en reproduceerbaarheid

De praktische tests werden uitgevoerd via de bestaande Docker Compose-omgeving op poort 5001, met demoaccounts en testaanvragen. De container en het bestaande databasevolume werden behouden.

```bash
docker compose ps
docker logs --tail=100 novadesk-app
docker compose logs --tail=100 app
docker compose logs --timestamps --tail=100 app
```

Bij herhaling kunnen aanvraag-ID's, tijdstippen en counterwaarden verschillen. Gebruik een testomgeving en voer geen seed/reset uit op een database waarvan de gegevens behouden moeten blijven.

### 4.2 INFO – Normale gebruikersactiviteiten

1. Meld aan met een geldig demoaccount.
2. Open de aanvragenlijst.
3. Open een bestaande aanvraag (onder andere aanvraag 26).
4. Raadpleeg de containerlogs.

**Verwacht:** de login en het openen van de aanvraag worden geregistreerd als normale activiteiten.

**Effectief:** beide INFO-meldingen werden aangetroffen. De detailroute gebruikt `Request %s opened by %s`, met aanvraag-ID en e-mailadres.

**Interpretatie:** de melding wordt vóór het renderen van de detailpagina geschreven; ze bewijst niet zelfstandig dat de volledige pagina succesvol is weergegeven.

![INFO-logging](../screenshots/monitoring/01-info-log.png)

### 4.3 WARNING – Mislukte login en ongeoorloofde bewerking

1. Meld af en probeer aan te melden met een onjuist wachtwoord.
2. Meld daarna correct aan als viewer.
3. Open een aanvraag en klik op Edit.
4. Raadpleeg de Docker-logs.

**Verwacht:** onjuiste login en ongeoorloofde edit worden geweigerd.

**Effectief:** beide WARNING-meldingen werden geregistreerd; de bewerkingspoging resulteerde in HTTP 403 (Action not allowed).

Eerder aangetroffen logmelding bij K-004:

```text
WARNING app Unauthorized edit attempt by victor.viewer@novadesk.local
```

De 403-response bevestigt de weigering van deze specifieke actie. De editknop blijft zichtbaar voor de viewer. Deze test bewijst niet dat alle overige rechtencontroles correct zijn.

**Impact:** verwarring voor gebruikers met beperkte rechten; de onderzochte backendcontrole weigert de wijziging. Gekoppeld aan [Issue #4 – K-004](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4).

![WARNING-logging](../screenshots/monitoring/02-warning-log.png)

### 4.4 ERROR – Aanvraag zonder titel veroorzaakt HTTP 500

Dit is het centrale foutscenario van het monitoringonderzoek.

| Eigenschap | Waarde |
|---|---|
| Scenario | Nieuwe aanvraag verzenden zonder titel |
| Omgeving | Docker Compose, poort 5001 |
| Verwacht gedrag | Duidelijke validatiemelding bij het verplichte veld; geen succesvolle indiening |
| Effectief gedrag | HTTP 500, ERROR en ValueError |
| Impact | De gebruiker krijgt geen bruikbare aanwijzing welk veld moet worden ingevuld |
| Voorgestelde prioriteit | Hoog voor de functionele formulierfout; monitoringopvolging via K-011 |
| Status | Gereproduceerd en gedocumenteerd; geen fix geïmplementeerd |

**Reproduceerstappen**

1. Meld aan met een account dat aanvragen mag aanmaken.
2. Open New Request.
3. Laat de titel leeg en vul de overige benodigde velden met geldige testgegevens in.
4. Klik op Save.
5. Bekijk de foutpagina en raadpleeg direct de applicatie- en accesslogs.
6. Controleer opnieuw /health en de containerstatus.

**Relevante foutinformatie:** bevestigde fragmenten en response (geen gereconstrueerde timestamps of volledige traceback):

```text
ERROR
ValueError: title is required
POST /requests/new – HTTP 500
```

De servicecode in `app/services.py` registreert de ontbrekende titel en veroorzaakt een ValueError. De bevestigde HTTP 500 toont dat de ongeldige invoer tijdens deze test niet werd afgehandeld met een duidelijke validatiemelding.

De logs bewijzen niet dat de database onbereikbaar is, dat alle aanvragen mislukken of dat er bij andere invoer geen fout kan optreden.

**Volgende stap:** server-side validatie met een begrijpelijke veldmelding, verbeterde foutafhandeling en regressietests. Daarna opnieuw testen. Deze verbeteringen zijn voorstellen, geen geïmplementeerde fixes.

Dit scenario sluit aan bij [K-002 / Issue #3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) en toont de monitoringbeperking uit [K-011 / Issue #5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5). De technische opvolging is gekoppeld aan [Issue #8](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8).

![ERROR-logging](../screenshots/monitoring/03-error-log.png)

![HTTP 500-foutpagina](../screenshots/monitoring/07-application-error.png)

### 4.5 Docker- en Docker Compose-logs

```bash
docker logs --tail=100 novadesk-app
docker compose logs --tail=100 app
```

Docker haalt de logs van de benoemde container op; Compose vraagt de logs van service `app` op. Beide geven toegang tot de logoutput van dezelfde onderzochte container. Met `--tail` kan de uitvoer beperkt worden en met `--timestamps` kunnen extra tijdstippen worden toegevoegd. Met `docker compose logs -f app` kan de uitvoer live gevolgd worden; Ctrl+C beëindigt alleen het volgen van de logs.

![Docker-logs](../screenshots/monitoring/04-docker-logs.png)

![Docker Compose-logs](../screenshots/monitoring/05-compose-logs.png)

## 5. Healthcheck en metrics

### 5.1 Healthcheck in normale toestand

```bash
curl -i http://127.0.0.1:5001/health
```

Bevestigde HTTP 200-response:

```json
{"app":"NovaDesk Request Tracker","status":"ok"}
```

![Normale healthcheck](../screenshots/monitoring/06-healthcheck.png)

### 5.2 Healthcheck na een applicatiefout

```bash
curl -i http://127.0.0.1:5001/health
docker compose ps
docker inspect novadesk-app --format '{{.State.Health.Status}}'
```

| Controle | Effectief resultaat |
|---|---|
| Nieuwe aanvraag zonder titel | HTTP 500 |
| Healthcheck vóór de fout | HTTP 200 |
| Healthcheck na de fout | HTTP 200 |
| Docker-container na de fout | healthy |

![Healthcheck na de fout](../screenshots/monitoring/08-health-after-error.png)

### 5.3 Technische analyse van /health

Uit het broncodeonderzoek blijkt dat de endpoint een vaste positieve status teruggeeft als de route bereikt en uitgevoerd kan worden. Er is geen databasecontrole.

**Wel:** de webapplicatie kan op het meetmoment deze specifieke HTTP-route beantwoorden.

**Niet:**

- Dat de databaseverbinding werkt of alle databasetabellen beschikbaar zijn.
- Dat aanmelden, aanvragen aanmaken, zoeken en wijzigen correct werken.
- Dat alle gebruikersrechten correct toegepast worden.
- Dat er geen HTTP 500-responses op andere routes optreden.

De praktische test ondersteunt K-011. Er werd geen database-uitval gesimuleerd; de afwezigheid van de databasecontrole werd vastgesteld via broncodeonderzoek. Een afzonderlijke databasebereikbaarheidscontrole is een voorstel, geen geïmplementeerde uitbreiding.

### 5.4 Prometheus-metrics

```bash
curl -s http://127.0.0.1:5001/metrics
```

De metric `novadesk_requests_total` is een counter voor geregistreerde HTTP-requests met labels `method` en `path`.

| Meetmoment | Waarde GET /health |
|---|---:|
| Voor de handmatige controles | 378.0 |
| Na de handmatige controles | 383.0 |
| Aanvullende controle | 402.0 |

Het eerste verschil bedraagt vijf requests. Tijdens de meting konden ook automatische containerhealthchecks plaatsvinden; de counter alleen toont niet exact welke aanvragen handmatig waren.

Selectie uit de daadwerkelijk aangeleverde terminaloutput:

```text
# HELP novadesk_requests_total Total HTTP requests observed by the simple metrics endpoint
# TYPE novadesk_requests_total counter
novadesk_requests_total{method="GET",path="/health"} 402.0
novadesk_requests_total{method="GET",path="/requests/26"} 3.0
novadesk_requests_total{method="GET",path="/dashboard"} 11.0
novadesk_requests_total{method="GET",path="/metrics"} 9.0
novadesk_requests_total{method="POST",path="/requests/new"} 2.0
```

![Prometheus-metrics](../screenshots/monitoring/09-metrics.png)

### 5.5 Beperkingen van de metrics

- Er is geen statuscodelabel waarmee HTTP 200-, 403- en 500-responses onderscheiden kunnen worden.
- De counter meet geen verwerkingstijd of functionele correctheid.
- Concrete aanvraag-ID's in URL-paden kunnen voor veel tijdreeksen zorgen.
- Automatische healthchecks en statische bestanden tellen mee en kunnen een algemeen foutpercentage beïnvloeden.
- De in-process counter kan bij een herstart worden gereset. Historische opslag en scraping door een aparte Prometheus-server werden niet aangetoond.

De endpoint maakt verzoekactiviteit zichtbaar, maar kan zonder aanvullende instrumentatie geen HTTP 500-foutpercentage leveren.

## 6. Alertingvoorstel

### 6.1 Doel van de alert

Tijdens het onderzoek naar klacht K-011 werd vastgesteld
dat de bestaande healthcheck HTTP 200 bleef retourneren
nadat een ongeldige aanvraag een HTTP 500-fout veroorzaakte.

Ook bleef de Docker-container de status `healthy` behouden.

De bestaande healthcheck geeft daardoor onvoldoende
inzicht in functionele applicatiefouten.

Een aanvullende alertregel wordt voorgesteld om een
verhoogd aantal HTTP 500-fouten vroegtijdig te detecteren.

### 6.2 Alertregel

| Eigenschap | Waarde |
|---|---|
| Naam | NovaDeskHighErrorRate |
| Signaal | HTTP 500-responses |
| Drempelwaarde | Meer dan 5% |
| Meetperiode | 5 minuten |
| Ernst | Warning |
| Verantwoordelijke | IT Support |
| Gekoppelde klacht | K-011 |
| Gekoppelde issues | #5 en #8 |
| Status | Voorgesteld, niet geïmplementeerd |

De alert wordt geactiveerd wanneer meer dan 5% van alle
HTTP-requests gedurende de laatste vijf minuten
resulteert in een HTTP 500-response.

Het foutpercentage wordt berekend door het aantal
HTTP 500-responses te delen door het totale aantal
requests en het resultaat te vermenigvuldigen met 100.

Bij exact 5% wordt geen alert geactiveerd.

### 6.3 Theoretische testscenario's

De logica van de voorgestelde alertregel werd gecontroleerd
met vier theoretische scenario's in een interactieve
AI-ondersteunde simulator.

| Requests | HTTP 500 | Foutpercentage | Verwachte alert | Resultaat |
|---:|---:|---:|---|---|
| 100 | 2 | 2% | Nee | Bevestigd |
| 100 | 5 | 5% | Nee | Bevestigd |
| 100 | 8 | 8% | Ja | Bevestigd |
| 200 | 20 | 10% | Ja | Bevestigd |

Alle vier de theoretische scenario's gaven het
verwachte resultaat.

Deze simulatie controleert uitsluitend de berekening
en de gekozen drempelwaarde. Er werd geen actieve
Prometheus-alert getest.

### 6.4 Technische vaststellingen

De bestaande Prometheus-metric
`novadesk_requests_total` registreert het aantal
HTTP-requests met de labels `method` en `path`.

Tijdens de praktische monitoringtests werden de
volgende waarden voor `GET /health` vastgesteld:

| Meetmoment | Counterwaarde |
|---|---:|
| Voor de handmatige healthchecks | 378 |
| Na de handmatige healthchecks | 383 |
| Aanvullende controle bij stap 14.12.3 | 402 |

De stijgende counter bevestigt dat HTTP-requests
worden geregistreerd.

De bestaande metric bevat echter geen
HTTP-statuscodelabel. Hierdoor kan het percentage
HTTP 500-responses niet rechtstreeks uit deze
metric worden berekend.

### 6.5 Technische voorwaarden

Voor automatische uitvoering van de voorgestelde
alert zijn de volgende uitbreidingen noodzakelijk:

- HTTP-statuscodes registreren als extra metriclabel op basis van de werkelijk afgehandelde HTTP-response (ook bij exceptions).
- Prometheus configureren om `/metrics` periodiek
  uit te lezen.
- De voorgestelde alertregel configureren.
- Een notificatiekanaal voor IT Support voorzien.
- De alert testen met gecontroleerde applicatiefouten.

### 6.6 Voorgestelde Prometheus-alertregel

```yaml
groups:
  - name: novadesk-alerts
    rules:
      - alert: NovaDeskHighErrorRate
        expr: |
          (
            sum(rate(novadesk_requests_total{status="500"}[5m]))
            /
            sum(rate(novadesk_requests_total[5m]))
          ) > 0.05
        labels:
          severity: warning
        annotations:
          summary: "NovaDesk HTTP 500 error rate exceeds 5%"
          description: "More than 5% of requests returned HTTP 500 during the last 5 minutes."
```

Deze YAML-configuratie is uitsluitend een technisch
voorstel. De alertregel is niet actief geïmplementeerd
in de huidige monitoringomgeving. Bij een periode zonder verkeer levert de ratio geen bruikbaar foutpercentage op. Automatische healthchecks kunnen het algemene foutpercentage verdunnen; een aparte alert voor bedrijfsroutes kan een nuttige verfijning zijn.

![Theoretisch alertvoorstel](../screenshots/monitoring/10-alert-rule.png)

### 6.7 Verwachte operationele meerwaarde

De voorgestelde alert kan IT Support helpen om:

- Functionele applicatiefouten sneller te detecteren.
- Problemen te herkennen die niet zichtbaar zijn
  via de bestaande healthcheck.
- Relevante applicatielogs gericht te onderzoeken.
- Incidenten sneller te registreren en op te volgen.
- De operationele betrouwbaarheid van NovaDesk
  te verbeteren.

### 6.8 Gekoppelde GitHub Issues

- [Issue #5 - Healthcheck and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5)
- [Issue #8 - CI/CD, logging and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)

### 6.9 Conclusie

De voorgestelde alertregel vormt een aanvulling op
de bestaande logging, healthcheck en metrics.

De theoretische werking van de drempelwaarde werd
succesvol gecontroleerd. Voor automatische detectie
en notificatie zijn aanvullende instrumentatie en
monitoringinfrastructuur noodzakelijk.

## 7. Operationele opvolging en governance

### 7.1 Doelstelling

Logging en monitoring vormen een belangrijk onderdeel van het operationele beheer van NovaDesk Request Tracker. Naast technische detectie zijn duidelijke verantwoordelijkheden, procedures en afspraken nodig om incidenten efficiënt op te volgen.

Onderstaande verantwoordelijkheden en procedures vormen een voorstel voor de toekomstige operationele organisatie van NovaDesk.

### 7.2 Rollen en verantwoordelijkheden

| Organisatorische rol | Verantwoordelijkheid |
|---|---|
| IT Support | Alerts ontvangen, logs analyseren en incidenten registreren |
| Administrator | Containeromgeving, beschikbaarheid en toegangsrechten beheren |
| Developer | Technische oorzaken onderzoeken en oplossingen ontwikkelen |
| Product Owner | Impact beoordelen en verbeteringen prioriteren |
| Teamlead | Gebruikers informeren en operationele gevolgen opvolgen |
| Eindgebruiker | Problemen melden en relevante informatie aanleveren |

Deze organisatorische verantwoordelijkheden staan los van de technische applicatierollen `admin`, `agent` en `viewer`. De voorgestelde verantwoordelijkheidsverdeling werd niet technisch afgedwongen binnen de applicatie.

### 7.3 Incidentprocedure

1. Een probleem wordt gemeld door een gebruiker of gedetecteerd via monitoring.
2. IT Support ontvangt en beoordeelt de melding.
3. De relevante applicatielogs en Docker-logs worden onderzocht.
4. De healthcheck en beschikbare metrics worden gecontroleerd.
5. De impact en prioriteit worden bepaald.
6. Het incident wordt geregistreerd in een nieuw of bestaand GitHub Issue.
7. Indien nodig onderzoekt een developer de technische oorzaak.
8. Een mogelijke oplossing wordt ontwikkeld en getest.
9. De werking van de applicatie wordt opnieuw gecontroleerd.
10. De resultaten worden gedocumenteerd en het incident wordt afgesloten zodra het herstel voldoende is aangetoond.

### 7.4 Operationele workflow

```mermaid
flowchart TD
    A[Probleem gedetecteerd of gemeld] --> B[IT Support]
    B --> C[Logs en monitoring onderzoeken]
    C --> D[Impact en prioriteit bepalen]
    D --> E[GitHub Issue registreren]
    E --> F[Technisch onderzoek]
    F --> G[Oplossing ontwikkelen en testen]
    G --> H{Probleem opgelost?}
    H -->|Nee| F
    H -->|Ja| I[Documentatie actualiseren]
    I --> J[Incident afsluiten]
```

### 7.5 Voorgestelde opvolgingstermijnen

Niet iedere technische melding vereist dezelfde reactiesnelheid.

| Ernst | Voorbeeld | Voorgestelde eerste reactie |
|---|---|---|
| Critical | Applicatie volledig onbereikbaar | Binnen 15 minuten |
| Warning | Verhoogd HTTP 500-foutpercentage | Binnen 1 uur |
| Informational | Normale gebruikersactiviteiten | Tijdens reguliere opvolging |

Deze termijnen zijn indicatieve voorstellen voor operationele opvolging tijdens nader af te spreken ondersteuningsuren. Het betreft geen bestaande of formeel overeengekomen Service Level Agreement (SLA).

### 7.6 Toepassing op het onderzochte foutscenario

Tijdens de praktische monitoringtests werd vastgesteld dat een aanvraag zonder titel een HTTP 500-fout veroorzaakte. De applicatielogs bevatten een ERROR-melding en een ValueError. De bestaande healthcheck bleef HTTP 200 retourneren en de Docker-container bleef `healthy`.

Dit scenario toont aan dat de bereikbaarheid van een applicatie niet automatisch betekent dat alle functionaliteiten correct werken.

Binnen de voorgestelde incidentprocedure zou IT Support:

1. De HTTP 500-fout onderzoeken.
2. De relevante ERROR-melding en exception analyseren.
3. De healthcheck en metrics controleren.
4. De functionele impact beoordelen.
5. De bevindingen koppelen aan de relevante GitHub Issues.
6. Het probleem indien nodig doorgeven aan een developer.
7. Na een eventuele oplossing het scenario opnieuw testen.

De technische fout werd tijdens dit onderzoek geanalyseerd en gedocumenteerd, maar niet opgelost.

### 7.7 Privacy en beveiliging

Applicatielogs kunnen gebruikersinformatie en technische gegevens bevatten. Tijdens het onderzoek werden onder andere de volgende soorten gegevens aangetroffen:

- E-mailadressen van demo-gebruikers.
- Aanvraag-ID's.
- HTTP-methodes en URL-paden.
- HTTP-statuscodes.
- IP-adressen.
- Tijdstippen.
- Browserinformatie.
- Technische foutmeldingen en exceptions.

Om verantwoord met deze informatie om te gaan, worden de volgende maatregelen voorgesteld:

- Toegang tot technische logs beperken tot bevoegde medewerkers.
- Alleen gegevens registreren die noodzakelijk zijn voor operationele ondersteuning.
- Geen wachtwoorden, tokens of geheime configuratiewaarden opnemen in logs.
- Gevoelige informatie anonimiseren in gedeelde screenshots en documentatie.
- Duidelijke bewaartermijnen vastleggen voor technische logs en auditgegevens.
- Logbestanden beschermen tegen ongeoorloofde toegang en wijzigingen.
- Regelmatig controleren of de loggingconfiguratie nog voldoet aan de operationele behoeften.

Deze maatregelen zijn verbeteringsvoorstellen. Er werd tijdens dit onderzoek geen afzonderlijk privacy- of toegangsbeleid geïmplementeerd.

### 7.8 Governance en projectmanagement

GitHub Issues worden gebruikt om technische problemen, onderzoeksresultaten en verbeteringsvoorstellen centraal te registreren. Het GitHub Project Board ondersteunt de opvolging van de voortgang.

Relevante issues:

- [Issue #3 - K-002 - Missing confirmation](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3)
- [Issue #4 - K-004 - Viewer permissions](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4)
- [Issue #5 - K-011 - Healthcheck and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5)
- [Issue #8 - CI/CD, logging and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)

[Project Board](https://github.com/users/veronikabiegel/projects/2)

De status van een onderzoeksissue moet duidelijk onderscheiden worden van de technische oplossing van het onderliggende probleem. Een gedocumenteerde gebruikersklacht betekent niet automatisch dat de betreffende softwarefout werd opgelost.

### 7.9 Conclusie

Een effectieve monitoringomgeving vereist zowel technische hulpmiddelen als duidelijke organisatorische verantwoordelijkheden. De combinatie van applicatielogs, Docker-logs, healthchecks, metrics, auditlogging en incidentregistratie ondersteunt een gestructureerde operationele opvolging.

De voorgestelde alertregel en incidentprocedure vormen een basis voor verdere professionalisering van het operationele beheer van NovaDesk Request Tracker.


## 8. Eindresultaat en bewijsstukken

### 8.1 Overzicht van bevestigde praktische controles

| Controle | Resultaat |
|---|---|
| INFO bij succesvolle login | Bevestigd |
| INFO bij geopende aanvraag | Bevestigd |
| WARNING bij mislukte login | Bevestigd |
| WARNING bij ongeoorloofde wijzigingspoging | Bevestigd |
| HTTP 403 bij viewer | Bevestigd |
| ERROR bij ontbrekende titel | Bevestigd |
| ValueError: title is required | Bevestigd |
| HTTP 500 bij ontbrekende titel | Bevestigd |
| Docker-logs beschikbaar | Bevestigd |
| Docker Compose-logs beschikbaar | Bevestigd |
| Healthcheck in normale toestand: HTTP 200 | Bevestigd |
| Healthcheck na applicatiefout: HTTP 200 | Bevestigd |
| Container na applicatiefout: healthy | Bevestigd |
| Prometheus-metrics beschikbaar | Bevestigd |
| Labels method en path aanwezig | Bevestigd |
| Statuscodelabel ontbreekt | Bevestigd |
| Geen databasecontrole in healthcheckbroncode | Bevestigd |

Alle 17 praktische controles werden bevestigd. De vier theoretische alertscenario's gaven eveneens het verwachte resultaat. De alert werd niet in productie of in een actieve Prometheus-omgeving getest.

### 8.2 Bewijsstukken

De 23 screenshots uit het eigen onderzoek staan in de map [screenshots/monitoring](../screenshots/monitoring). De afbeeldingen zijn direct bij de bijbehorende technische vaststellingen geplaatst.

| Nr. | Bewijsstuk | Onderdeel |
|---|---|---|
| 01 | [01-info-log.png](../screenshots/monitoring/01-info-log.png) | INFO-logging |
| 02 | [02-warning-log.png](../screenshots/monitoring/02-warning-log.png) | WARNING-logging |
| 03 | [03-error-log.png](../screenshots/monitoring/03-error-log.png) | ERROR-logging |
| 04 | [04-docker-logs.png](../screenshots/monitoring/04-docker-logs.png) | Docker-logs |
| 05 | [05-compose-logs.png](../screenshots/monitoring/05-compose-logs.png) | Docker Compose-logs |
| 06 | [06-healthcheck.png](../screenshots/monitoring/06-healthcheck.png) | Normale healthcheck |
| 07 | [07-application-error.png](../screenshots/monitoring/07-application-error.png) | HTTP 500-foutpagina |
| 08 | [08-health-after-error.png](../screenshots/monitoring/08-health-after-error.png) | Healthcheck na de fout |
| 09 | [09-metrics.png](../screenshots/monitoring/09-metrics.png) | Prometheus-metrics |
| 10 | [10-alert-rule.png](../screenshots/monitoring/10-alert-rule.png) | Theoretisch alertvoorstel |
| 11 | [11-logging-configuration.png](../screenshots/monitoring/11-logging-configuration.png) | Centrale loggingconfiguratie |
| 12 | [12-logging-source-overview.png](../screenshots/monitoring/12-logging-source-overview.png) | Overzicht van loggingaanroepen |
| 13 | [13-service-error-logging.png](../screenshots/monitoring/13-service-error-logging.png) | ERROR-logging in services.py |
| 15 | [15-docker-logging-driver.png](../screenshots/monitoring/15-docker-logging-driver.png) | Docker logging driver |
| 16 | [16-routes-logging.png](../screenshots/monitoring/16-routes-logging.png) | INFO- en WARNING-logging in routes.py |
| 17 | [17-logging-counts.png](../screenshots/monitoring/17-logging-counts.png) | Aantal expliciete loggingaanroepen |
| 18 | [18-error-handlers.png](../screenshots/monitoring/18-error-handlers.png) | HTTP-error handlers |
| 19 | [19-auditlog-model.png](../screenshots/monitoring/19-auditlog-model.png) | AuditLog-databasemodel |
| 20 | [20-auditlog-function.png](../screenshots/monitoring/20-auditlog-function.png) | Functie voor auditlogging |
| 21 | [21-auditlog-update.png](../screenshots/monitoring/21-auditlog-update.png) | Auditlogging bij het bijwerken van aanvragen |
| 22 | [22-auditlog-limitation.png](../screenshots/monitoring/22-auditlog-limitation.png) | Ontbrekende afzonderlijke auditregistratie voor commentaar |
| 23 | [23-auditlog-application.png](../screenshots/monitoring/23-auditlog-application.png) | Auditoverzicht in de applicatie |
| 24 | [24-gunicorn-logging-config.png](../screenshots/monitoring/24-gunicorn-logging-config.png) | Gunicorn-loggingconfiguratie |

Nummer 14 was een optioneel bewijsstuk en werd niet opgenomen. Er is geen verwijzing naar een ontbrekend screenshot.

### 8.3 Conclusie

Het onderzoek toont aan dat NovaDesk over bruikbare applicatielogs, accesslogs, auditregistraties, een healthcheck en eenvoudige metrics beschikt. De logs maakten het mogelijk een HTTP 500-fout door een ontbrekende titel te koppelen aan een ValueError, en een HTTP 403 aan een geweigerde bewerkingspoging.

De healthcheck bleef na de functionele fout positief en de container bleef healthy. Dit bevestigt dat de huidige beschikbaarheidscontrole geen volledige functionele gezondheidscontrole is. De huidige metrics tellen requests, maar bieden geen onderscheid op HTTP-statuscode.

De belangrijkste aanbevolen vervolgstappen zijn veldvalidatie en duidelijke foutmeldingen, uitbreiding van de healthcheck met een afzonderlijke databasecontrole, registratie van HTTP-statuscodes in metrics, het activeren en testen van de voorgestelde alertregel en het verbeteren van auditregistraties. Deze voorstellen kunnen via de gekoppelde issues verder worden opgevolgd; de onderliggende softwarefouten werden tijdens dit onderzoek niet opgelost.

### 8.4 Verdere opvolging en documentatie

- [Issue #3 – K-002 – Missing confirmation](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3)
- [Issue #4 – K-004 – Viewer permissions](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4)
- [Issue #5 – K-011 – Healthcheck and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5)
- [Issue #8 – CI/CD, logging and monitoring](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)
- [Analyse gebruikersklachten](03-analyse-gebruikersklachten.md)
- [Docker-documentatie](04-docker.md)
- [CI/CD-documentatie](05-ci-cd.md)
- [README](../README.md)

De tekststructuur en formulering werden met AI-ondersteuning afgewerkt op basis van de eigen tests, terminaloutput, broncodeonderzoek en verzamelde screenshots. De uitvoering en controle van de bewijsstukken gebeurden in de eigen projectomgeving.

