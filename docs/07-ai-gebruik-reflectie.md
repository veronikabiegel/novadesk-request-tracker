
# 07 – AI-gebruik en reflectie

## 1. Waarvoor heb ik AI gebruikt?

Tijdens de individuele projectopdracht IT Landscape heb ik regelmatig gebruikgemaakt van ChatGPT als hulpmiddel bij het onderzoeken, technisch opzetten en documenteren van NovaDesk Request Tracker.

Omdat de opdracht uit verschillende onderdelen bestond, heb ik AI in eerste instantie gebruikt om het project op te delen in concrete werkstappen. Dit hielp mij om overzicht te behouden en gestructureerd te werken.

Daarnaast heb ik AI gebruikt voor:

- Het begrijpen van technische foutmeldingen en terminaloutput.
- Het structureren en duidelijker formuleren van mijn testobservaties en GitHub Issues.
- Het verkrijgen van voorbeeldcommando's en configuratievoorstellen voor Docker en CI/CD.
- Het interpreteren van applicatielogs, healthchecks en metrics.
- Het uitwerken van een alertingvoorstel.
- Het verbeteren en structureren van documentatie voor developers en eindgebruikers.

Bij het opstellen van de documentatie heb ik ook gebruikgemaakt van AI-gegenereerde conceptteksten, gebaseerd op de projectinformatie en mijn aangeleverde onderzoeksresultaten. Deze teksten en technische voorstellen moesten gecontroleerd worden aan de hand van mijn eigen projectomgeving.

## 2. Welke input heb ik gegeven?

Om relevante ondersteuning te krijgen, heb ik informatie uit de projectopdracht en mijn eigen projectomgeving aangeleverd.

| Input | Doel |
|---|---|
| Projectbrief, klachtenbundel en beoordelingsrubric | De opdracht structureren en de vereisten controleren |
| Oorspronkelijke NovaDesk-broncode | De technische werking van de applicatie beter begrijpen |
| Informatie over mijn macOS-omgeving | Geschikte installatie- en opstartinstructies verkrijgen |
| Eigen testobservaties | Klachtenanalyses en GitHub Issues structureren |
| Terminaloutput, foutmeldingen en logs | Technische problemen onderzoeken |
| CI/CD-resultaten en screenshots | De documentatie onderbouwen met eigen bewijs |
| Bestaande Markdown-teksten | De structuur, formulering en opmaak verbeteren |

Bij technische problemen gaf ik zoveel mogelijk de concrete foutmelding of terminaloutput door. Hierdoor kon ik gerichter ondersteuning krijgen.

Wachtwoorden en persoonlijke toegangstokens horen niet thuis in de gedeelde documentatie of bewijsstukken.

## 3. Wat was bruikbaar?

Vanuit mijn professionele ervaring als software tester ben ik vertrouwd met het onderzoeken, reproduceren en documenteren van gebruikersproblemen.

AI was voor mij vooral nuttig bij de technische onderdelen waarmee ik minder vertrouwd was, zoals Docker, GitHub Actions en GitHub Container Registry.

| Onderdeel | Eigen onderzoek of uitvoering | AI-ondersteuning |
|---|---|---|
| K-003 – Zoekfunctie | Verschillende zoektermen en het leegmaken van de zoekopdracht getest | Testobservaties structureren |
| K-006 – Statuswijziging | Verschillende statussen getest en auditregistraties bekeken | Resultaten structureren en mogelijke oorzaken toelichten |
| K-002 – Formulierfeedback | Volledige en onvolledige formulieren getest | Bevindingen formuleren en mogelijke verbeteringen voorstellen |
| K-004 – Viewerrechten | Bewerkingen met een vieweraccount geprobeerd en HTTP 403 vastgesteld | Het onderscheid tussen gebruikersinterface en daadwerkelijke toegangsrechten helpen beschrijven |
| K-011 – Healthcheck | HTTP 500 opgewekt en de healthcheck en metrics gecontroleerd | De technische beperkingen van de healthcheck helpen verklaren |
| Docker en CI/CD | Containers opgebouwd, gestart en getest; pipeline-runs en GHCR-pull gecontroleerd | Technische commando's, configuratievoorstellen en troubleshooting |
| Documentatie | Eigen resultaten, screenshots en projectlinks verzameld | Documentatieconcepten, structuur en formulering uitwerken |

De stapsgewijze instructies waren vooral bruikbaar wanneer een installatie, container of publicatiepoging niet meteen werkte.

Bij het onderzoeken van gebruikersklachten kon ik mijn eigen werkervaring toepassen. AI hielp mij voornamelijk om mijn bevindingen duidelijk te formuleren en de documentatie volgens de beoordelingscriteria te structureren.

## 4. Wat heb ik aangepast of verworpen?

Niet iedere voorgestelde oplossing werkte onmiddellijk of was geschikt voor mijn projectomgeving. Tijdens de uitvoering heb ik daarom verschillende instructies en teksten moeten aanpassen.

Enkele concrete voorbeelden:

- **GHCR-authenticatie:** hoewel Docker-login succesvol was, werd het downloaden van de image aanvankelijk geweigerd. Na verder onderzoek kon ik de image succesvol ophalen met een classic personal access token met het recht `read:packages`.
- **Documentatieopmaak:** bepaalde Markdown-teksten werden niet correct weergegeven op GitHub. Ik heb de bestanden opnieuw moeten aanpassen.
- **Screenshots:** tijdens de documentatiecontrole bleken enkele bestandsnamen en afbeeldingsverwijzingen niet overeen te komen. Deze werden gecorrigeerd.
- **Technische conclusies:** mogelijke verbeteringen aan logging, monitoring en gebruikersfunctionaliteiten werden als voorstellen beschreven en niet als geïmplementeerde oplossingen.

Deze ervaringen hebben mij geleerd dat AI-output niet automatisch correct of toepasbaar is. Ook wanneer een voorgestelde oplossing logisch klinkt, moet de werking nog steeds gecontroleerd worden in de eigen omgeving.

## 5. Hoe heb ik gecontroleerd of AI-output klopte?

Vanuit mijn ervaring als software tester vind ik het belangrijk om resultaten niet zomaar als correct te beschouwen zonder ze te controleren.

Tijdens dit project heb ik de technische voorstellen en conclusies getoetst aan mijn eigen functionele tests, terminaloutput, broncode en applicatielogs.

### Voorbeeld 1 – Formulierfout

Bij het opslaan van een aanvraag met een lege titel kreeg ik een HTTP 500-fout.

In de applicatielogs vond ik een `ValueError` met de melding `title is required`.

Deze concrete resultaten vormden de basis van mijn incidentanalyse. AI hielp mij om de foutmelding beter te begrijpen en mijn bevindingen duidelijk te formuleren.

![Eigen screenshot van de applicatiefout](../screenshots/monitoring/07-application-error.png)

Zie [Issue #3](https://github.com/veronikabiegel/novadesk-request-tracker/issues/3) en [06 – Logging en monitoring](06-logging-monitoring.md).

### Voorbeeld 2 – Healthcheck

Na het veroorzaken van een applicatiefout heb ik de healthcheck opnieuw gecontroleerd.

De healthcheck bleef HTTP 200 retourneren en de Docker-container bleef als healthy weergegeven.

Hierdoor kon ik zelf vaststellen dat de bereikbaarheid van de applicatie niet betekent dat alle functionaliteiten correct werken.

![Eigen screenshot van de healthcheck na de fout](../screenshots/monitoring/08-health-after-error.png)

Zie [Issue #5](https://github.com/veronikabiegel/novadesk-request-tracker/issues/5).

### Voorbeeld 3 – GitHub Container Registry

Tijdens het downloaden van de gepubliceerde Docker-image kreeg ik aanvankelijk een toegangsprobleem.

Een succesvolle login was voor mij onvoldoende bewijs dat de image ook effectief beschikbaar was. Daarom heb ik de Docker pull opnieuw uitgevoerd nadat de authenticatiemethode werd aangepast.

Vervolgens heb ik de gepubliceerde image gebruikt om een afzonderlijke testcontainer op te starten en de belangrijkste functionaliteiten van de applicatie te controleren.

![Eigen screenshot van de geslaagde image pull](../screenshots/ci-cd/09-image-pull.png)

Zie [05 – CI/CD](05-ci-cd.md) en [Issue #8](https://github.com/veronikabiegel/novadesk-request-tracker/issues/8).

Naast de technische controles heb ik ook de documentatie op GitHub nagekeken. Hierbij controleerde ik de Markdown-opmaak, bestandsnamen, hyperlinks en de weergave van screenshots.

## 6. Wat is duidelijk mijn eigen werk?

Mijn eigen bijdrage aan dit project bestaat uit de praktische uitvoering, het testen van de applicatie, het verzamelen van bewijsstukken en het opvolgen van de werkzaamheden.

Bij het onderzoeken van de gebruikersklachten kon ik gebruikmaken van mijn professionele ervaring als software tester. Zo heb ik verschillende scenario's getest, afwijkingen vastgesteld en mijn observaties vastgelegd.

Mijn eigen werkzaamheden omvatten:

- De applicatie lokaal installeren en opstarten.
- De belangrijkste applicatiefunctionaliteiten verkennen.
- De vijf geselecteerde gebruikersklachten onderzoeken en reproduceren.
- Functionele tests en controles van de gebruikersinterface uitvoeren.
- Verwacht en effectief gedrag vergelijken.
- Eigen testobservaties en foutmeldingen vastleggen.
- Screenshots, terminaloutput en applicatielogs verzamelen.
- GitHub Issues aanmaken en het Project Board opvolgen.
- De applicatie uitvoeren via Docker en Docker Compose.
- GitHub Actions en GHCR in mijn projectomgeving configureren en controleren met de verkregen technische ondersteuning.
- De resultaten van automatische tests en handmatige controles bekijken.
- De documentatie publiceren en de uiteindelijke weergave controleren.

De oorspronkelijke applicatie werd ter beschikking gesteld als onderdeel van de onderwijsopdracht. Ik beschouw deze daarom niet als een volledig zelfontwikkelde applicatie.

Bij het technisch opzetten van het project en het uitwerken van de documentatie heb ik regelmatig ondersteuning gekregen van AI, waaronder configuratievoorstellen en documentatieconcepten. Ik maak daarom een onderscheid tussen deze ondersteuning en mijn eigen praktische uitvoering, testobservaties en verzamelde bewijsstukken.

Mijn werkzaamheden en onderzoeksresultaten zijn terug te vinden via:

- [GitHub-repository](https://github.com/veronikabiegel/novadesk-request-tracker)
- [Commitgeschiedenis](https://github.com/veronikabiegel/novadesk-request-tracker/commits/main/)
- [GitHub Issues](https://github.com/veronikabiegel/novadesk-request-tracker/issues)
- [GitHub Project Board](https://github.com/users/veronikabiegel/projects/2)
- [GitHub Actions](https://github.com/veronikabiegel/novadesk-request-tracker/actions)
- [Eigen bewijsstukken](../screenshots/)


## 6. Persoonlijke reflectie


Doorheen dit project heb ik veel bijgeleerd over het technische beheer van een applicatie. In het begin was het niet altijd duidelijk hoe alles in elkaar zat, maar gaandeweg begreep ik beter hoe de projectstructuur, configuratiebestanden en installatieprocessen samenhangen.

De configuratie van Docker en GitHub Container Registry vond ik het moeilijkste onderdeel van de opdracht.

Wat ik ook interessant vond, was het onderzoeken van gebruikersklachten. Hierbij kon ik mijn eigen werkervaring gebruiken. Ik ben al enkele jaren werkzaam als software tester. Het analyseren, documenteren en beheren van gebruikersklachten behoort ook tot mijn dagelijkse taken.

Bij het testen van verschillende scenario's stelde ik vast dat een applicatie bereikbaar kan zijn zonder dat alle functionaliteiten naar behoren werken. Een goed voorbeeld hiervan was de healthcheck, die een succesvolle status bleef teruggeven terwijl er een HTTP 500-fout optrad. Dit toont aan hoe belangrijk het is om de applicatie regelmatig vanuit het gebruikersperspectief te testen en niet uitsluitend te vertrouwen op technische monitoring.

Ik heb tijdens het project regelmatig gebruikgemaakt van AI om technische problemen beter te begrijpen, mijn werk te organiseren en documentatie uit te werken. Zo heb ik AI gebruikt om de projectopdracht in duidelijke werkstappen op te delen. AI ondersteunde mij bij mijn analyses en hielp mij om tijd te besparen en routinetaken te vereenvoudigen. Ook bij het opstellen van documentatie en technische configuraties heb ik gebruikgemaakt van AI-voorstellen, die ik vervolgens in mijn eigen projectomgeving moest controleren.

Niet elke voorgestelde oplossing werkte meteen. Daarom moest ik zelf nagaan wat er misliep en controleren of de oplossing wel geschikt was voor mijn projectomgeving.

Ik heb nu een beter beeld van hoe GitHub, Docker, CI/CD en monitoring in de praktijk werken. Daarnaast heb ik geleerd hoe belangrijk het is om mijn werkzaamheden goed te documenteren en technische problemen stap voor stap te onderzoeken.

Bij een volgend project zou ik mijn testresultaten en bewijsstukken vanaf het begin systematischer bijhouden, zodat de documentatie tijdens het onderzoek zelf kan worden opgebouwd.
