# 07 – AI-gebruik en reflectie

## 1. Waarvoor heb ik AI gebruikt?

Tijdens de individuele projectopdracht IT Landscape heb ik ChatGPT gebruikt als hulpmiddel bij het onderzoeken en documenteren van NovaDesk Request Tracker.

Ik gebruikte AI onder andere voor:

- Het opdelen van de projectopdracht in concrete werkstappen.
- Het voorstellen van testscenario's voor de gebruikersklachten.
- Het begrijpen van technische foutmeldingen en terminaloutput.
- Het structureren en duidelijker formuleren van mijn testobservaties en GitHub Issues.
- Het geven van voorbeeldcommando's en configuratievoorstellen voor Docker en CI/CD.
- Het helpen interpreteren van applicatielogs, healthchecks en metrics.
- Het formuleren van een mogelijk alertingvoorstel.
- Het opstellen, verbeteren en herstellen van Markdown-documentatie voor developers en eindgebruikers.

De ondersteuning bij documentatie ging verder dan taalcorrectie: ChatGPT maakte ook volledige conceptbestanden op basis van de aangeleverde projectinformatie en resultaten. Deze concepten zijn geen vervanging voor het eigen onderzoek. De verantwoordelijkheid voor het controleren en in eigen woorden verwerken van de inhoud blijft bij mij.

## 2. Welke input heb ik gegeven?

De AI-ondersteuning was gebaseerd op informatie uit de eigen projectomgeving:

| Input | Doel |
|---|---|
| Projectbrief, klachtenbundel en beoordelingsrubric | De verwachte onderdelen en criteria begrijpen |
| Oorspronkelijke NovaDesk-broncode | Technische werking en configuratie onderzoeken |
| Informatie over mijn macOS-omgeving | Passende installatie- en opstartinstructies krijgen |
| Eigen testobservaties | Klachtenanalyses en tickets structureren |
| Terminaloutput, foutmeldingen en logs | Concrete problemen onderzoeken |
| CI/CD-resultaten, screenshots en GitHub-links | Documentatie onderbouwen met eigen bewijs |
| Bestaande Markdown-teksten | Structuur, formulering en opmaak verbeteren |

Wachtwoorden en geheime tokens horen niet thuis in de documentatie of gedeelde bewijsstukken.

## 3. Wat was bruikbaar?

De volgende voorbeelden tonen hoe AI werd gebruikt als ondersteuning bij concrete werkzaamheden.

| Onderdeel | Eigen onderzoek of uitvoering | AI-ondersteuning |
|---|---|---|
| K-003 – Zoekfunctie | Zoektermen en het leegmaken van de zoekopdracht getest | Observaties geordend volgens reproduceerstappen, verwacht en effectief gedrag |
| K-006 – Statuswijziging | Verschillende statussen geprobeerd en auditregistraties bekeken | Testfeedback gestructureerd en mogelijke technische oorzaken toegelicht |
| K-002 – Formulierfeedback | Volledige en onvolledige formulieren getest | Resultaten duidelijker geformuleerd en gekoppeld aan foutafhandeling |
| K-004 – Viewerrechten | Edit-acties met een vieweraccount geprobeerd en HTTP 403 waargenomen | Het onderscheid tussen zichtbare knoppen en toegestane acties helpen formuleren |
| K-011 – Healthcheck | HTTP 500 opgewekt, healthcheck en metrics gecontroleerd | De beperkingen van de healthcheck helpen verklaren |
| Docker en CI/CD | Containers opgebouwd en gestart, pipeline-runs en GHCR-pull gecontroleerd | Commando's, configuratievoorstellen en troubleshooting aangereikt |
| Documentatie | Eigen resultaten, screenshots en projectlinks aangeleverd | Markdown-concepten en structuur uitgewerkt |

De stapsgewijze technische instructies waren bruikbaar wanneer een installatie, container of publicatiepoging niet meteen werkte. Bij het documenteren van klachten hielp de vaste structuur om eigen observaties en technische conclusies van elkaar te onderscheiden.

## 4. Wat heb ik aangepast of verworpen?

Niet iedere suggestie kon rechtstreeks worden toegepast. Tijdens de uitvoering waren er onder andere de volgende aanpassingen:

- **Lokale setup:** een eerdere installatiepoging vond requirements.txt niet. De installatie werd verder uitgevoerd vanuit de juiste projectmap.
- **GHCR-authenticatie:** een succesvolle Docker-login bleek onvoldoende bewijs dat de image ook kon worden opgehaald. Na een geweigerde pull werd de authenticatiemethode verder onderzocht. De succesvolle pull gebeurde uiteindelijk met een classic personal access token.
- **Documentatieopmaak:** het rechtstreeks kopiëren van Markdown-tekst leidde tot opmaakproblemen in GitHub. Daarom werd overgeschakeld op afzonderlijke Markdown-bestanden die via ZIP konden worden aangeleverd.
- **Bewijsstukken:** screenshot 22 in de monitoringmap had een onjuiste bestandsextensie. De bestandsnaam werd gecorrigeerd. Een ontbrekend optioneel screenshot werd niet als aanwezig bewijs beschreven.

Ook wanneer een voorgestelde conclusie aannemelijk klinkt, moet ze overeenkomen met de waargenomen werking. Zo moet een observatie over zoeken op klantnaam worden afgetoetst aan de zoekimplementatie, die in de oorspronkelijke broncode op de titel zoekt. Zonder aanvullende bevestiging kan klantnaam niet als betrouwbaar ondersteund zoekveld worden voorgesteld.

Verbeteringsvoorstellen voor alerts, logging of toegangsrechten worden niet als reeds geïmplementeerde oplossingen gepresenteerd.

## 5. Hoe heb ik gecontroleerd of AI-output klopte?

De technische output werd getoetst aan de eigen uitgevoerde handelingen, broncode en resultaten.

### Voorbeeld 1 – Formulierfout

Bij het opslaan van een aanvraag met een lege titel verscheen HTTP 500. In de logs werd een ValueError met de melding title is required vastgesteld. Deze gegevens vormden de basis van de incidentanalyse; een algemene AI-uitleg alleen was daarvoor onvoldoende.

![Eigen screenshot van de applicatiefout](../screenshots/monitoring/07-application-error.png)

Zie [Issue #3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) en [06 – Logging en monitoring](06-logging-monitoring.md).

### Voorbeeld 2 – Healthcheck

Na de applicatiefout bleef de healthcheck HTTP 200 retourneren. De container bleef healthy. Dit werd gecontroleerd aan de hand van de endpoint, containerstatus en logs. Het resultaat toont dat bereikbaarheid niet hetzelfde is als een volledig correct werkende applicatie.

![Eigen screenshot van de healthcheck na de fout](../screenshots/monitoring/08-health-after-error.png)

Zie [Issue #5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5).

### Voorbeeld 3 – GHCR

De werking van de gepubliceerde image werd gecontroleerd door de image daadwerkelijk op te halen en een container te starten. Een eerdere geweigerde pull werd niet als geslaagd beschouwd.

![Eigen screenshot van de geslaagde image pull](../screenshots/ci-cd/09-image-pull.png)

Zie [05 – CI/CD](05-ci-cd.md) en [Issue #8](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8).

Bij het controleren van de overige documentatie is het eveneens belangrijk dat commando's, linkverwijzingen en screenshots overeenkomen met de werkelijke repository. Niet-uitgevoerde of niet-bevestigde controles mogen niet als geslaagd worden beschreven.

## 6. Wat is duidelijk mijn eigen werk?

Mijn eigen bijdrage aan het project bestaat uit de praktische uitvoering en de vastgelegde resultaten:

- De applicatie lokaal opstarten en de belangrijkste functies gebruiken.
- De vijf geselecteerde gebruikersklachten onderzoeken en mijn bevindingen doorgeven.
- Eigen screenshots, terminaloutput en logregels verzamelen.
- GitHub Issues aanmaken en het Project Board gebruiken.
- Docker, Docker Compose, GitHub Actions en GHCR in mijn projectomgeving uitvoeren en controleren.
- De resultaten van de handmatige controles en de automatische pipeline bekijken.
- Documentatiebestanden in de eigen repository uploaden en de weergave controleren.

De oorspronkelijke applicatie is door de onderwijsopdracht ter beschikking gesteld. Ik stel deze broncode niet voor als een volledig zelfontwikkelde applicatie. Ook AI-gegenereerde configuratievoorstellen en documentatieconcepten worden niet voorgesteld als tekst of code die ik volledig zelfstandig heb geschreven.

Mijn eigen bewijs en de opvolging van mijn werkzaamheden zijn terug te vinden via:

- [GitHub-repository](https://github.com/veronikabiegel/novadesk-request-tracker)
- [Commitgeschiedenis](https://github.com/veronikabiegel/novadesk-request-tracker/commits/main/)
- [GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)
- [GitHub Actions](https://github.com/veronikabiegel/novadesk-request-tracker/actions)
- [Eigen bewijsstukken](../screenshots/)

## 7. Persoonlijke reflectie

De projectervaring met de geweigerde GHCR-pull en de healthcheck na een HTTP 500-fout toont het belang van controle in de eigen omgeving. Een geslaagde afzonderlijke controle of een aannemelijke technische uitleg volstaat niet om de volledige werking van een systeem te bevestigen.

Voor een volgend project is een geschikte aanpak om eerst zelf de werking te testen, concrete observaties vast te leggen en AI vervolgens gericht in te zetten om een foutmelding te begrijpen of de documentatie te verbeteren. De conclusies moeten steeds ondersteund blijven door eigen bewijs.

Deze pagina is eveneens opgesteld met AI-ondersteuning op basis van de werkelijke samenwerking. De persoonlijke reflectie en technische conclusies blijven mijn verantwoordelijkheid en moeten overeenkomen met mijn eigen ervaring.
