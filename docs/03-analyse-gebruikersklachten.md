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

**Voorgestelde titel:** K-003 – Search functionality returns incomplete results and fails to reset request list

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

**Voorgestelde titel:** K-006 – Resolved status is not saved and update feedback is unclear

**GitHub Issue:** Nog aan te maken.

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

**Voorgestelde titel:** K-002 – Missing confirmation message after creating a request

**GitHub Issue:** Nog aan te maken.

**Mogelijke aanvullende GitHub Issue:** Incomplete request form results in HTTP 500 instead of validation feedback.

### 5.12 Conclusie

Tijdens mijn onderzoek heb ik de oorspronkelijke gebruikersklacht bevestigd.

Nieuwe aanvragen worden bij geldige invoer correct aangemaakt, maar de applicatie toont geen expliciete bevestigingsmelding. De gebruiker wordt rechtstreeks doorgestuurd naar het aanvragenoverzicht en moet zelf controleren of de registratie succesvol was.

Daarnaast heb ik vastgesteld dat onvolledige formulierinvoer resulteert in een algemene technische HTTP 500-fout, zonder specifieke informatie over de ontbrekende gegevens.

Hoewel de applicatie bepaalde ongeldige invoer correct weigert, is de communicatie naar de gebruiker onvoldoende.

Positief is dat invoer die uitsluitend uit spaties bestaat als leeg beschouwd wordt en dat de algemene foutpagina een eenvoudige vormgeving heeft.

De belangrijkste verbeterpunten zijn het voorzien van duidelijke bevestigingsmeldingen, gebruiksvriendelijke formuliervalidatie en een betere afhandeling van verwachte invoerfouten.