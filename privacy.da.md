# Privatlivspolitik

**Ikrafttrædelsesdato:** 1. januar 2027

Zeromade hed Whittle før version 2.0.0.

*Dette er en oversættelse, der stilles til rådighed for nemheds skyld. Hvis den afviger fra den [engelske version](privacy.html), har den engelske version forrang.*

Zeromade ("appen", "vi") er bygget op omkring et enkelt princip: **dit arbejde forbliver på din enhed, medmindre du deler det.** Der er ingen konti, ingen synkronisering til skyen og ingen servere hos os, der kan læse de apps, du bygger.

For at holde appen kørende indsamler vi en lille mængde **anonyme brugs- og nedbrudsdata**. Denne politik forklarer præcis, hvad det er, hvad det ikke er, og hvem der modtager det.

## Kort fortalt

| | |
|---|---|
| **Dine apps, deres kode og deres data** | Forbliver på din enhed. Hvis du deler en app med et link, gemmer vi en krypteret kopi, som vi ikke kan læse, i 7 dage. |
| **Anonyme brugs- og nedbrudsdata** | Indsamles via Google Firebase, så vi kan se, hvilke skærme der bruges, og rette nedbrud. |
| **Konti, navne, e-mail, kontakter, placering, annoncer** | Indsamles ikke. Ingen annoncering, intet salg af data, ingen profilering af brugere. |
| **Kamera, mikrofon, placering** | Kun for apps, du tilføjer, og kun når du har tilladt det for den app. Zeromade sender aldrig noget af det til os eller andre steder hen. |

## Hvad der forbliver på din enhed

Alt, hvad du opretter i Zeromade — de apps, du bygger eller importerer, deres kode (HTML, CSS, JavaScript), alle data, som disse apps gemmer, dit bibliotek og dine indstillinger — gemmes **lokalt i appens private lager**. Vi ser det aldrig. Kun en app, du vælger at dele med et link, uploades, og den er krypteret (se [Delte links](#shared-links)).

Fordi dit arbejde kun findes på din enhed:

- Når du sletter appen, slettes dine apps og deres data.
- Vi kan ikke gendanne dine data for dig, fordi vi aldrig har haft dem.
- Hvis du vil flytte dit arbejde til en anden enhed, skal du selv eksportere eller dele det.

De apps, du installerer, leveres til Zeromades indbyggede visning af en **lokal forhåndsvisningsserver, der kun kører inde i appen** (`127.0.0.1`). Den kan ikke nås fra internettet og sender intet nogen steder hen.

## Kamera, mikrofon og placering {#camera-microphone-location}

Zeromade bruger aldrig selv dit kamera, din mikrofon eller din placering. **Apps, du tilføjer**, kan bede om dem via de samme standardfunktioner på nettet, som et websted bruger, og Zeromade står imellem:

- **Du bestemmer, for hver app.** Første gang en app spørger, spørger Zeromade dig først og fortæller, hvilken app det er, og hvad den vil have. Dit svar huskes kun for den app: at tillade én app lukker aldrig en anden ind. Hvis du tillader det, kan din enhed derefter spørge én gang, om Zeromade selv må bruge det.
- **Kun mens appen er åben.** Placering gælder kun "mens appen er i brug", og Zeromade beder aldrig din enhed om placering i baggrunden. Når en app forlader skærmen, stopper Zeromade desuden dens adgang til kamera, mikrofon og placering, indtil du vender tilbage til den. Mens en app bruger en af dem, vises en lille indikator øverst på skærmen.
- **Skift mening når som helst** under **Indstillinger → Tilladelsescenter**, på appens egen side (hold på appen, og tryk derefter på **Tilladelser**) eller ved at slå adgangen fra for hele Zeromade i din enheds indstillinger.

**Zeromade sender aldrig billeder fra kameraet, lyd fra mikrofonen eller din placering til os eller nogen andre.** De gives kun videre til den app, der bad om dem, inde i Zeromades visning på din enhed.

**Det gemmer Zeromade, kun på din enhed:** dit svar for hver app og tilladelse (tilladt eller ej, og hvornår) og en kort brugslog – hvornår hver brug begyndte og sluttede, med omkring de seneste 50 pr. app og tilladelse – som er det, Tilladelsescenter viser. Ingen af delene sendes til os. Når du sletter en app, slettes dens svar og log sammen med den; afinstallerer du Zeromade, slettes det hele.

**Hvad en app gør med den adgang, du giver den, er op til appen.** Apps, du tilføjer, er tredjepartsindhold – uanset om du selv har skrevet dem, en AI har gjort det, eller nogen har sendt dem til dig – og vi gennemgår dem ikke. Som enhver webside kan en app, du giver adgang, sende det, den modtager, over internettet, hvis dens kode gør det. Giv kun adgang til apps, du stoler på.

## Hvad vi indsamler

### Brugsanalyse (Google Analytics for Firebase)

Zeromade bruger Google Analytics for Firebase til at forstå, hvordan appen bruges samlet set — hvilke skærme folk når frem til, og om en udgivelse har ødelagt noget. Dataene er knyttet til et tilfældigt genereret **app-instans-id**, ikke til dig.

Følgende registreres:

- **Skærmvisninger** — navnet på den skærm, du navigerer til (for eksempel "Mine apps", "Ny app", "Indstillinger"). Kun skærmnavne; aldrig indholdet af dine apps.
- **Notifikationshændelser** — når en kampagnenotifikation fra os modtages eller åbnes, sammen med den destination i appen, som den peger på.
- **Standardhændelser i Firebase** — første åbning, appopdateringer, sessionsstart og sessionslængde.
- **Enheds- og appkontekst**, som indsamles automatisk af Firebase SDK — enhedsmodel, styresystemversion, appversion, sprog og et omtrentligt land eller en omtrentlig region udledt af din IP-adresse.

Vi angiver **ingen** brugerdefinerede brugeregenskaber, og vi indsamler ikke et annoncerings-id. Zeromade beder ikke om tilladelse via App Tracking Transparency på iOS, sporer dig ikke på tværs af andre apps eller websteder og viser ingen annoncer.

### Nedbrudsrapporter (Firebase Crashlytics)

Når Zeromade går ned eller støder på en intern fejl, opretter Crashlytics en rapport, så vi kan rette fejlen. En rapport indeholder stakspor (stack trace), app- og styresystemversion, enhedens tilstand på tidspunktet for nedbruddet, et tilfældigt genereret Crashlytics-installations-id samt Zeromades egne seneste advarsels- og fejllinjer fra loggen som såkaldte breadcrumbs.

Disse breadcrumbs er diagnostiske meddelelser skrevet af Zeromade, ikke dit indhold. De kan dog nævne det interne id eller lagringsstien for en app, du har installeret, eller gengive en fejlmeddelelse fra den pågældende apps egen JavaScript. Nedbrudsrapporter indeholder aldrig koden til de apps, du bygger, de data, de gemmer, eller de prompts, du skriver.

### Pushnotifikationer (Firebase Cloud Messaging)

Hvis du tillader notifikationer, registrerer din enhed sig hos Firebase Cloud Messaging og modtager et **registreringstoken** fra Google, så vi kan sende lejlighedsvise meddelelser om appen. Tokenet identificerer en installation på en enhed, ikke en person; vi uploader det ikke til nogen af vores servere, og vi opbygger ikke målgrupper ud fra det. Kampagnenotifikationer sendes til alle (eller til et bredt segment), aldrig til en enkelt person.

Notifikationer, som **apps, du bygger**, planlægger, er noget andet: Det er lokale påmindelser, der leveres af din enheds eget styresystem. Der er ingen servere involveret, og intet forlader din enhed. Du kan til enhver tid tilbagekalde tilladelsen til notifikationer i systemindstillingerne.

### Sådan slår du det fra

Der er i øjeblikket ingen kontakt i appen til at deaktivere analyse eller nedbrudsrapportering. Afinstallation af Zeromade stopper det hele. Hvis du ønsker data knyttet til din installation slettet, kan du [kontakte os](#contact) — se [Dine rettigheder](#your-rights) nedenfor om, hvad vi kan og ikke kan gøre med pseudonyme data.

## Hvad vi aldrig indsamler

- Intet navn, ingen e-mailadresse, intet telefonnummer og ingen konto af nogen art — der er ingen tilmelding.
- Ingen præcis placering, kontakter, fotos, kalender- eller mikrofondata.
- Ingen billeder fra kameraet, lyd fra mikrofonen eller placering fra de apps, du tilføjer – de går kun til den app, du har givet lov (se [Kamera, mikrofon og placering](#camera-microphone-location)).
- Intet indhold fra de apps, du bygger, de prompts, du skriver, eller de data, dine apps gemmer. En app, du deler med et link, når os krypteret, så vi kan ikke læse den (se [Delte links](#shared-links)).
- Intet annoncerings-id, ingen sporing på tværs af apps eller websteder, ingen annoncenetværk.
- Vi sælger eller deler ikke personoplysninger, og vi bruger ikke dine data til at træne AI-modeller.

## Andre tjenester, og hvornår de bruges

### AI-assistenter, du selv vælger

Zeromade kan overdrage en prompt til at bygge en app til en tredjeparts AI-chatassistent, som du allerede har (for eksempel ChatGPT, Claude, Gemini, Perplexity, Copilot eller Poe), og lade dig indsætte resultatet igen. Hvis du bruger dette arbejdsforløb, sendes prompten og eventuel kode, du deler, til den pågældende tjeneste **af dig, gennem deres app**, i henhold til **deres** vilkår og privatlivspolitik. Vi driver eller kontrollerer ikke disse tjenester og modtager intet fra dem.

### Feedbackformular

"Send feedback" åbner en Google Form i din browser. Alt, hvad du skriver der — herunder eventuelle kontaktoplysninger, du vælger at oplyse — sendes til os via Google Forms og er underlagt Googles privatlivspolitik. Undlad venligst at medtage adgangskoder eller API-nøgler.

### Udforsk

Når du åbner Udforsk, henter Zeromade listen over færdige apps fra vores websted, **zerobeat.space**, højst cirka én gang om dagen. Hvis du ser et eksempel på en af de apps eller tilføjer den, henter Zeromade den også derfra. Hentningerne indeholder ingen identifikator og intet om dig eller dine apps. Som ved ethvert websted modtager vores hostingudbyder, Cloudflare, din IP-adresse for at kunne levere filerne.

### Delte links {#shared-links}

Når du deler en app, vælger du mellem at oprette et link og at sende en fil. Hvis du sender en fil, uploades der intet til os.

Hvis du vælger at **oprette et link**, krypterer Zeromade en kopi af appen på din enhed og uploader den til vores lager på **zerobeat.space**, som drives af Cloudflare:

- **Hvad den indeholder:** appens kode, navn og ikon. De data, du har gemt i appen, er ikke med, men alt, der er skrevet ind i selve appens kode, er.
- **Hvem der kan åbne den:** alle, der har linket. Nøglen, der dekrypterer appen, er en del af linket og sendes aldrig til vores server, så vi kan ikke læse filen.
- **Hvor længe:** kopien slettes automatisk efter 7 dage. Hvis du vil have den slettet før, kan du [kontakte os](#contact) med den del af linket, der står før **#**.
- **Hvad vi ellers modtager:** intet, der identificerer dig. Cloudflare modtager din IP-adresse for at kunne overføre filen og IP-adressen på alle, der åbner linket. Den kan også kortvarigt bruges til at begrænse for mange uploads i træk.

Hvis nogen anmelder en delt app til os, indeholder deres e-mail hele linket, så vi derefter kan åbne appen og kontrollere den.

### Apps, du installerer

En app, du bygger eller importerer, kører i en isoleret webvisning (sandbox) og kan foretage sine egne netværksanmodninger, hvis dens kode gør det. Zeromade overvåger, videresender eller logger ikke denne trafik — men kan heller ikke stå inde for den. Gennemgå kode fra en AI eller en tredjepart, før du installerer den. Hvis du lader en app bruge dit kamera, din mikrofon eller din placering, gælder det samme for, hvad den gør med dem – se [Kamera, mikrofon og placering](#camera-microphone-location).

### Oversigt

| Tjeneste | Hvornår den bruges | Hvad den modtager |
|---|---|---|
| Google Analytics for Firebase | Altid, mens appen kører | Anonyme brugshændelser, enheds-/appkontekst, omtrentlig region ud fra IP |
| Firebase Crashlytics | Ved et nedbrud eller en intern fejl | Stakspor, enhedens tilstand, breadcrumbs fra appens log, installations-id |
| Firebase Cloud Messaging | Hvis du tillader notifikationer | Et registreringstoken for enheden |
| zerobeat.space (hostet af Cloudflare) | Når du åbner Udforsk eller ser eller tilføjer en hentet app | Din IP-adresse og hvilken fil der hentes |
| Delte links på zerobeat.space (hostet af Cloudflare) | Kun hvis du opretter et link for at dele en app eller åbner et | Den krypterede app og IP-adressen på den, der opretter eller åbner linket |
| Google Forms | Kun hvis du sender feedback | Det, du skriver i formularen |
| Eksterne AI-assistenter | Kun hvis du bruger AI-arbejdsforløbet | Det, du selv deler med dem |
| Google Play / Apple App Store | Installation og opdatering af appen | Underlagt Googles og Apples egne politikker |

## Hvor dataene sendes hen, og hvor længe de opbevares

Analyse- og nedbrudsdata behandles af **Google LLC** som vores tjenesteudbyder på Googles infrastruktur, som kan omfatte servere uden for dit land. Googles behandling er beskrevet i [Firebases dokumentation om privatliv](https://firebase.google.com/support/privacy) og [Googles privatlivspolitik](https://policies.google.com/privacy).

- Analysedata opbevares i den periode, der er angivet i vores Firebase-projekt, i overensstemmelse med Googles standardopbevaringsperiode for data om app-instanser.
- Nedbrudsrapporter opbevares af Crashlytics i ca. 90 dage.
- Apps, der deles med et link, opbevares af Cloudflare, muligvis på servere uden for dit land, og slettes efter 7 dage.
- Samlede statistikker, der ikke kan identificere nogen, kan opbevares længere.

Hvis du befinder dig i EØS eller Storbritannien, er vores retsgrundlag for at indsamle anonyme brugs- og nedbrudsdata vores **legitime interesse** i at holde Zeromade stabil og forbedre den (Art. 6(1)(f) GDPR / databeskyttelsesforordningen). Når du opretter et link, opbevarer vi den krypterede app for at levere den deling, du har bedt om (Art. 6(1)(b) GDPR / databeskyttelsesforordningen).

## Dine rettigheder {#your-rights}

Afhængigt af hvor du bor, kan du have ret til indsigt i, berigtigelse og sletning af dine personoplysninger, ret til at gøre indsigelse mod behandlingen af dem samt ret til at indgive en klage til din databeskyttelsesmyndighed.

Bemærk venligst, at alt det, der er beskrevet ovenfor, er **pseudonymt**: Det er knyttet til et tilfældigt installations-id, og vi har ingen mulighed for at forbinde det med dig som person, så vi kan normalt ikke finde "dine" registreringer ud fra en e-mailadresse alene. Hvis du kontakter os med oplysninger om din installation, gør vi, hvad vi kan, og du kan altid stoppe al indsamling ved at afinstallere appen.

## Børns privatliv

Zeromade er ikke rettet mod børn under 13 år (eller den tilsvarende minimumsalder, hvor du bor), og vi indsamler ikke bevidst personoplysninger fra dem. Hvis du mener, at et barn har givet os personoplysninger, så kontakt os, og vi sletter det, vi kan.

## Ændringer af denne politik

Hvis Zeromades databehandlingspraksis ændres, opdaterer vi denne politik og dens ikrafttrædelsesdato, før ændringen udgives. Væsentlige ændringer vil også fremgå af appens udgivelsesnoter.

## Kontakt {#contact}

Spørgsmål om denne politik eller en anmodning vedrørende privatliv: **1008hertz@gmail.com** eller via vores [supportside](support.da.html).
