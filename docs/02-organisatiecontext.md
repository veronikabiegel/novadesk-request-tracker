# 02 Organisatiecontext

## 1. Beschrijving van de organisatie

NovaDesk is een fictieve organisatie die klantaanvragen registreert, beheert en opvolgt via een interne webapplicatie: de NovaDesk Request Tracker.

Binnen de organisatie werken verschillende afdelingen samen om klantaanvragen zo efficiënt mogelijk te behandelen. De applicatie ondersteunt deze samenwerking door informatie over aanvragen centraal beschikbaar te maken.

De applicatie helpt de organisatie bij:

- Het registreren van nieuwe klantaanvragen.
- Het opvolgen van bestaande aanvragen.
- Het beheren van statussen en prioriteiten.
- Het toewijzen van aanvragen aan medewerkers.
- Het raadplegen van informatie over klantaanvragen.
- Het bewaken van de voortgang van aanvragen.

Een betrouwbare en gebruiksvriendelijke applicatie is belangrijk om vertragingen, misverstanden en fouten binnen deze bedrijfsprocessen te beperken.

## 2. Rollen en verantwoordelijkheden

Binnen NovaDesk zijn verschillende organisatorische rollen betrokken bij het gebruik, beheer en onderhoud van de applicatie.

| Rol | Verantwoordelijkheden | Belangrijke problemen |
|---|---|---|
| Customer service agent | Klantaanvragen registreren, behandelen en opvolgen. | Onduidelijke foutmeldingen, verplichte velden en onvoldoende zichtbare prioriteiten. |
| Salesmedewerker | Klantaanvragen registreren na klantgesprekken en de voortgang opvolgen. | Ontbrekende bevestigingsmeldingen en onbetrouwbare dashboardcijfers. |
| Teamlead | De voortgang van aanvragen opvolgen en de werkzaamheden van het team coördineren. | Problemen met de zoekfunctie, detailpagina's en rapportering. |
| IT support | Technische problemen onderzoeken en medewerkers ondersteunen. | Moeilijk vindbare logs, onduidelijke foutmeldingen en onbetrouwbare healthchecks. |
| Admin user | Gebruikers, toegangsrechten en aanvragen beheren. | Problemen met gebruikersrechten en het opslaan van statuswijzigingen. |
| Developer | De applicatie onderhouden, bugs onderzoeken en technische verbeteringen uitvoeren. | Onvolledige documentatie, inconsistente installatie, beperkte logging en ontbrekende automatisering. |
| Product owner | Functionele behoeften verzamelen en prioriteiten bepalen voor toekomstige verbeteringen. | Problemen met bedrijfsprocessen, gebruiksvriendelijkheid en betrouwbaarheid. |

## 3. Organisatorische rollen en technische gebruikersrollen

Er is een verschil tussen de functie van een medewerker binnen de organisatie en de technische rechten die deze medewerker binnen de applicatie heeft.

De NovaDesk Request Tracker beschikt over drie technische gebruikersrollen.

| Technische rol | Doel | Mogelijke organisatorische gebruikers |
|---|---|---|
| Admin | Uitgebreide rechten en toegang tot gebruikersbeheer. | Beheerders en bevoegde IT-medewerkers. |
| Agent | Klantaanvragen registreren, behandelen en aanpassen. | Customer service agents en salesmedewerkers. |
| Viewer | Informatie over aanvragen raadplegen. | Teamleads, product owners en andere medewerkers die enkel informatie nodig hebben. |

Niet iedere organisatorische rol heeft noodzakelijk een afzonderlijke technische gebruikersrol.

De technische rechten moeten afgestemd worden op de verantwoordelijkheden van de medewerker. Hierbij is het principe van least privilege belangrijk. Dit betekent dat gebruikers enkel de rechten krijgen die noodzakelijk zijn voor het uitvoeren van hun werkzaamheden.

Dit beperkt het risico op ongewenste wijzigingen en ongeoorloofde toegang tot informatie.

## 4. Bedrijfsproces binnen NovaDesk

De NovaDesk Request Tracker ondersteunt het proces van registratie tot afhandeling van klantaanvragen.

Een mogelijk bedrijfsproces verloopt als volgt:

1. Een klant neemt contact op met NovaDesk.
2. Een customer service agent of salesmedewerker registreert de klantaanvraag.
3. De aanvraag krijgt een categorie, prioriteit en status.
4. De aanvraag wordt toegewezen aan een verantwoordelijke medewerker.
5. De medewerker onderzoekt en behandelt de aanvraag.
6. De status wordt aangepast naarmate de behandeling vordert.
7. De teamlead volgt de voortgang van de aanvragen op.
8. Na afhandeling wordt de aanvraag afgesloten.

Wanneer tijdens dit proces een technisch probleem ontstaat, kan IT support het probleem onderzoeken. Indien een wijziging aan de applicatie noodzakelijk is, kan het probleem doorgestuurd worden naar een developer.

De product owner kan vervolgens mee bepalen welke verbeteringen voorrang krijgen op basis van hun impact op de organisatie.

## 5. Gebruikersproblemen en organisatorische impact

Uit de meegeleverde klachtenbundel blijkt dat verschillende medewerkers problemen melden tijdens het gebruik van de applicatie.

| Klacht | Betrokken rol | Mogelijke impact op de organisatie |
|---|---|---|
| K-001 – Technische foutmelding bij leeg formulier | Customer service agent | Vertraging bij het registreren van aanvragen en extra vragen aan IT support. |
| K-002 – Geen duidelijke bevestiging na aanmaken | Salesmedewerker | Onzekerheid over opgeslagen aanvragen en risico op dubbele registraties. |
| K-003 – Problemen met de zoekfunctie | Teamlead | Tijdverlies bij het terugvinden van klantaanvragen. |
| K-004 – Viewer ziet een niet-toegestane actieknop | Viewer | Verwarring over gebruikersrechten en beschikbare functionaliteiten. |
| K-005 – Logs zijn moeilijk te vinden | IT support | Langere onderzoekstijd bij technische problemen. |
| K-006 – Statuswijziging wordt soms niet opgeslagen | Admin | Onbetrouwbare informatie over de voortgang van aanvragen. |
| K-007 – Urgente aanvragen vallen onvoldoende op | Customer service agent | Risico dat dringende aanvragen niet tijdig behandeld worden. |
| K-008 – Verschillen bij lokale installatie | Customer service agent en technisch team | Inconsistente werking en extra ondersteuning. |
| K-009 – Dashboardcijfers lijken niet te kloppen | Salesmedewerker | Mogelijk verkeerde beslissingen op basis van onbetrouwbare cijfers. |
| K-010 – Detailpagina crasht | Teamlead | Bepaalde aanvragen kunnen mogelijk niet geraadpleegd worden. |
| K-011 – Onbetrouwbare healthcheck | IT support | Technische problemen worden mogelijk niet tijdig gedetecteerd. |
| K-012 – Onduidelijke foutmelding bij verboden actie | Viewer | Verwarring over de oorzaak van een geweigerde actie. |

Deze problemen kunnen gevolgen hebben voor de productiviteit, klanttevredenheid en betrouwbaarheid van de bedrijfsprocessen.

De klachten worden in een volgend onderdeel verder onderzocht om vast te stellen of ze reproduceerbaar zijn.

## 6. Verschillende soorten meldingen

Binnen een professionele IT-omgeving is het belangrijk om meldingen correct te classificeren. Niet iedere gebruikersmelding is automatisch een softwarebug.

### 6.1 Bug

Een bug is een fout waarbij de applicatie niet werkt zoals verwacht.

**Voorbeeld:** een statuswijziging wordt niet correct opgeslagen, zoals beschreven in klacht K-006.

### 6.2 Change request

Een change request is een aanvraag om bestaande functionaliteit aan te passen of nieuwe functionaliteit toe te voegen.

**Voorbeeld:** een teamlead vraagt om een nieuwe exportfunctie waarmee klantaanvragen naar een Excel-bestand geëxporteerd kunnen worden.

### 6.3 Service request

Een service request is een aanvraag voor een standaarddienst of ondersteuning vanuit IT.

**Voorbeeld:** een nieuwe medewerker vraagt toegang tot de NovaDesk Request Tracker of heeft ondersteuning nodig bij het configureren van de applicatie.

### 6.4 Usabilityprobleem

Een usabilityprobleem ontstaat wanneer een applicatie moeilijk, onduidelijk of onvoldoende gebruiksvriendelijk is.

**Voorbeeld:** een gebruiker krijgt geen duidelijke bevestiging nadat een aanvraag werd aangemaakt, zoals beschreven in klacht K-002.

### 6.5 Overzicht van meldingstypes

| Type melding | Betekenis | Voorbeeld |
|---|---|---|
| Bug | Bestaande functionaliteit werkt niet zoals verwacht. | Statuswijziging wordt niet opgeslagen. |
| Change request | Nieuwe of aangepaste functionaliteit wordt gevraagd. | Exportfunctie toevoegen. |
| Service request | Een gebruiker vraagt een standaarddienst of ondersteuning. | Toegang aanvragen voor een nieuwe medewerker. |
| Usabilityprobleem | De werking of interface is onvoldoende duidelijk. | Onduidelijke foutmelding of ontbrekende bevestiging. |

Een melding kan meerdere aspecten bevatten. Een technische foutmelding kan bijvoorbeeld zowel een functionele bug als een usabilityprobleem zijn.

## 7. Softwarelandschap rond NovaDesk

In een professionele organisatie maakt een applicatie meestal deel uit van een groter softwarelandschap.

De NovaDesk Request Tracker zou in een echte organisatie gekoppeld kunnen worden aan verschillende andere systemen.

### 7.1 CRM-systeem

Een Customer Relationship Management-systeem wordt gebruikt voor het beheren van klantgegevens, contactpersonen en klantrelaties.

Een mogelijke koppeling met NovaDesk zou ervoor zorgen dat klantgegevens automatisch beschikbaar zijn bij het registreren van een aanvraag.

**Mogelijke voordelen:**

- Minder dubbele gegevensinvoer.
- Consistente klantgegevens.
- Snellere registratie van klantaanvragen.

### 7.2 Ticketingsysteem

Een ticketingsysteem wordt gebruikt voor het registreren en opvolgen van technische problemen en ondersteuningsvragen.

Wanneer een medewerker een technisch probleem ondervindt binnen NovaDesk, zou hiervoor een ticket aangemaakt kunnen worden.

**Mogelijke voordelen:**

- Centrale registratie van technische problemen.
- Betere opvolging door IT support.
- Duidelijke verantwoordelijkheden en prioriteiten.

### 7.3 Rapportering en Business Intelligence

Een rapporteringssysteem kan gebruikt worden om gegevens uit NovaDesk te analyseren en om te zetten in rapporten en dashboards.

Voorbeelden van mogelijke rapporten zijn:

- Aantal openstaande aanvragen.
- Aantal afgehandelde aanvragen.
- Gemiddelde behandelingstijd.
- Aantal urgente aanvragen.
- Verdeling van aanvragen per categorie.

Deze informatie kan teamleads en de product owner ondersteunen bij het nemen van beslissingen.

### 7.4 Identity management

Een identity management-systeem wordt gebruikt voor het centraal beheren van gebruikersaccounts, authenticatie en toegangsrechten.

Een mogelijke koppeling met NovaDesk zou medewerkers toelaten om zich aan te melden met hun bestaande bedrijfsaccount.

**Mogelijke voordelen:**

- Centraal gebruikersbeheer.
- Betere beveiliging.
- Eenvoudiger beheer van toegangsrechten.
- Mogelijkheid tot Single Sign-On (SSO).

### 7.5 Logging en monitoring

Een centraal logging- en monitoringsysteem kan gebruikt worden om de beschikbaarheid, prestaties en technische werking van NovaDesk op te volgen.

IT support en developers zouden hiermee sneller technische problemen kunnen detecteren en onderzoeken.

**Mogelijke voordelen:**

- Snellere detectie van technische fouten.
- Centrale beschikbaarheid van logs.
- Betere opvolging van de beschikbaarheid van de applicatie.
- Automatische waarschuwingen bij problemen.

### 7.6 Overzicht van het softwarelandschap

| Systeem | Functie | Mogelijke koppeling met NovaDesk |
|---|---|---|
| CRM | Klantgegevens beheren. | Klantgegevens raadplegen bij aanvragen. |
| Ticketing | Technische problemen opvolgen. | Incidenten en ondersteuningsvragen registreren. |
| Rapportering | Gegevens analyseren. | Statistieken over klantaanvragen verwerken. |
| Identity management | Gebruikers en toegangsrechten beheren. | Centrale authenticatie en autorisatie. |
| Logging en monitoring | Technische werking opvolgen. | Logs, metrics en waarschuwingen verzamelen. |

Deze koppelingen zijn mogelijke toekomstige integraties. Ze worden niet als bestaande functionaliteiten van de huidige NovaDesk Request Tracker beschouwd.

## 8. Mijn rol als junior developer

Binnen deze opdracht neem ik de rol van junior developer op.

Mijn verantwoordelijkheid bestaat uit het technisch verkennen van de bestaande applicatie, het onderzoeken van gebruikersproblemen en het documenteren van mijn bevindingen.

Hierbij besteed ik aandacht aan:

- Het begrijpen van de behoeften van verschillende gebruikers.
- Het onderzoeken en reproduceren van gebruikersklachten.
- Het registreren van problemen via GitHub Issues.
- Het opvolgen van werkzaamheden via een Project Board.
- Het verbeteren van de technische documentatie.
- Het opzetten van een reproduceerbare ontwikkelomgeving.
- Het ondersteunen van automatische tests en CI/CD.
- Het onderzoeken van logging en monitoring.

Het doel is niet om alle bestaande problemen onmiddellijk op te lossen, maar om ze professioneel te onderzoeken en voldoende duidelijk te documenteren.

## 9. Conclusie

De NovaDesk Request Tracker ondersteunt een belangrijk bedrijfsproces binnen NovaDesk: het registreren en opvolgen van klantaanvragen.

Verschillende medewerkers zijn afhankelijk van de correcte werking van de applicatie. Technische problemen en een onvoldoende gebruiksvriendelijke interface kunnen daarom gevolgen hebben voor meerdere afdelingen.

Door rekening te houden met de organisatiecontext kan een developer beter begrijpen waarom bepaalde problemen belangrijk zijn en welke verbeteringen prioriteit moeten krijgen.

Daarnaast kan de applicatie in een professionele omgeving deel uitmaken van een groter softwarelandschap met onder andere CRM, ticketing, rapportering, identity management en monitoring.

## 10. Bronnen

- IT Landscape – Projectbrief, onderdeel 7.2: Organisatiecontext begrijpen.
- IT Landscape – Project Klachtenbundel, klachten K-001 tot en met K-012.
- IT Landscape – Beoordelingsrubric, onderdeel 4.1.
- Eigen applicatieverkenning: [01 Applicatieverkenning](01-applicatieverkenning.md).