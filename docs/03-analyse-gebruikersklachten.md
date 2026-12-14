## 3. K-003 – Zoekfunctie geeft vreemde resultaten

### 3.1 Oorspronkelijke klacht

De gebruiker meldt dat de zoekfunctie binnen het aanvragenoverzicht niet altijd de verwachte resultaten oplevert. Hierdoor is het moeilijk om bepaalde klantaanvragen terug te vinden.

### 3.2 Type melding

- **Primaire classificatie:** functionele bug.
- **Secundaire classificatie:** usabilityprobleem.
- **Betrokken functionaliteit:** zoekfunctie binnen het aanvragenoverzicht.

### 3.3 Onderzochte stappen

Tijdens het onderzoeken van de zoekfunctie heb ik verschillende zoekopdrachten uitgevoerd.

1. Navigeren naar het aanvragenoverzicht.
2. Zoeken op de titel van een bestaande aanvraag.
3. Zoeken op de volledige klantnaam.
4. Zoeken op een gedeelte van de klantnaam.
5. Zoeken op andere gegevens uit de tabel, zoals Assigned to en Category.
6. Een zoekterm invoeren waarvoor geen resultaten bestaan.
7. De zoekterm verwijderen via het kruisje (X) in het zoekveld.
8. Opnieuw op Search klikken.
9. De pagina vernieuwen om te controleren of het oorspronkelijke overzicht terugkeert.
10. De browserconsole controleren op eventuele foutmeldingen.

### 3.4 Verwacht gedrag

Van een gebruiksvriendelijke zoekfunctie verwacht ik dat relevante aanvragen gemakkelijk teruggevonden kunnen worden.

De zoekfunctie zou gedeeltelijke klantnamen moeten ondersteunen. Wanneer een gebruiker bijvoorbeeld zoekt op `Polar`, zou een aanvraag van de klant `Polar Retail` gevonden moeten worden.

Daarnaast zou duidelijk aangegeven moeten worden op welke gegevens gezocht kan worden.

Wanneer de gebruiker de zoekterm verwijdert en opnieuw op Search klikt, verwacht ik dat het volledige aanvragenoverzicht opnieuw weergegeven wordt.

### 3.5 Effectief gedrag

Tijdens mijn onderzoek heb ik drie problemen vastgesteld.

#### Probleem 1 – Beperkte zoekmogelijkheden

De zoekfunctie lijkt enkel resultaten op basis van de titel en klantnaam terug te geven.

Andere gegevens die zichtbaar zijn in de tabel, zoals Assigned to en Category, kunnen niet via het zoekveld teruggevonden worden.

Dit kan verwarrend zijn voor gebruikers, aangezien de interface niet duidelijk aangeeft welke gegevens doorzoekbaar zijn.

#### Probleem 2 – Gedeeltelijke klantnamen worden niet gevonden

Bij het zoeken op klantnaam moet de volledige klantnaam ingevoerd worden om de betreffende aanvraag terug te vinden.

Bijvoorbeeld:

| Zoekterm | Resultaat |
|---|---|
| `Polar Retail` | De betreffende aanvraag wordt gevonden. |
| `Polar` | De betreffende aanvraag wordt niet gevonden. |

Hierdoor moet de gebruiker de volledige klantnaam kennen om een aanvraag via deze zoekmethode terug te vinden.

#### Probleem 3 – Aanvragenoverzicht wordt niet hersteld

Wanneer een zoekopdracht geen resultaten oplevert en de gebruiker vervolgens de zoekterm verwijdert via het kruisje (X), blijft het aanvragenoverzicht leeg nadat opnieuw op Search geklikt wordt.

Het vernieuwen van de pagina lost dit probleem niet op.

Tijdens deze test heb ik geen foutmeldingen vastgesteld in de browserconsole.

### 3.6 Bewijsstukken

De volgende screenshots dienen als bewijs van de vastgestelde problemen:

#### Zoeken op volledige klantnaam

![Volledige klantnaam](../screenshots/klachten/K003-01-volledige-klantnaam.png)

#### Zoeken op gedeeltelijke klantnaam

![Gedeeltelijke klantnaam](../screenshots/klachten/K003-02-gedeeltelijke-klantnaam.png)

#### Zoeken op toegewezen medewerker

![Assigned to](../screenshots/klachten/K003-03-assigned-to.png)

#### Zoeken op categorie

![Category](../screenshots/klachten/K003-04-category.png)

#### Zoekopdracht zonder resultaten

![Geen resultaten](../screenshots/klachten/K003-05-geen-resultaten.png)

#### Zoekterm verwijderen

![Leeg aanvragenoverzicht](../screenshots/klachten/K003-06-search-reset.png)

#### Pagina vernieuwen

![Resultaat na refresh](../screenshots/klachten/K003-07-page-refresh.png)

#### Controle van de browserconsole

![Browserconsole](../screenshots/klachten/K003-08-browser-console.png)

### 3.7 Reproduceerbaarheid

De problemen werden vastgesteld tijdens mijn lokale applicatieonderzoek.

Het probleem met het lege aanvragenoverzicht kan onderzocht worden aan de hand van de volgende reproductiestappen:

1. Open het aanvragenoverzicht.
2. Voer een zoekterm in waarvoor geen resultaten bestaan.
3. Klik op Search.
4. Verwijder de zoekterm via het kruisje (X).
5. Klik opnieuw op Search.
6. Controleer of het volledige aanvragenoverzicht terugkeert.

De frequentie van het probleem moet nog verder gecontroleerd worden door deze stappen meerdere keren te herhalen.

### 3.8 Impact op de organisatie

De beperkte werking van de zoekfunctie kan verschillende gevolgen hebben voor NovaDesk:

- Medewerkers verliezen tijd bij het terugvinden van klantaanvragen.
- Gebruikers moeten mogelijk de exacte klantnaam kennen.
- Gebruikers kunnen verkeerde verwachtingen hebben over de beschikbare zoekmogelijkheden.
- Een leeg aanvragenoverzicht kan de indruk geven dat er geen aanvragen meer beschikbaar zijn.
- Medewerkers kunnen gehinderd worden bij het uitvoeren van hun dagelijkse werkzaamheden.
- IT support kan extra ondersteuningsvragen ontvangen.

Voor customer service agents en teamleads is een betrouwbare zoekfunctie belangrijk om klantaanvragen efficiënt te kunnen opvolgen.

### 3.9 Prioriteit

**Voorgestelde prioriteit: Hoog**

De zoekfunctie ondersteunt een belangrijk onderdeel van het dagelijkse bedrijfsproces.

Vooral het probleem waarbij het aanvragenoverzicht leeg blijft na het verwijderen van een zoekterm heeft een grotere functionele impact.

Er is tijdens het onderzoek geen gegevensverlies vastgesteld. Het probleem heeft betrekking op het zoeken en weergeven van aanvragen.

### 3.10 Verbeteringsvoorstellen

De zoekfunctie kan op verschillende manieren verbeterd worden:

- Gedeeltelijke klantnamen ondersteunen.
- Zoeken op meerdere relevante gegevens, zoals Assigned to en Category, mogelijk maken.
- Duidelijk aangeven welke gegevens doorzoekbaar zijn.
- Het volledige aanvragenoverzicht opnieuw laden wanneer het zoekveld leeg is.
- Een afzonderlijke knop voorzien om de zoekopdracht te wissen.
- Automatische tests toevoegen voor lege zoekopdrachten en gedeeltelijke zoektermen.

### 3.11 Gekoppelde GitHub Issue

**GitHub Issue:** [#1 – K-003 – Search functionality returns incomplete results and fails to reset request list](https://github.com/veronikabiegel/novadesk-request-tracker/issues/1)

**GitHub Issue:** Nog aan te maken.

### 3.12 Conclusie

Tijdens het onderzoek heb ik vastgesteld dat de zoekfunctie binnen de NovaDesk Request Tracker niet altijd het verwachte gedrag vertoont.

De beperkte zoekmogelijkheden en het ontbreken van ondersteuning voor gedeeltelijke klantnamen verminderen de gebruiksvriendelijkheid van de applicatie.

Daarnaast vormt het niet herstellen van het aanvragenoverzicht na het wissen van een zoekterm een functioneel probleem.

Hoewel er geen foutmeldingen zichtbaar waren in de browserconsole, wijkt het gedrag van de applicatie af van mijn verwachtingen.

De klacht is op basis van mijn uitgevoerde tests bevestigd. Verder technisch onderzoek is nodig om de exacte oorzaak van de problemen vast te stellen.


## 4. K-006 – Statuswijziging wordt soms niet opgeslagen

### 4.1 Oorspronkelijke klacht

De gebruiker meldt dat een statuswijziging naar `Resolved` niet correct wordt opgeslagen. Na het aanpassen van de status blijkt de aanvraag nog steeds de oorspronkelijke status te hebben.

Hierdoor is de gebruiker onzeker of de uitgevoerde wijziging succesvol werd verwerkt.

### 4.2 Type melding

- **Primaire classificatie:** functionele bug.
- **Secundaire classificatie:** usability- en performantieprobleem.
- **Betrokken functionaliteit:** aanpassen en opslaan van de status van klantaanvragen.

### 4.3 Onderzochte stappen

Tijdens mijn onderzoek heb ik aanvraag nummer 25 gebruikt om verschillende statuswijzigingen te testen.

1. Inloggen als administrator.
2. Navigeren naar het aanvragenoverzicht.
3. Aanvraag nummer 25 openen.
4. Op Edit klikken.
5. De status wijzigen naar `Resolved`.
6. Op Save klikken.
7. Wachten tot de applicatie terugkeert naar de detailpagina.
8. De weergegeven status controleren.
9. De pagina vernieuwen.
10. Terugkeren naar het aanvragenoverzicht en de status opnieuw controleren.
11. De statistieken op het dashboard controleren.
12. Andere statuswijzigingen uitvoeren.
13. De browserconsole controleren op foutmeldingen.
14. De auditlog van de aanvraag onderzoeken.

### 4.4 Verwacht gedrag

Wanneer een gebruiker een geldige status selecteert en op Save klikt, verwacht ik dat:

- De nieuwe status correct wordt opgeslagen.
- De detailpagina binnen een redelijke tijd opnieuw geladen wordt.
- De nieuwe status zichtbaar is in het aanvragenoverzicht.
- De relevante dashboardstatistieken bijgewerkt worden.
- De status behouden blijft na het vernieuwen van de pagina.
- De gebruiker een duidelijke bevestiging of foutmelding ontvangt.
- De auditlog correct weergeeft welke wijziging werd uitgevoerd.

### 4.5 Effectief gedrag

Tijdens mijn onderzoek heb ik verschillende problemen vastgesteld.

#### Probleem 1 – Status Resolved wordt niet opgeslagen

Wanneer ik de status van aanvraag nummer 25 wijzig naar `Resolved` en vervolgens op Save klik, wordt de gewenste statuswijziging niet uitgevoerd.

Na het opslaan keert de applicatie uiteindelijk terug naar de detailpagina, maar de oorspronkelijke status blijft behouden.

Het vernieuwen van de pagina heeft geen effect. Ook bij het terugkeren naar het aanvragenoverzicht blijft de oorspronkelijke status zichtbaar.

De aantallen op het dashboard veranderen tijdens deze mislukte statuswijziging eveneens niet.

Tijdens deze test werden geen foutmeldingen weergegeven in de browserconsole.

#### Probleem 2 – Lange laadtijd na het opslaan

Na het klikken op Save blijft de pagina gedurende enige tijd laden. De browser toont een laadindicator, terwijl de gebruiker op de verwerking van de wijziging wacht.

Uiteindelijk wordt de detailpagina opnieuw weergegeven, maar de gewenste statuswijziging is niet uitgevoerd.

Dit zorgt voor onzekerheid bij de gebruiker, aangezien niet onmiddellijk duidelijk is of de applicatie de wijziging nog aan het verwerken is of dat er een probleem is opgetreden.

De exacte laadtijd werd tijdens deze test niet gemeten.

#### Probleem 3 – Verschillend gedrag per status

Om te onderzoeken of het probleem bij alle statussen voorkomt, heb ik verschillende statuswijzigingen getest.

| Status | Testresultaat |
|---|---|
| New | Correct opgeslagen |
| In progress | Correct opgeslagen |
| Waiting | Niet getest |
| Resolved | Niet opgeslagen |
| Closed | Correct opgeslagen |

Uit deze resultaten blijkt dat het probleem zich bij de geteste statussen specifiek voordoet bij `Resolved`.

De applicatie is dus wel in staat om bepaalde statuswijzigingen correct op te slaan.

#### Probleem 4 – Onduidelijke registratie in de auditlog

Tijdens het onderzoeken van aanvraag nummer 25 heb ik vastgesteld dat de auditlog meerdere updates registreert.

Een selectie van de geregistreerde logregels:

```text
2026-12-13 19:20 — Request 25 updated
2026-12-13 19:22 — Request 25 updated
2026-12-13 19:23 — Request 25 updated
2026-12-13 19:25 — Request 25 updated
2026-12-13 19:26 — Request 25 updated
2026-12-13 19:27 — Request 25 updated
```

In totaal waren er vijftien updatemeldingen zichtbaar tijdens het onderzoek.

De auditlog vermeldt enkel dat de aanvraag bijgewerkt werd. Er wordt niet aangegeven welke velden gewijzigd werden, wat de oorspronkelijke waarde was of wat de nieuwe waarde is.

Hierdoor is het moeilijk om op basis van de auditlog vast te stellen welke statuswijzigingen daadwerkelijk succesvol uitgevoerd werden.

De aanwezigheid van een updatemelding vormt dus geen voldoende bewijs dat de gewenste statuswijziging correct werd opgeslagen.

#### Probleem 5 – Tijdsverschil in de auditlog

Tijdens het controleren van de auditlog merkte ik op dat de weergegeven tijdstippen ongeveer één uur achterliepen op mijn lokale tijd.

De auditlog toonde tijdstippen tussen 19:20 en 19:27, terwijl mijn lokale tijd tussen 20:20 en 20:27 lag.

Een mogelijke verklaring is dat de applicatie tijdstippen in UTC registreert, terwijl de lokale Belgische tijd in december UTC+1 is.

De exacte oorzaak werd nog niet technisch bevestigd.

Wanneer de applicatie UTC gebruikt, is dit op zich geen technische fout. Het ontbreken van een duidelijke tijdzonevermelding kan echter verwarrend zijn voor gebruikers en IT support.

### 4.6 Bewijsstukken

Voor deze klacht worden screenshots verzameld van:

#### Oorspronkelijke status

![Oorspronkelijke status](../screenshots/klachten/K006-01-originele-status.png)

#### Resolved geselecteerd

![Resolved geselecteerd](../screenshots/klachten/K006-02-status-resolved.png)

#### Resultaat na opslaan

![Status na opslaan](../screenshots/klachten/K006-03-na-opslaan.png)

#### Resultaat na refresh

![Status na refresh](../screenshots/klachten/K006-04-na-refresh.png)

#### Succesvolle statuswijziging

![Andere status](../screenshots/klachten/K006-05-andere-status.png)

#### Auditlog

![Auditlog](../screenshots/klachten/K006-06-audit-log.png)

#### Browserconsole

![Browserconsole](../screenshots/klachten/K006-07-browser-console.png)

#### Dashboard

![Dashboard](../screenshots/klachten/K006-08-dashboard.png)

### 4.7 Reproduceerbaarheid

Het probleem werd vastgesteld tijdens het lokaal testen van aanvraag nummer 25.

De statuswijziging naar `Resolved` wordt niet correct opgeslagen, terwijl wijzigingen naar `New`, `In progress` en `Closed` wel succesvol uitgevoerd kunnen worden.

Het probleem blijft zichtbaar na het vernieuwen van de pagina en het opnieuw openen van het aanvragenoverzicht.

Om de reproduceerbaarheid verder te bevestigen, kan dezelfde test uitgevoerd worden met andere aanvragen en gebruikersaccounts.

### 4.8 Impact op de organisatie

Het niet correct opslaan van statuswijzigingen kan verschillende gevolgen hebben voor NovaDesk:

- Afgehandelde aanvragen kunnen onterecht als openstaand weergegeven blijven.
- Medewerkers kunnen dezelfde aanvraag meerdere keren proberen te behandelen.
- Teamleads kunnen een onjuist beeld krijgen van de voortgang van aanvragen.
- Dashboardstatistieken kunnen afwijken van de werkelijke operationele situatie.
- Lange laadtijden kunnen leiden tot tijdverlies en frustratie.
- Onduidelijke auditlogs bemoeilijken het onderzoeken van wijzigingen.
- Onduidelijke tijdstippen kunnen het vergelijken van gebeurtenissen en technische logs bemoeilijken.

Een betrouwbare statusregistratie is belangrijk voor de dagelijkse opvolging van klantaanvragen.

### 4.9 Prioriteit

**Voorgestelde prioriteit: Hoog**

Het aanpassen van de status van een aanvraag is een kernfunctionaliteit van de NovaDesk Request Tracker.

Wanneer een aanvraag niet correct als opgelost geregistreerd kan worden, kan dit gevolgen hebben voor de opvolging van klantaanvragen en de betrouwbaarheid van de rapportering.

Andere statuswijzigingen blijven wel beschikbaar, waardoor de applicatie niet volledig onbruikbaar is.

### 4.10 Verbeteringsvoorstellen

De volgende verbeteringen kunnen overwogen worden:

- Controleren waarom de status `Resolved` niet correct verwerkt wordt.
- Geldige statuswaarden consistent gebruiken binnen de gebruikersinterface en backend.
- Een duidelijke foutmelding tonen wanneer een statuswijziging niet opgeslagen kan worden.
- Een bevestigingsmelding tonen na een succesvolle statuswijziging.
- De oorzaak van de lange laadtijd onderzoeken.
- Auditlogs uitbreiden met de oorspronkelijke en nieuwe status.
- Duidelijk onderscheid maken tussen succesvolle en mislukte wijzigingen.
- De gebruikte tijdzone vermelden bij tijdstippen in de auditlog.
- Tijdstippen eventueel omzetten naar de lokale tijdzone van de gebruiker.
- Automatische tests voorzien voor alle beschikbare statuswijzigingen.

### 4.11 Gekoppelde GitHub Issue

**GitHub Issue:** [#2 – K-006 – Resolved status is not saved and update feedback is unclear](https://github.com/veronikabiegel/novadesk-request-tracker/issues/2)

### 4.12 Conclusie

Tijdens mijn onderzoek heb ik de oorspronkelijke gebruikersklacht bevestigd.

De status `Resolved` wordt niet correct opgeslagen, terwijl andere geteste statussen wel succesvol aangepast kunnen worden.

Daarnaast heb ik vastgesteld dat de applicatie na het opslaan gedurende enige tijd blijft laden en dat de gebruiker onvoldoende duidelijke feedback ontvangt over het resultaat van de wijziging.

Ook de auditlog bevat onvoldoende gedetailleerde informatie om de uitgevoerde statuswijzigingen eenvoudig te controleren.

Het waargenomen tijdsverschil in de auditlog kan mogelijk verklaard worden door het gebruik van UTC, maar dit moet nog verder onderzocht worden.

De exacte technische oorzaak van de mislukte statuswijziging moet verder onderzocht worden. De uitgevoerde tests tonen aan dat de functionaliteit niet volledig werkt zoals verwacht.

## 5. K-002 – Onzeker of nieuwe aanvraag bewaard werd

### 5.1 Oorspronkelijke klacht

De gebruiker is onzeker of een nieuwe aanvraag succesvol werd opgeslagen, aangezien de applicatie na het aanmaken geen duidelijke bevestigingsmelding toont.

Hierdoor moet de gebruiker zelf controleren of de aanvraag daadwerkelijk geregistreerd werd.

### 5.2 Type melding

- **Primaire classificatie:** usabilityprobleem.
- **Secundaire classificatie:** functionele bug en onvoldoende formuliervalidatie.
- **Betrokken functionaliteit:** aanmaken van nieuwe klantaanvragen, gebruikersfeedback en foutafhandeling.

### 5.3 Onderzochte stappen

Tijdens mijn onderzoek heb ik verschillende scenario's getest binnen het formulier voor het aanmaken van een nieuwe aanvraag.

1. Navigeren naar het aanvragenoverzicht.
2. Op New Request klikken.
3. Alle formuliervelden invullen met geldige gegevens.
4. De aanvraag opslaan.
5. Controleren of een bevestigingsmelding verschijnt.
6. Controleren naar welke pagina de gebruiker wordt doorgestuurd.
7. Controleren of de aanvraag daadwerkelijk werd aangemaakt.
8. Een nieuwe aanvraag proberen aan te maken waarbij enkel de titel ingevuld is.
9. De weergegeven foutmelding onderzoeken.
10. Controleren of verplichte velden duidelijk aangeduid worden.
11. Twee aanvragen met een identieke titel proberen aan te maken.
12. Controleren hoe de applicatie omgaat met invoer die uitsluitend uit spaties bestaat.

### 5.4 Verwacht gedrag

Wanneer een gebruiker een formulier correct invult en een nieuwe aanvraag aanmaakt, verwacht ik dat:

- De aanvraag correct opgeslagen wordt.
- Een duidelijke bevestigingsmelding verschijnt.
- De gebruiker de aangemaakte aanvraag gemakkelijk kan terugvinden.
- Verplichte velden duidelijk aangeduid worden.
- Onvolledige of ongeldige invoer op een gebruiksvriendelijke manier afgehandeld wordt.
- Validatiefouten duidelijk aangeven welke gegevens ontbreken of incorrect zijn.
- Invoer die uitsluitend uit spaties bestaat niet als geldige inhoud aanvaard wordt.

### 5.5 Effectief gedrag

Tijdens mijn onderzoek heb ik verschillende problemen en aandachtspunten vastgesteld.

#### Probleem 1 – Geen bevestiging na het aanmaken van een aanvraag

Wanneer alle formuliervelden correct ingevuld worden, wordt de nieuwe aanvraag onmiddellijk aangemaakt.

Na het opslaan wordt de gebruiker automatisch doorgestuurd naar het algemene aanvragenoverzicht en niet naar de detailpagina van de nieuw aangemaakte aanvraag.

Er verschijnt geen expliciete bevestigingsmelding die aangeeft dat de aanvraag succesvol opgeslagen werd.

Hierdoor moet de gebruiker zelf in het aanvragenoverzicht controleren of de aanvraag daadwerkelijk geregistreerd werd.

De opslagfunctionaliteit werkt bij geldige invoer, maar de gebruikersfeedback is onvoldoende.

#### Probleem 2 – HTTP 500-fout bij een onvolledig formulier

Wanneer enkel de titel van een nieuwe aanvraag ingevuld wordt en vervolgens op de knop voor het opslaan geklikt wordt, verschijnt de volgende foutpagina:

> 500 — Something went wrong
>
> A technical error occurred.
>
> If this keeps happening, contact IT support.
>
> Go back

De aanvraag wordt in dit geval niet aangemaakt.

De foutpagina is visueel eenvoudig en bevat een begrijpelijke verwijzing naar IT support. Daarnaast wordt een mogelijkheid aangeboden om terug te keren naar het dashboard.

Dit zijn positieve aspecten van de algemene foutafhandeling.

De foutmelding is echter onvoldoende afgestemd op de situatie. De gebruiker krijgt een technische HTTP 500-fout, terwijl het probleem veroorzaakt wordt door het indienen van een onvolledig formulier.

Er wordt niet aangegeven welke gegevens ontbreken of hoe de gebruiker het probleem zelf kan oplossen.

#### Probleem 3 – Onvoldoende zichtbare formuliervalidatie

Tijdens het invullen van het formulier zijn er geen duidelijke meldingen zichtbaar die aangeven welke verplichte gegevens ontbreken.

De gebruiker kan een onvolledig formulier indienen zonder vooraf gewaarschuwd te worden.

Pas na het indienen verschijnt een algemene technische foutmelding.

Hoewel de applicatie voorkomt dat de geteste onvolledige aanvraag opgeslagen wordt, ontbreekt een gebruiksvriendelijke validatie van de invoer.

Dit kan ertoe leiden dat gebruikers onnodig naar IT support verwezen worden voor problemen die zij zelf zouden kunnen oplossen.

#### Aandachtspunt 4 – Identieke titels worden aanvaard

Tijdens het onderzoek heb ik vastgesteld dat het mogelijk is om meerdere aanvragen met een identieke titel aan te maken.

De applicatie toont hierbij geen waarschuwing.

Het toestaan van identieke titels is niet noodzakelijk een functionele bug, aangezien verschillende klantaanvragen dezelfde titel kunnen hebben.

In combinatie met het ontbreken van een bevestigingsmelding kan dit echter het risico op onbedoelde dubbele registraties verhogen.

Een gebruiker die onzeker is of een aanvraag opgeslagen werd, kan dezelfde aanvraag opnieuw proberen aan te maken.

#### Positieve vaststelling – Invoer bestaande uit spaties

Tijdens het testen van de invoervalidatie heb ik vastgesteld dat invoer bestaande uit twee spaties als lege invoer beschouwd wordt.

De applicatie behandelt deze invoer dus niet als geldige inhoud.

Dit is een positief aspect van de bestaande invoervalidatie.

#### Overzicht van de testresultaten

| Testscenario | Effectief resultaat | Beoordeling |
|---|---|---|
| Volledig en correct ingevuld formulier | Aanvraag wordt aangemaakt | Correct |
| Bevestigingsmelding na opslaan | Geen bevestigingsmelding | Onvoldoende |
| Navigatie na opslaan | Doorverwijzing naar aanvragenoverzicht | Verbeterpunt |
| Enkel titel ingevuld | HTTP 500-fout | Incorrecte foutafhandeling |
| Onvolledig formulier | Aanvraag wordt niet aangemaakt | Correcte weigering |
| Melding bij ontbrekende velden | Geen specifieke validatiemelding | Onvoldoende |
| Identieke titels | Worden aanvaard | Aandachtspunt |
| Invoer bestaande uit twee spaties | Wordt als leeg beschouwd | Correct |

### 5.6 Bewijsstukken

Voor deze klacht worden de volgende bewijsstukken verzameld:

#### Volledig ingevuld formulier

![Formulier](../screenshots/klachten/K002-01-formulier.png)

#### Resultaat na aanmaken

![Geen bevestiging](../screenshots/klachten/K002-02-na-aanmaken.png)

#### Succesvol aangemaakte aanvraag

![Nieuwe aanvraag](../screenshots/klachten/K002-03-aanvraag-aangemaakt.png)

#### Onvolledig formulier

![Onvolledig formulier](../screenshots/klachten/K002-04-onvolledig-formulier.png)

#### HTTP 500-foutmelding

![HTTP 500](../screenshots/klachten/K002-05-http-500.png)

#### Identieke titels

![Identieke titels](../screenshots/klachten/K002-06-identieke-titels.png)

#### Validatie van spaties

![Spaties validatie](../screenshots/klachten/K002-07-spaties-validatie.png)


### 5.7 Reproduceerbaarheid

De oorspronkelijke klacht werd bevestigd tijdens het lokaal testen van de applicatie.

Bij het succesvol aanmaken van een aanvraag verschijnt geen expliciete bevestigingsmelding.

Daarnaast werd vastgesteld dat het indienen van een formulier waarbij enkel de titel ingevuld is, resulteert in een HTTP 500-fout.

De uitgevoerde tests tonen aan dat de applicatie geldige en bepaalde ongeldige invoer verschillend behandelt, maar onvoldoende duidelijke feedback geeft aan de gebruiker.

De exacte frequentie van deze problemen werd niet systematisch gemeten.

### 5.8 Impact op de organisatie

De vastgestelde problemen kunnen verschillende gevolgen hebben voor NovaDesk:

- Medewerkers zijn onzeker of klantaanvragen correct geregistreerd werden.
- Gebruikers moeten extra handelingen uitvoeren om de registratie te controleren.
- Het risico op onbedoelde dubbele aanvragen neemt toe.
- Medewerkers verliezen tijd bij het opnieuw invoeren van gegevens.
- Technische foutmeldingen kunnen verwarring veroorzaken.
- IT support kan onnodige ondersteuningsvragen ontvangen.
- Nieuwe medewerkers kunnen meer begeleiding nodig hebben bij het gebruiken van de applicatie.
- Het vertrouwen in de betrouwbaarheid van de applicatie kan afnemen.

Voor salesmedewerkers en customer service agents is duidelijke feedback belangrijk, aangezien zij regelmatig nieuwe klantaanvragen registreren.

### 5.9 Prioriteit

**Voorgestelde prioriteit: Gemiddeld**

De kernfunctionaliteit voor het aanmaken van geldige aanvragen werkt.

Het ontbreken van een bevestigingsmelding verhindert de gebruiker niet om een aanvraag te registreren, maar vermindert de gebruiksvriendelijkheid en verhoogt het risico op dubbele registraties.

De HTTP 500-fout bij onvolledige invoer vormt een bijkomend functioneel probleem dat afzonderlijk onderzocht moet worden.

### 5.10 Verbeteringsvoorstellen

De volgende verbeteringen kunnen overwogen worden:

- Een duidelijke bevestigingsmelding tonen na het succesvol aanmaken van een aanvraag.
- Het aanvraagnummer opnemen in de bevestigingsmelding.
- De gebruiker eventueel doorsturen naar de detailpagina van de nieuw aangemaakte aanvraag.
- Verplichte formuliervelden duidelijk aanduiden.
- Ontbrekende gegevens controleren voordat het formulier verwerkt wordt.
- Specifieke validatiemeldingen tonen bij de betrokken formuliervelden.
- Zowel client-side als server-side validatie voorzien.
- Voorkomen dat verwachte validatiefouten resulteren in een HTTP 500-fout.
- Reeds ingevulde gegevens behouden wanneer een validatiefout optreedt.
- Eventueel waarschuwen wanneer een mogelijk dubbele aanvraag geregistreerd wordt.
- De bestaande controle op invoer die uitsluitend uit spaties bestaat behouden.
- Automatische tests toevoegen voor geldige, onvolledige en ongeldige formulierinvoer.

### 5.11 Gekoppelde GitHub Issue

**GitHub Issue:** [#3 – K-002 – Missing confirmation message after creating a request](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3)

### 5.12 Conclusie

Tijdens mijn onderzoek heb ik de oorspronkelijke gebruikersklacht bevestigd.

Nieuwe aanvragen worden bij geldige invoer correct aangemaakt, maar de applicatie toont geen expliciete bevestigingsmelding. De gebruiker wordt rechtstreeks doorgestuurd naar het aanvragenoverzicht en moet zelf controleren of de registratie succesvol was.

Daarnaast heb ik vastgesteld dat onvolledige formulierinvoer resulteert in een algemene technische HTTP 500-fout, zonder specifieke informatie over de ontbrekende gegevens.

Hoewel de applicatie bepaalde ongeldige invoer correct weigert, is de communicatie naar de gebruiker onvoldoende.

Positief is dat invoer die uitsluitend uit spaties bestaat als leeg beschouwd wordt en dat de algemene foutpagina een eenvoudige vormgeving heeft.

De belangrijkste verbeterpunten zijn het voorzien van duidelijke bevestigingsmeldingen, gebruiksvriendelijke formuliervalidatie en een betere afhandeling van verwachte invoerfouten.

## 6. K-004 – Viewer ziet knop die hij niet lijkt te mogen gebruiken

### 6.1 Oorspronkelijke klacht

De gebruiker met de rol Viewer merkt op dat er een knop zichtbaar is waarmee aanvragen bewerkt kunnen worden.

Wanneer de gebruiker deze functionaliteit probeert te gebruiken, wordt de actie geweigerd.

Hierdoor ontstaat onduidelijkheid over welke functionaliteiten beschikbaar zijn voor gebruikers met de rol Viewer.

### 6.2 Type melding

- **Primaire classificatie:** rechten, rollen en governance.
- **Secundaire classificatie:** usabilityprobleem en mogelijk autorisatieprobleem.
- **Betrokken functionaliteit:** toegangscontrole, gebruikersrollen en het beheren van klantaanvragen.

### 6.3 Onderzochte stappen

Tijdens mijn onderzoek heb ik de functionaliteiten van de applicatie getest met een gebruikersaccount met de rol Viewer.

1. Inloggen als Viewer.
2. Navigeren naar het aanvragenoverzicht.
3. Controleren of de Edit-knop zichtbaar is.
4. Op Edit klikken vanuit het aanvragenoverzicht.
5. De weergegeven foutmelding onderzoeken.
6. De detailpagina van een bestaande aanvraag openen.
7. Controleren of de Edit-knop ook daar zichtbaar is.
8. Proberen de aanvraag vanuit de detailpagina te bewerken.
9. Een nieuwe aanvraag aanmaken als Viewer.
10. Proberen de nieuw aangemaakte aanvraag te bewerken.
11. De resultaten van de verschillende acties vergelijken.

### 6.4 Verwacht gedrag

Een gebruiker met uitsluitend leesrechten zou aanvragen moeten kunnen bekijken, maar niet aanmaken of wijzigen.

Ik verwacht dat:

- De Viewer bestaande aanvragen kan bekijken.
- Knoppen voor niet-toegestane acties verborgen of uitgeschakeld worden.
- De applicatie ongeoorloofde wijzigingen weigert.
- De Viewer geen nieuwe aanvragen kan aanmaken indien deze rol uitsluitend leesrechten heeft.
- Een eventuele foutmelding duidelijk aangeeft dat de gebruiker onvoldoende rechten heeft.
- De toegangsrechten consistent toegepast worden binnen de volledige applicatie.

### 6.5 Effectief gedrag

Tijdens mijn onderzoek heb ik verschillende problemen en positieve aspecten vastgesteld.

#### Probleem 1 – Edit-knop zichtbaar in het aanvragenoverzicht

Wanneer ik ingelogd ben als Viewer, is de Edit-knop zichtbaar in het algemene aanvragenoverzicht.

Wanneer ik op deze knop klik, verschijnt de volgende foutmelding:

> 403 — Action not allowed
>
> This action could not be completed.
>
> If this keeps happening, contact IT support.

De aanvraag kan niet bewerkt worden.

Hoewel de applicatie de actie correct weigert, is het verwarrend dat de gebruiker een knop te zien krijgt voor een functionaliteit waarvoor hij geen toegangsrechten heeft.

#### Probleem 2 – Edit-knop zichtbaar op de detailpagina

Ook op de detailpagina van een bestaande aanvraag is de Edit-knop zichtbaar voor een Viewer.

Wanneer ik deze knop gebruik, verschijnt dezelfde HTTP 403-foutmelding.

De toegangscontrole voor het bewerken van aanvragen wordt dus zowel vanuit het aanvragenoverzicht als vanuit de detailpagina toegepast.

De gebruikersinterface houdt echter onvoldoende rekening met de rechten van de ingelogde gebruiker.

#### Probleem 3 – Viewer kan nieuwe aanvragen aanmaken

Tijdens een aanvullende test heb ik vastgesteld dat het mogelijk is om als Viewer een nieuwe aanvraag aan te maken.

Wanneer ik vervolgens probeer om deze nieuw aangemaakte aanvraag te bewerken, verschijnt opnieuw dezelfde HTTP 403-foutmelding.

Dit wijst op een inconsistentie in de toepassing van de gebruikersrechten.

De Viewer kan een nieuwe aanvraag registreren, maar kan deze daarna niet aanpassen.

Indien de Viewer uitsluitend leesrechten heeft, vormt het kunnen aanmaken van aanvragen een autorisatieprobleem.

#### Probleem 4 – Onvoldoende specifieke foutmelding

De weergegeven foutpagina is eenvoudig vormgegeven en bevat een begrijpelijke titel.

De melding geeft echter niet expliciet aan dat de actie geweigerd wordt vanwege onvoldoende gebruikersrechten.

Daarnaast wordt de gebruiker verwezen naar IT support, terwijl de weigering van de actie in dit geval het verwachte gedrag van de toegangscontrole is.

Een specifiekere melding over de gebruikersrechten zou duidelijker zijn.

#### Positieve vaststelling – Toegangscontrole bij bewerken

De applicatie verhindert dat een Viewer via de geteste Edit-knoppen toegang krijgt tot het bewerken van aanvragen.

Dit is een positief aspect van de bestaande toegangscontrole.

Het probleem met de zichtbare Edit-knoppen betekent dus niet automatisch dat een Viewer bestaande aanvragen daadwerkelijk kan wijzigen.

#### Overzicht van de testresultaten

| Functionaliteit | Effectief resultaat | Beoordeling |
|---|---|---|
| Aanvragen bekijken | Toegestaan | Correct |
| Edit-knop in aanvragenoverzicht | Zichtbaar | Onvoldoende |
| Bewerken vanuit aanvragenoverzicht | HTTP 403 | Correct geweigerd |
| Edit-knop op detailpagina | Zichtbaar | Onvoldoende |
| Bewerken vanuit detailpagina | HTTP 403 | Correct geweigerd |
| Nieuwe aanvraag aanmaken | Toegestaan | Mogelijk autorisatieprobleem |
| Eigen aangemaakte aanvraag bewerken | HTTP 403 | Geweigerd |
| Feedback bij onvoldoende rechten | Algemene foutmelding | Verbeterpunt |

### 6.6 Bewijsstukken

Voor deze klacht worden de volgende bewijsstukken verzameld:

#### Aanvragenoverzicht als Viewer

![Viewer requests](../screenshots/klachten/K004-01-viewer-requests.png)

#### Zichtbare Edit-knop

![Edit-knop](../screenshots/klachten/K004-02-viewer-edit-button.png)

#### HTTP 403-foutmelding

![HTTP 403](../screenshots/klachten/K004-03-http-403.png)

#### Detailpagina als Viewer

![Viewer detailpagina](../screenshots/klachten/K004-04-viewer-detail.png)

#### Nieuwe aanvraag als Viewer

![Nieuwe aanvraag](../screenshots/klachten/K004-05-viewer-new-request.png)

#### Succesvol aangemaakte aanvraag

![Aangemaakte aanvraag](../screenshots/klachten/K004-06-viewer-created-request.png)

#### Bewerken van eigen aanvraag

![Bewerken geweigerd](../screenshots/klachten/K004-07-viewer-edit-own-request.png)

### 6.7 Reproduceerbaarheid

De oorspronkelijke klacht werd bevestigd tijdens het lokaal testen van de applicatie met een Viewer-account.

De HTTP 403-foutmelding werd vastgesteld in drie verschillende situaties:

- Bij het bewerken vanuit het aanvragenoverzicht.
- Bij het bewerken vanuit de detailpagina.
- Bij het bewerken van een nieuw aangemaakte aanvraag.

Hieruit blijkt dat het probleem met de zichtbare Edit-knop op meerdere plaatsen binnen de applicatie voorkomt.

Daarnaast werd vastgesteld dat een Viewer een nieuwe aanvraag kan aanmaken.

De toegangscontrole via rechtstreekse URL's en andere gebruikersaccounts werd tijdens dit onderzoek nog niet afzonderlijk getest.

### 6.8 Impact op de organisatie

De vastgestelde problemen kunnen verschillende gevolgen hebben voor NovaDesk:

- Gebruikers zijn onzeker over hun toegangsrechten.
- Medewerkers proberen acties uit te voeren waarvoor zij geen toestemming hebben.
- IT support kan onnodige ondersteuningsvragen ontvangen.
- Gebruikers kunnen mogelijk aanvragen registreren waarvoor zij niet bevoegd zijn.
- Ongewenste aanvragen kunnen invloed hebben op de werkvoorraad en rapportering.
- De betrouwbaarheid van het rollen- en rechtenmodel kan afnemen.
- Het principe van minimale toegangsrechten wordt mogelijk onvoldoende toegepast.

Een consistent rollen- en rechtenmodel is belangrijk voor de beveiliging, governance en betrouwbaarheid van de applicatie.

### 6.9 Prioriteit

**Voorgestelde prioriteit: Hoog**

Het zichtbaar zijn van niet-toegestane functionaliteiten vormt voornamelijk een usabilityprobleem en heeft op zichzelf een gemiddelde prioriteit.

Het kunnen aanmaken van aanvragen door een gebruiker met uitsluitend leesrechten is echter een mogelijk autorisatieprobleem met een grotere organisatorische impact.

Om die reden krijgt de klacht als geheel een hoge voorgestelde prioriteit.

De exacte ernst van het autorisatieprobleem hangt af van de formeel vastgelegde rechten van de Viewer-rol.

### 6.10 Verbeteringsvoorstellen

De volgende verbeteringen kunnen overwogen worden:

- De Edit-knop verbergen voor gebruikers zonder bewerkingsrechten.
- De gebruikersinterface aanpassen aan de rol van de ingelogde gebruiker.
- De toegangscontrole voor het aanmaken van aanvragen onderzoeken.
- De New Request-knop verbergen indien de Viewer geen aanvragen mag aanmaken.
- De toegangsrechten ook aan de serverzijde afdwingen.
- Een duidelijk overzicht opstellen van de toegestane acties per gebruikersrol.
- Specifieke foutmeldingen tonen bij onvoldoende toegangsrechten.
- Geweigerde acties registreren in de applicatielogs.
- Automatische tests toevoegen voor de rechten van Admin, Agent en Viewer.
- Het principe van minimale toegangsrechten consequent toepassen.

### 6.11 Gekoppelde GitHub Issue

**GitHub Issue:** [#4 – K-004 – Inconsistent viewer permissions and misleading edit buttons](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4)

### 6.12 Conclusie

Tijdens mijn onderzoek heb ik de oorspronkelijke gebruikersklacht bevestigd.

De Viewer krijgt zowel in het aanvragenoverzicht als op de detailpagina een Edit-knop te zien, hoewel de applicatie het bewerken van aanvragen correct weigert met een HTTP 403-foutmelding.

De gebruikersinterface houdt hierdoor onvoldoende rekening met de rechten van de ingelogde gebruiker.

Daarnaast heb ik vastgesteld dat een Viewer een nieuwe aanvraag kan aanmaken, maar deze vervolgens niet kan bewerken.

Dit wijst op een mogelijke inconsistentie in de toepassing van de gebruikersrechten.

De belangrijkste verbeterpunten zijn het consistent toepassen van het rollen- en rechtenmodel, het aanpassen van de gebruikersinterface aan de gebruikersrol en het voorzien van duidelijkere foutmeldingen.

Verder technisch onderzoek is nodig om de exacte implementatie van de toegangscontrole te beoordelen.

## 7. K-011 – Healthcheck zegt "ok", maar app werkt niet volledig

### 7.1 Oorspronkelijke klacht

IT Support stelt vast dat de healthcheck van de NovaDesk Request Tracker aangeeft dat de applicatie correct werkt, terwijl gebruikers toch technische problemen ervaren.

Het is voor IT Support onvoldoende duidelijk welke onderdelen van de applicatie door de healthcheck gecontroleerd worden.

Hierdoor bestaat er onzekerheid over de betrouwbaarheid van de beschikbare monitoringinformatie.

### 7.2 Type melding

- **Primaire classificatie:** logging en monitoring.
- **Secundaire classificatie:** technische beperking.
- **Betrokken functionaliteit:** healthcheck, applicatielogs, metrics en technische monitoring.
- **Betrokken afdeling:** IT Support.

### 7.3 Onderzochte stappen

Tijdens mijn onderzoek heb ik de volgende stappen uitgevoerd:

1. De NovaDesk Request Tracker lokaal opgestart.
2. De `/health`-endpoint geopend in de browser.
3. De weergegeven JSON-response gecontroleerd.
4. Ingelogd met een Admin-account.
5. Een nieuwe aanvraag proberen aan te maken met een onvolledig ingevuld formulier.
6. De HTTP 500-foutmelding vastgesteld.
7. De `/health`-endpoint opnieuw geopend.
8. De status van de healthcheck na de applicatiefout gecontroleerd.
9. De `/metrics`-endpoint geopend.
10. De beschikbare monitoringmetrics onderzocht.
11. Gecontroleerd welke informatie aanwezig is in de request metrics.
12. De applicatielogs in de Flask-terminal onderzocht.
13. De HTTP-statuscodes, foutmeldingen en tijdstippen met elkaar vergeleken.

### 7.4 Verwacht gedrag

Ik verwacht dat IT Support voldoende technische informatie krijgt om de beschikbaarheid en betrouwbaarheid van de applicatie te beoordelen.

Een eenvoudige healthcheck moet minstens aangeven of de applicatie bereikbaar is.

Voor een uitgebreidere monitoringoplossing verwacht ik daarnaast:

- Controle van essentiële technische afhankelijkheden, zoals de database.
- Inzicht in succesvolle en mislukte HTTP-verzoeken.
- Registratie van technische applicatiefouten.
- Inzicht in de responstijden van de applicatie.
- Duidelijke documentatie over wat de healthcheck wel en niet controleert.
- Mogelijkheid om technische problemen tijdig te detecteren.
- Waarschuwingen wanneer belangrijke onderdelen van de applicatie niet beschikbaar zijn.

Een succesvolle healthcheck mag niet verkeerd geïnterpreteerd worden als een garantie dat alle bedrijfsfunctionaliteiten correct werken.

### 7.5 Effectief gedrag

Tijdens mijn onderzoek heb ik verschillende beperkingen en positieve aspecten vastgesteld.

#### Probleem 1 – Beperkte informatie in de healthcheck

Bij het openen van de volgende URL:

`http://127.0.0.1:5001/health`

krijg ik onderstaande JSON-response:

```json
{
  "app": "NovaDesk Request Tracker",
  "status": "ok"
}
```

De healthcheck is bereikbaar en geeft aan dat de applicatie actief is.

De response bevat echter geen aanvullende informatie over de toestand van de database, afzonderlijke applicatiefunctionaliteiten of recent opgetreden fouten.

Op basis van deze response alleen kan IT Support niet beoordelen of alle onderdelen van de applicatie correct functioneren.

#### Probleem 2 – Healthcheck blijft succesvol antwoorden na een applicatiefout

Om de werking van de healthcheck verder te onderzoeken, heb ik geprobeerd een nieuwe aanvraag aan te maken met een onvolledig ingevuld formulier.

Hierbij verscheen een HTTP 500-foutmelding.

De applicatie kon de aanvraag niet succesvol verwerken.

Na deze fout heb ik de healthcheck opnieuw geopend.

De healthcheck gaf opnieuw de volgende status terug:

```json
{
  "app": "NovaDesk Request Tracker",
  "status": "ok"
}
```

Hieruit blijkt dat de healthcheck succesvol blijft antwoorden nadat een fout binnen een andere applicatiefunctionaliteit is opgetreden.

De healthcheck is bruikbaar als eenvoudige bereikbaarheidscontrole, maar biedt geen garantie dat alle bedrijfsfunctionaliteiten correct werken.

#### Probleem 3 – Beperkte informatie in de monitoringmetrics

Tijdens mijn onderzoek heb ik ook de volgende endpoint geopend:

`http://127.0.0.1:5001/metrics`

De applicatie beschikt over een Prometheus-compatibele metric genaamd `novadesk_requests_total`.

Deze metric registreert het aantal HTTP-verzoeken op basis van de HTTP-methode en het opgevraagde URL-pad.

Een selectie van de waargenomen resultaten:

```text
# HELP novadesk_requests_total Total HTTP requests observed by the simple metrics endpoint
# TYPE novadesk_requests_total counter

novadesk_requests_total{method="GET",path="/dashboard"} 6.0
novadesk_requests_total{method="GET",path="/requests"} 6.0
novadesk_requests_total{method="GET",path="/health"} 4.0
novadesk_requests_total{method="POST",path="/requests/new"} 2.0
novadesk_requests_total{method="GET",path="/requests/27/edit"} 4.0
novadesk_requests_total{method="GET",path="/metrics"} 2.0
```

De metric registreert verschillende HTTP-verzoeken, maar bevat geen informatie over de HTTP-statuscode van deze verzoeken.

Hierdoor kan IT Support op basis van deze metric niet bepalen of een verzoek succesvol verwerkt werd of resulteerde in een HTTP 403- of HTTP 500-foutmelding.

Ook responstijden en databasebeschikbaarheid zijn niet zichtbaar in de onderzochte request metric.

| Monitoringinformatie | Aanwezig in onderzochte request metric |
|---|---|
| Aantal HTTP-verzoeken | Ja |
| HTTP-methode | Ja |
| URL-pad | Ja |
| HTTP-statuscode | Nee |
| Aantal mislukte verzoeken | Nee |
| Foutpercentage | Nee |
| Responstijd | Nee |
| Databasebeschikbaarheid | Nee |

De bestaande metrics bieden inzicht in het gebruik van de applicatie, maar slechts beperkt inzicht in de betrouwbaarheid ervan.

#### Probleem 4 – Verschil tussen healthcheck, metrics en applicatielogs

Tijdens mijn onderzoek heb ik de applicatielogs in de Flask-terminal van Visual Studio Code gecontroleerd.

Op 14 december 2026 heb ik bewust een onvolledig aanvraagformulier ingediend.

De volgende foutmeldingen werden geregistreerd:

```text
ERROR app Failed to create request: invalid category=
ERROR app Exception on /requests/new [POST]
ValueError: invalid category
```

Uit de Python traceback blijkt dat de fout ontstaat in de functie `create_support_request` in het bestand `app/services.py`, op regel 65.

De applicatie registreerde vervolgens een HTTP 500-statuscode:

```text
[14/Dec/2026 15:44:49] "POST /requests/new HTTP/1.1" 500 -
```

Na deze fout heb ik de healthcheck opnieuw gecontroleerd.

De volgende logregels werden geregistreerd:

```text
[14/Dec/2026 15:46:12] "GET /health HTTP/1.1" 200 -
[14/Dec/2026 15:46:14] "GET /health HTTP/1.1" 200 -
```

Later werd opnieuw een onvolledig aanvraagformulier ingediend, waarbij dezelfde fout optrad:

```text
[14/Dec/2026 15:55:37] "POST /requests/new HTTP/1.1" 500 -
```

De applicatielogs registreren de technische fout correct, terwijl de healthcheck succesvol blijft antwoorden.

De onderzochte request metric maakt bovendien geen onderscheid tussen succesvolle en mislukte HTTP-verzoeken.

Hierdoor moet IT Support verschillende informatiebronnen raadplegen om een vollediger beeld te krijgen van de werking van de applicatie.

#### Positieve vaststelling 1 – Werkende healthcheck

De applicatie beschikt reeds over een bereikbare healthcheck die een JSON-response teruggeeft.

Deze functionaliteit vormt een bruikbaar uitgangspunt voor eenvoudige beschikbaarheidsmonitoring.

#### Positieve vaststelling 2 – Werkende metrics

De applicatie beschikt over een Prometheus-compatibele monitoringendpoint.

Hierdoor is er reeds een technische basis aanwezig voor het verzamelen en opvolgen van applicatiemetrics.

#### Positieve vaststelling 3 – Informatieve applicatielogs

De applicatielogs bevatten verschillende soorten nuttige technische informatie:

- Datum en tijdstip.
- IP-adres.
- HTTP-methode.
- URL-pad.
- HTTP-statuscode.
- Informatieve meldingen (`INFO`).
- Waarschuwingen (`WARNING`).
- Technische foutmeldingen (`ERROR`).
- Gebruikersidentificatie bij bepaalde acties.
- Python tracebacks.

De bestaande logging biedt IT Support voldoende informatie om de onderzochte HTTP 500-fout technisch te analyseren.

#### Overzicht van de testresultaten

| Onderzochte functionaliteit | Effectief resultaat | Beoordeling |
|---|---|---|
| Healthcheck openen | HTTP 200 en status `ok` | Werkt |
| Onvolledig aanvraagformulier indienen | HTTP 500 | Applicatiefout |
| Healthcheck na applicatiefout | HTTP 200 en status `ok` | Beperkte monitoring |
| Metrics openen | Monitoringgegevens beschikbaar | Werkt |
| HTTP-verzoeken registreren | Methode, pad en aantal zichtbaar | Werkt |
| HTTP-statuscodes in request metric | Niet aanwezig | Verbeterpunt |
| Responstijden in request metric | Niet aanwezig | Verbeterpunt |
| Applicatielogs raadplegen | Technische informatie beschikbaar | Werkt |
| HTTP 500-fouten registreren | Foutmelding en traceback aanwezig | Werkt |
| Databasebeschikbaarheid controleren | Niet afzonderlijk getest | Verder onderzoek nodig |
| Broncode van de healthcheck controleren | Niet bevestigd | Verder onderzoek nodig |
| Healthcheck bij gestopte server | Niet getest | Verder onderzoek mogelijk |

### 7.6 Bewijsstukken

Voor deze klacht worden de volgende bewijsstukken gebruikt.

#### Normale werking van de healthcheck

![Healthcheck](../screenshots/klachten/K011-01-healthcheck.png)

De healthcheck geeft een JSON-response terug met de status `ok`.

#### HTTP 500-fout binnen de applicatie

![Applicatiefout](../screenshots/klachten/K011-02-application-error.png)

Bij het indienen van een onvolledig aanvraagformulier verschijnt een technische foutmelding.

#### Healthcheck na de applicatiefout

![Healthcheck na applicatiefout](../screenshots/klachten/K011-03-health-after-error.png)

De healthcheck blijft succesvol antwoorden nadat een applicatiefout is opgetreden.

#### Monitoringmetrics

![Prometheus-metrics](../screenshots/klachten/K011-05-metrics.png)

De metrics tonen het aantal HTTP-verzoeken per HTTP-methode en URL-pad.

#### Applicatielogs

![Applicatielogs](../screenshots/klachten/K011-06-terminal-logs.png)

De applicatielogs bevatten de HTTP 500-fout, de technische oorzaak en de daaropvolgende succesvolle HTTP-verzoeken naar de healthcheck.

### 7.7 Reproduceerbaarheid

De oorspronkelijke klacht werd ondersteund door de uitgevoerde tests in de lokale ontwikkelomgeving.

De HTTP 500-fout bij het indienen van een onvolledig aanvraagformulier kon meerdere keren gereproduceerd worden.

Na de eerste geregistreerde HTTP 500-fout werd de healthcheck tweemaal succesvol opgevraagd.

De combinatie van een applicatiefout en een succesvolle healthcheck werd daarmee vastgesteld.

De beperkte informatie in de request metric werd eveneens vastgesteld tijdens het onderzoek van de `/metrics`-endpoint.

Een volledige serveruitval of database-uitval werd niet afzonderlijk gesimuleerd.

Ook de broncode van de healthcheck werd tijdens dit onderzoek nog niet afzonderlijk bevestigd.

Hierdoor kan ik geen definitieve uitspraak doen over alle mogelijke storingsscenario's.

### 7.8 Impact op de organisatie

De vastgestelde beperkingen kunnen verschillende gevolgen hebben voor NovaDesk:

- IT Support kan een onvolledig beeld krijgen van de technische toestand van de applicatie.
- Een succesvolle healthcheck kan verkeerd geïnterpreteerd worden als een volledig correct werkende applicatie.
- Technische problemen worden mogelijk pas ontdekt nadat gebruikers een klacht indienen.
- IT Support moet verschillende informatiebronnen raadplegen om fouten te onderzoeken.
- Het bepalen van foutpercentages is niet mogelijk op basis van de onderzochte request metric alleen.
- Problemen met responstijden zijn moeilijker systematisch op te volgen.
- Het ontbreken van voldoende monitoringinformatie kan de tijd voor incidentanalyse verhogen.
- Technische problemen kunnen de productiviteit van medewerkers beïnvloeden.
- De betrouwbaarheid van de operationele rapportering kan afnemen.

Een betrouwbare monitoringoplossing is belangrijk voor de continuïteit van de dienstverlening en het tijdig detecteren van technische problemen.

### 7.9 Prioriteit

**Voorgestelde prioriteit: Gemiddeld (Medium)**

De applicatie beschikt reeds over een werkende healthcheck, monitoringmetrics en informatieve applicatielogs.

De vastgestelde beperking verhindert niet rechtstreeks dat gebruikers de applicatie gebruiken.

De beschikbare monitoringinformatie is echter onvoldoende om zelfstandig een volledig beeld te krijgen van de technische betrouwbaarheid van de applicatie.

Hierdoor kunnen technische problemen mogelijk minder snel gedetecteerd en onderzocht worden.

Om die reden krijgt deze klacht een gemiddelde prioriteit.

De prioriteit kan verhoogd worden wanneer blijkt dat kritieke storingen in een productieomgeving niet tijdig gedetecteerd worden.

### 7.10 Verbeteringsvoorstellen

De volgende verbeteringen kunnen overwogen worden.

#### Healthcheck

- Documenteren welke technische onderdelen door de healthcheck gecontroleerd worden.
- Onderzoeken of de databaseverbinding gecontroleerd wordt.
- Indien nodig een aanvullende controle van de databasebeschikbaarheid implementeren.
- Een onderscheid maken tussen liveness en readiness.
- Een geschikte HTTP-statuscode teruggeven wanneer essentiële afhankelijkheden niet beschikbaar zijn.

#### Metrics

- HTTP-statuscodes toevoegen aan de request metrics.
- Het aantal mislukte HTTP-verzoeken registreren.
- Foutpercentages opvolgen.
- Responstijden meten.
- URL-paden groeperen per route in plaats van per individueel aanvraagnummer.
- De metrics integreren met een monitoringdashboard, bijvoorbeeld Prometheus en Grafana.

#### Logging

- Een consistente structuur voor applicatielogs gebruiken.
- Logniveaus consequent toepassen.
- Technische fouten centraal verzamelen.
- Loggegevens correleren met HTTP-verzoeken.
- Vermijden dat onnodige gevoelige informatie in logs terechtkomt.
- Een duidelijke procedure voorzien voor het raadplegen van applicatielogs.

#### Alerting

- Een waarschuwing voorzien wanneer de healthcheck gedurende een bepaalde periode onbereikbaar is.
- Een waarschuwing voorzien wanneer het aantal HTTP 500-fouten boven een bepaalde drempelwaarde stijgt.
- Waarschuwingen voorzien bij langdurige problemen met essentiële technische afhankelijkheden.
- IT Support informeren wanneer een technisch probleem verdere opvolging vereist.

Een mogelijke alertregel is het versturen van een waarschuwing wanneer de healthcheck gedurende één minuut onbereikbaar blijft.

Deze verbeteringen zijn voorstellen en werden tijdens dit klachtenonderzoek niet geïmplementeerd.

### 7.11 Gekoppelde GitHub Issue

**GitHub Issue:** [#5 – K-011 – Healthcheck and monitoring provide insufficient insight into application failures](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5)

### 7.12 Conclusie

Tijdens mijn onderzoek heb ik vastgesteld dat de NovaDesk Request Tracker beschikt over een werkende healthcheck, Prometheus-compatibele metrics en informatieve applicatielogs.

De oorspronkelijke gebruikersklacht wordt ondersteund door de uitgevoerde tests.

De healthcheck blijft de status `ok` teruggeven nadat een HTTP 500-fout binnen de applicatie is opgetreden.

Daarnaast registreert de onderzochte request metric het aantal HTTP-verzoeken, maar bevat deze geen informatie over de HTTP-statuscodes of responstijden.

De applicatielogs bieden meer gedetailleerde informatie en maken het mogelijk om de technische oorzaak van de onderzochte fout te achterhalen.

De bestaande monitoring biedt dus een bruikbare technische basis, maar geeft onvoldoende inzicht in de correcte werking van alle applicatiefunctionaliteiten.

De belangrijkste verbeterpunten zijn het verduidelijken van de functie van de healthcheck, het uitbreiden van de monitoringmetrics en het voorzien van geschikte alerting.

Verder onderzoek naar de broncode en het gedrag bij volledige server- of database-uitval is aanbevolen.

Door deze verbeteringen kan IT Support technische problemen sneller detecteren, analyseren en opvolgen.

8. Overzicht van onderzoeksresultaten

## 8. Overzicht van onderzoeksresultaten

Onderstaande tabel geeft een samenvatting van de vijf onderzochte gebruikersklachten, hun classificatie, prioriteit en gekoppelde GitHub Issue.

| Klacht | Onderwerp | Type melding | Prioriteit | Onderzoeksresultaat | GitHub Issue |
|---|---|---|---|---|---|
| K-003 | Zoekfunctie | Functionele bug | Hoog | Bevestigd | [#1](https://github.com/veronikabiegel/novadesk-request-tracker/issues/1) |
| K-006 | Statuswijziging | Functionele bug | Hoog | Bevestigd | [#2](https://github.com/veronikabiegel/novadesk-request-tracker/issues/2) |
| K-002 | Bevestigingsmelding | Usability | Gemiddeld | Bevestigd | [#3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) |
| K-004 | Viewerrechten | Rechten en governance | Hoog | Bevestigd | [#4](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4) |
| K-011 | Healthcheck | Logging en monitoring | Gemiddeld | Ondersteund door tests | [#5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5) |

Alle vijf gebruikersklachten werden onderzocht, gedocumenteerd en geregistreerd als afzonderlijke GitHub Issues.

De vastgestelde problemen werden nog niet opgelost. De GitHub Issues dienen voor verdere technische opvolging en projectmanagement.

## 9. Conclusie

Tijdens dit onderzoek werden vijf gebruikersklachten van de NovaDesk Request Tracker onderzocht, gereproduceerd en gedocumenteerd.

De klachten hebben betrekking op verschillende aspecten van de applicatie:

- Functionele correctheid.
- Gebruiksvriendelijkheid.
- Rollen, rechten en governance.
- Logging en monitoring.
- Technische betrouwbaarheid.

### 9.1 Belangrijkste bevindingen

Uit het onderzoek blijkt dat de applicatie bruikbaar is, maar verschillende functionele en technische beperkingen bevat.

De belangrijkste bevindingen zijn:

- De zoekfunctie geeft onvolledige resultaten en vertoont problemen bij het wissen van zoektermen.
- De status Resolved wordt niet correct opgeslagen.
- Na het succesvol aanmaken van een aanvraag ontbreekt een duidelijke bevestigingsmelding.
- Onvolledige aanvraagformulieren kunnen een HTTP 500-fout veroorzaken.
- Gebruikers met de Viewer-rol krijgen bewerkingsknoppen te zien, hoewel zij geen bewerkingsrechten hebben.
- Gebruikers met de Viewer-rol kunnen nieuwe aanvragen aanmaken, wat vragen oproept over de consistentie van de toegangsrechten.
- De healthcheck blijft een succesvolle status teruggeven nadat een technische applicatiefout is opgetreden.
- De onderzochte request metric biedt onvoldoende informatie om specifieke HTTP-fouten en responstijden op te volgen.

### 9.2 Impact op de organisatie

De vastgestelde problemen kunnen gevolgen hebben voor verschillende medewerkers binnen NovaDesk.

Functionele problemen kunnen leiden tot vertragingen, onjuiste informatie en bijkomende administratieve werkzaamheden.

Usabilityproblemen kunnen onzekerheid veroorzaken bij gebruikers en leiden tot bijkomende ondersteuningsvragen.

Onduidelijke toegangsrechten kunnen het vertrouwen in de applicatie verminderen en vormen een aandachtspunt voor governance.

Beperkte monitoring bemoeilijkt het tijdig detecteren en analyseren van technische incidenten door IT Support.

### 9.3 Aanbevelingen

Op basis van het onderzoek worden volgende verbeteringen aanbevolen:

- De zoekfunctionaliteit verbeteren.
- De verwerking van statuswijzigingen corrigeren.
- Duidelijke bevestigingsmeldingen toevoegen.
- Formuliervalidatie en foutmeldingen verbeteren.
- De rechten van gebruikersrollen verduidelijken en consistent toepassen.
- De healthcheck uitbreiden met relevante technische controles.
- De beschikbare metrics uitbreiden.
- Logging en monitoring verder documenteren.
- Technische incidenten opvolgen via GitHub Issues.

### 9.4 Verdere opvolging

De vijf onderzochte klachten werden geregistreerd als afzonderlijke GitHub Issues.

De vastgestelde problemen werden tijdens deze onderzoeksfase niet opgelost. De onderzoeksresultaten, bewijsstukken en aanbevelingen vormen de basis voor verdere technische opvolging.

De voortgang wordt centraal bijgehouden via het GitHub Project Board.

## 10. Bronnen

Voor dit onderzoek werden volgende bronnen gebruikt:

### 10.1 Projectdocumentatie

- 01. Projectbrief.pdf
- 02. Klachtenbundel.pdf
- 03. Beoordelingsrubric.pdf

### 10.2 Applicatie

- NovaDesk Request Tracker.
- Oorspronkelijke broncode van de applicatie.
- Lokale Flask-omgeving.
- SQLite-database met demonstratiegegevens.

### 10.3 Eigen onderzoek

- Functionele tests van de applicatie.
- Tests met verschillende gebruikersrollen.
- Browser Developer Tools.
- Flask-terminal en applicatielogs.
- Healthcheck-endpoint `/health`.
- Metrics-endpoint `/metrics`.
- Screenshots van de uitgevoerde tests.

### 10.4 GitHub

- [GitHub Repository](https://github.com/veronikabiegel/novadesk-request-tracker)
- [GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues)
- [GitHub Labels](https://github.com/veronikabiegel/novadesk-request-tracker/labels)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)

## 11. Projectmanagement en opvolging

### 11.1 Doelstelling

De werkzaamheden binnen het NovaDesk Request Tracker-project worden opgevolgd via GitHub Issues en een centraal GitHub Project Board.

Hierdoor kunnen gebruikersklachten, technische werkzaamheden, documentatie en prioriteiten op een gestructureerde manier worden beheerd.

### 11.2 GitHub Issues

In totaal werden acht GitHub Issues aangemaakt.

| Issue | Onderwerp | Categorie | Prioriteit |
|---|---|---|---|
| [#1](https://github.com/veronikabiegel/novadesk-request-tracker/issues/1) | K-003 – Zoekfunctie | Functionele bug | Hoog |
| [#2](https://github.com/veronikabiegel/novadesk-request-tracker/issues/2) | K-006 – Statuswijziging | Functionele bug | Hoog |
| [#3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) | K-002 – Bevestigingsmelding | Usability | Gemiddeld |
| [#4](https://github.com/veronikabiegel/novadesk-request-tracker/issues/4) | K-004 – Viewerrechten | Governance | Hoog |
| [#5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5) | K-011 – Healthcheck | Logging en monitoring | Gemiddeld |
| [#6](https://github.com/veronikabiegel/novadesk-request-tracker/issues/6) | Documentation and onboarding | Documentatie | Gemiddeld |
| [#7](https://github.com/veronikabiegel/novadesk-request-tracker/issues/7) | Docker containerization and setup | Docker | Hoog |
| [#8](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8) | CI/CD, logging and monitoring | Technische verbetering | Hoog |

### 11.3 GitHub Labels

GitHub Labels worden gebruikt om Issues te classificeren volgens onderwerp, type melding en prioriteit.

Hierdoor kunnen werkzaamheden gemakkelijker gefilterd en opgevolgd worden.

![GitHub Labels](../screenshots/github/01-issue-labels.png)

### 11.4 Overzicht GitHub Issues

Onderstaande screenshot toont het overzicht van de geregistreerde GitHub Issues.

![GitHub Issues](../screenshots/github/02-complaint-issues.png)

### 11.5 GitHub Project Board

Het Project Board biedt een centraal overzicht van de werkzaamheden en hun voortgang.

Het Project Board is beschikbaar via:

[Open GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)

### 11.6 Projectworkflow

Het Project Board bestaat uit vijf statuskolommen.

| Status | Betekenis |
|---|---|
| Backlog | Geregistreerde werkzaamheden die nog niet gestart zijn. |
| Te onderzoeken | Werkzaamheden die geselecteerd zijn voor onderzoek. |
| In onderzoek | Werkzaamheden die momenteel uitgevoerd worden. |
| Gedocumenteerd | Onderzochte werkzaamheden waarvan de resultaten gedocumenteerd zijn. |
| Afgewerkt | Werkzaamheden die volledig uitgevoerd en gecontroleerd zijn. |

### 11.7 Bewijsstukken Project Board

#### Project Board-overzicht

![GitHub Project Board](../screenshots/github/11-project-board.png)

#### Configuratie van projectstatussen

![Project status settings](../screenshots/github/12-project-status-settings.png)

#### GitHub Issue gekoppeld aan Project Board

![Linked GitHub Issue](../screenshots/github/13-project-linked-issue.png)

#### Project Board gekoppeld aan repository

![Repository project link](../screenshots/github/14-project-repository-link.png)

### 11.8 Conclusie projectmanagement

Door gebruik te maken van GitHub Issues, labels, prioriteiten en een Project Board worden de werkzaamheden op een gestructureerde en transparante manier opgevolgd.

De koppeling tussen gebruikersklachten, onderzoeksresultaten, bewijsstukken en GitHub Issues zorgt voor traceerbaarheid.

Het Project Board wordt gedurende de verdere uitvoering van het project bijgewerkt.

