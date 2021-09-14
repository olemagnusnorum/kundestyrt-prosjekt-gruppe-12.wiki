(Skrevet av Oda, med endringer av Magnus. MIT lisens)

## Finn eller opprett et issue
En fin tommelfingerregel for issues/branches er: én oppgave – én arbeidsdag/-økt – ett issue – én branch.

Hvis en brukerhistorie er veldig liten, så trenger den ikke deles opp i tasks, og du kan velge issuet til brukerhistorien som ditt issue for videre arbeid. 

Men hvis det vil ta mer enn én arbeidsøkt å gjennomføre brukerhistorien, så burde den deles opp i flere tasks, der hver task kan utføres på ca. en arbeidsøkt. (Hva dette betyr i praksis for oss som ikke jobber fast er helt opp til deg å bruke magefølelsen på... målet for størrelsen på en task er «ikke for stor, ikke for liten»!) Opprett et nytt issue i GitLab for hver task. Når en brukerhistorie er delt opp i tasks så lukker vi brukerhistorie-issuet manuelt når alle task-issuene er fullførte.

## Lag en ny branch
Det første vi gjør når vi skal begynne å kode på et nytt issue, er å sørge for at man har de siste endringene fra main, og deretter lage en ny branch for ditt issue med utgangspunkt i nyeste utgave av main. Vi koder **aldri** direkte i main-branchen, vi koder **alltid** i en branch knyttet til et issue på GitLab. 

`git checkout main`: bytt til branchen main, hvis jeg ikke var der allerede

`git pull`: hent de siste endringene fra main, hvis det er noen

`git checkout -b <issue-nummer>-short-english-description-of-issue`: lag en ny branch med dette navnet (-b) og bytt til denne med det samme (checkout) – f.eks. `git checkout -b 25-create-template-frontpage`

Nå er du i din nye branch! 

## Commit endringene dine (jevnlig!)
Vi vil at commit-historikken vår skal forklare nøyaktig hva som har blitt gjort, og at den skal være stykket opp i små endringer som gjør det lett å finne tilbake til enkelt-endringer som vi eventuelt skal endre eller reversere. Når du har gjort en endring som kan stå på egenhånd, for eksempel «byttet rekkefølgen på ikonene for Min Side og Innstillinger», så skal du committe den ene endringen for seg. (Altså skal du ikke kode i 5 timer, endre masse greier i åtte forskjellige filer og så legge inn én commit.) Du skal samtidig bare committe når du har gjort en endring som fungerer, og ikke genererer feilmeldinger etc.

### Commit-meldinger
Det er veldig viktig at vi skriver gode, konsekvente commit-meldinger. Konvensjonen vi skal bruke i vårt prosjekt er som følger:

* hver melding skal begynne med **ett** av stikkordene:
  * `feat:` En endring som fører til en ny feature i applikasjonen, enkelt forklart er det en endring som (etter hvert!) er synlig for brukerne 
  * `fix:` Fiksing av en bug 
  * `chore:` En «intern» endring som ikke påvirker brukeren på noen måte, f.eks. å oppdatere noe teknisk i filen "requirements.txt" eller "settings.py"
  * `test:` Legg til en test til en eksisterende feature
  * `refactor:` En endring som ikke påvirker funksjonen av koden, men hvordan den er strukturert (les om [refaktorering](https://en.wikipedia.org/wiki/Code_refactoring) for mer info)
  * `style:` En endring som retter på kodestilen, som f.eks. doble eller enkle anførselstegn, antall linjeskift, rekkefølgen på imports og så videre
  * `docs:` En endring som bare bidrar til å dokumentere. 

Tenk på når du committer: Hvis endringene dine hører til flere kategorier samtidig, så er ikke committen din liten nok, og den må stykkes enda mer ned. Men det er fullt forståelig at det er vanskelig i starten. Hvis du står fast, velg det stikkordet som passer best, og forklar hva du har gjort i commit-bodyen. 

* hver melding skal ha en kort forklaring på engelsk etter stikkordet, i **imperativ** (ikke i fortid!), eksempler:
  * `feat: change icon of settings link in nav bar`
  * `feat: add location property to activity model`
  * `fix: fix text overflow error on activity details page`
  * `chore: add visual studio code settings folder to gitignore`
  * `test: add test for activity cancelling alert`
  * `refactor: separate sorting function from list_activities function` 

* hvis det ikke bare er en mikro-endring som er forklart nok i den første linjen, så skal commit-meldingen ha litt mer forklaring på engelsk i bodyen


### Arbeidsflyt for commits
`git status`

`git add <fil(er) du vil committe>`

`git commit`

Jobb videre på branchen din, og gjenta med nye commits hver gang du gjør en fungerende, selvstendig endring.

# Push!

### Gjøre din branch tilgjengelig for andre
Hvis du vil dele det du har gjort til nå på en branch med noen andre, så kan du «pushe» koden din til GitHub:

`git push -u origin <navnet på branchen din>` 

og den andre personen (reviewer) kan deretter «pulle» din kode slik:

`git checkout main`

`git pull`

`git checkout <navnet på branchen din>` 

### Lage merge request
(Skrevet for GitLab, men vil nok være svært lignende for GitHub.)

Når du er ferdig med koden til issuet ditt, så skal du opprette en «merge request». Det er en forespørsel om å integrere koden din inn i hoved-branchen `main`. Når du har opprettet en merge request skal en annen person se over koden og godkjenne endringene (men vi kan utvise skjønn nå og da hvis dette steget skaper for mye forsinkelse for en merge request). Arbeidsflyten med at noen andre sjekker koden din og godkjenner merge requesten sørger for at vi har en kontrollert og oversiktlig måte å integrere ny kode inn i main på.

Sørg for at du har comittet alle endringene som hører til issuet ditt, og kjør deretter:

`git push -u origin <navnet på branchen din>` 

Du får en lenke i terminalen for å opprette en ny merge request, men du kan også gå til GitHub og lage merge request derfra.

Når du er på siden for ny merge request, så skriver du en tittel som tilsvarer for eksempel tittelen på issuet du er på og fyller ut en kort beskrivelse av målet for endringene, og eventuelt kommentarer til personen som skal se over koden din og godkjenne merge requesten («code reviewer»). Velg en person til å være code reviewer i feltet «Assignee», og trykk «Submit merge request». 

### Utføre code review og godkjenne merge request
(Skrevet for GitLab, men vil nok være svært lignende for GitHub.)

Når du skal se over noen andres merge request, så gjør du følgende:

Gå til fanen «Changes» rett under tittelen på merge requesten. Kikk på koden som har blitt endret og se om du har noen innvendinger til det som har blitt gjort. Hvis det er større endringer i utseende/funksjonalitet så er det også lurt å teste koden lokalt hos deg selv, slik at du kan se hvordan siden ser ut/oppfører seg med de nye endringene. For å teste koden lokalt:

`git checkout main`

`git pull`

`git checkout <navn-på-branch-i-merge-request>`

og deretter kjøre opp prosjektet lokalt og teste ut i nettleseren. 

Hvis du har innvendinger til det som har blitt gjort – altså f.eks. at noe mangler for å kunne anse issuet som ferdig, eller at det er valg i koden som ikke er i overensstemmelse med våre koderetningslinjer, god Ktor-praksis eller lignende – så skriver du en kommentar til merge requesten nederst på «Overview»-siden. (Og gi gjerne den ansvarlige for koden beskjed på Slack.) 

Den ansvarlige for koden (eller noen andre) gjør eventuelt de nødvendige endringene i branchen og pusher på nytt. Det trenger ikke opprettes en ny merge request. 

Når alt er fint er det bare å trykke på den store grønne knappen. Der står det gjerne «Rebase» eller noe sånt. Eventuelle kryptiske beskjeder ved siden av knappen (som «*Fast-forward merge is not possible. Rebase the source branch onto the target branch or merge target branch into source branch to allow this merge request to be merged.*») bryr vi oss ikke med på vårt nivå av git-kunnskap :sweat_smile: