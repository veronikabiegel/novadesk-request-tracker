# User manual – NovaDesk Request Tracker

## 1. Waarvoor dient NovaDesk?

NovaDesk Request Tracker helpt medewerkers om vragen en problemen van klanten op één plaats bij te houden. Je kunt aanvragen bekijken, nieuwe aanvragen registreren en hun voortgang opvolgen. Afhankelijk van je gebruikersrol kun je ook wijzigingen aanbrengen.

De knoppen en schermen van de applicatie zijn in het Engels. In deze handleiding worden de Engelse namen gebruikt, met een Nederlandse uitleg.

## 2. Aanmelden

1. Open je webbrowser.
2. Open het adres van NovaDesk dat je van IT Support hebt ontvangen. In de lokale demo-omgeving is dit [http://127.0.0.1:5001](http://127.0.0.1:5001).
3. Vul bij **Email** je e-mailadres in.
4. Vul bij **Password** je wachtwoord in.
5. Klik op **Login**.

Na een geslaagde aanmelding verschijnt het dashboard.

![Aanmeldscherm van NovaDesk](../screenshots/user-manual/01-login.png)

Krijg je de melding **Login failed. Check your credentials.**? Controleer je e-mailadres en wachtwoord. Lukt aanmelden nog steeds niet, vraag dan IT Support om na te kijken of je account actief is. Deel je wachtwoord nooit.

## 3. Gebruikersrollen

Iedere medewerker heeft een rol. Deze bepaalt welke handelingen je mag uitvoeren.

| Rol | Wat kun je doen? |
|---|---|
| Admin | Aanvragen bekijken, aanmaken en wijzigen; ook het gebruikersoverzicht bekijken. |
| Agent | Aanvragen bekijken, aanmaken en wijzigen. |
| Viewer | Aanvragen bekijken. Het bewerken van bestaande aanvragen is niet toegestaan. |

In de huidige demo zijn ook voor viewers de knop **Edit** en de functie **New request** zichtbaar. Een viewer kan in deze versie zelfs een aanvraag aanmaken, maar kan een bestaande aanvraag niet bewerken. Gebruik alleen de handelingen die bij je toegewezen verantwoordelijkheden passen. Meld onduidelijke rechten aan IT Support.

## 4. Dashboard bekijken

Klik bovenaan op **Dashboard**.

![Dashboard met aanvragenoverzicht](../screenshots/user-manual/02-dashboard.png)

| Onderdeel | Betekenis |
|---|---|
| Total requests | Alle geregistreerde aanvragen. |
| Open requests | Aanvragen met status new of in_progress. |
| Urgent requests | Aanvragen met prioriteit urgent. |
| Requests per status | Aantal aanvragen per status. |
| Recent requests | De meest recent geregistreerde aanvragen. |

**Let op:** aanvragen met status waiting worden in de huidige versie niet meegeteld bij Open requests. Bekijk daarom ook het overzicht per status.

## 5. Aanvragen bekijken

1. Klik bovenaan op **Requests**.
2. Je ziet een lijst met geregistreerde aanvragen.
3. Zoek de gewenste aanvraag.
4. Klik op **View** om de details te openen.

![Lijst met klantaanvragen](../screenshots/user-manual/03-requests-list.png)

In de lijst vind je:

| Kolom | Betekenis |
|---|---|
| ID | Uniek nummer van de aanvraag. |
| Title | Korte omschrijving. |
| Customer | Naam van de klant. |
| Category | Onderwerp of soort aanvraag. |
| Priority | Dringendheid. |
| Status | Huidige voortgang. |
| Assigned to | Medewerker die de aanvraag behandelt, of Unassigned wanneer niemand toegewezen is. |
| Actions | Mogelijke acties, zoals View en Edit. |

## 6. Detailpagina

Na het openen van een aanvraag zie je de titel, beschrijving, klantgegevens, categorie, prioriteit, status en toegewezen medewerker.

![Details van een bestaande aanvraag](../screenshots/user-manual/04-request-detail.png)

Onder **Comments** staan opmerkingen die bij de aanvraag werden toegevoegd. Onder **Audit log** staan geregistreerde gebeurtenissen, zoals het aanmaken of bijwerken van een aanvraag. Dit overzicht toont niet altijd welke wijziging precies werd uitgevoerd.

Klik bovenaan op **Requests** om terug te keren naar de volledige lijst.

## 7. Nieuwe aanvraag aanmaken

1. Klik op **New request**.
2. Vul de gegevens van de klant en de aanvraag in.
3. Kies een categorie en prioriteit.
4. Wijs indien mogelijk een medewerker toe.
5. Controleer alle ingevulde gegevens.
6. Klik één keer op **Save request**.

![Formulier voor een nieuwe aanvraag](../screenshots/user-manual/05-new-request.png)

| Veld | Wat vul je in? |
|---|---|
| Title | Een korte, duidelijke titel. |
| Description | Een beschrijving van de vraag of het probleem. |
| Customer name | De naam van de klant. |
| Customer email | Het juiste e-mailadres van de klant. |
| Category | Billing (facturatie), Technical (technisch), General (algemeen) of Sales (verkoop). |
| Priority | De dringendheid van de aanvraag. |
| Assigned to | De verantwoordelijke medewerker, indien bekend. |

Gebruik bijvoorbeeld als titel "Vraag over factuuradres". Vul alle relevante gegevens in, zeker de titel en categorie. De huidige applicatie geeft niet altijd duidelijk aan welke informatie ontbreekt.

Na het opslaan ga je terug naar **Requests**. De huidige versie toont geen aparte succesmelding. Controleer daarom of de nieuwe aanvraag in de lijst staat voordat je nogmaals een aanvraag aanmaakt.

## 8. Zoeken naar aanvragen

1. Open **Requests**.
2. Vul in het veld **Search requests...** een herkenbaar woord uit de titel in.
3. Klik op **Search**.
4. Klik op **View** bij het gewenste zoekresultaat.

![Zoeken naar een aanvraag](../screenshots/user-manual/06-search.png)

De zoekfunctie is beperkt. Zoeken op andere gegevens uit de tabel, zoals klantnaam, categorie of toegewezen medewerker, werkt niet betrouwbaar. Gebruik bij voorkeur de exacte schrijfwijze van een woord uit de titel.

Zie je **No requests found.**?

- Controleer de spelling en hoofdletters.
- Probeer een ander woord uit de titel.
- Klik op **Requests** in het menu om terug te keren naar de volledige lijst.

Alleen het zoekveld leegmaken en opnieuw op Search klikken kan in deze versie opnieuw een lege lijst geven.

## 9. Statussen en prioriteiten begrijpen

### Status

De status geeft aan in welke fase een aanvraag zich bevindt.

| Status | Betekenis |
|---|---|
| new | Nieuw; de aanvraag moet nog behandeld worden. |
| in_progress | Een medewerker werkt aan de aanvraag. |
| waiting | De behandeling wacht op informatie of een andere actie. |
| resolved | Het probleem is opgelost of de vraag is beantwoord. |
| closed | De aanvraag is afgesloten. |

### Prioriteit

De prioriteit geeft aan hoe dringend een aanvraag is.

| Prioriteit | Betekenis |
|---|---|
| low | Laag; kan later worden opgevolgd. |
| medium | Normaal; reguliere opvolging. |
| high | Hoog; krijgt voorrang. |
| urgent | Dringend; vraagt snelle aandacht. |

De tabellen beschrijven de gebruikelijke betekenis van de statussen en prioriteiten, niet formeel vastgelegde reactietermijnen.

## 10. Een aanvraag wijzigen

Alleen bevoegde medewerkers met de rol admin of agent mogen bestaande aanvragen aanpassen.

1. Open **Requests**.
2. Klik op **Edit** naast de gewenste aanvraag, of op **Edit request** in de detailpagina.
3. Pas indien nodig **Status**, **Priority** of **Assigned to** aan.
4. Voeg bij **Comment** een korte toelichting toe als dat nuttig is.
5. Klik op **Save changes**.
6. Controleer op de detailpagina of de gewenste wijziging zichtbaar is.

![Een bestaande aanvraag wijzigen](../screenshots/user-manual/07-edit-request.png)

Er is een gekend probleem waarbij wijzigen naar resolved niet altijd wordt opgeslagen. Krijg je geen bevestiging of blijft de vorige status zichtbaar, meld dan het aanvraagnummer aan IT Support. Kies geen onjuiste status alleen om het probleem te omzeilen.

## 11. Wat doe je bij een foutmelding?

| Situatie | Wat kun je doen? |
|---|---|
| Login failed | Controleer je aanmeldgegevens of vraag IT Support om hulp. |
| No requests found | Zoek met een woord uit de titel of klik opnieuw op Requests. |
| 403 — Action not allowed | Je hebt mogelijk onvoldoende rechten. Vraag je verantwoordelijke om de actie uit te voeren. |
| 500 — Something went wrong | Controleer eerst of de aanvraag al is aangemaakt. Controleer bij een nieuw formulier de titel en categorie; meld een aanhoudende fout. |
| Pagina laadt traag | Wacht tot de pagina geladen is. Klik niet herhaaldelijk op Save. |
| Status is niet gewijzigd | Controleer de detailpagina en meld het aanvraagnummer. |
| Applicatie niet bereikbaar | Controleer het ontvangen webadres en meld het probleem aan IT Support. |

![Voorbeeld van een foutmelding](../screenshots/monitoring/07-application-error.png)

## 12. Hulp vragen

Neem contact op met de verantwoordelijke medewerker, teamlead of IT Support via het gebruikelijke interne ondersteuningskanaal. Voor deze onderwijsdemo is geen afzonderlijk helpdeskadres vastgelegd.

Vermeld bij een melding:

- Wat je probeerde te doen.
- Wat je verwachtte.
- Wat er werkelijk gebeurde.
- Het aanvraagnummer, indien bekend.
- Het tijdstip van het probleem en de zichtbare foutmelding.
- Een screenshot indien dit helpt, zonder wachtwoorden of gevoelige klantgegevens.

Voor technische medewerkers zijn de [gekende problemen](https://github.com/veronikabiegel/novadesk-request-tracker/issues) ook geregistreerd in het project.

## 13. Afmelden

Klik bovenaan op **Logout** wanneer je klaar bent. Zeker op een gedeelde computer is het belangrijk om je sessie af te sluiten.

---

Deze handleiding is bedoeld voor eindgebruikers van de huidige NovaDesk-demo. Ze is opgesteld met AI-ondersteuning voor structuur en eenvoudige formulering op basis van de oorspronkelijke applicatie en de eerder uitgevoerde gebruikerscontroles.
