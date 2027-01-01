# Personvernerklæring

**Gjelder fra:** 1. januar 2027

Zeromade het Whittle før versjon 2.0.0.

*Dette er en oversettelse som tilbys av praktiske hensyn. Dersom den avviker fra den [engelske versjonen](privacy.html), er det den engelske versjonen som gjelder.*

Zeromade («appen», «vi») er bygget rundt et enkelt prinsipp: **arbeidet ditt blir på enheten din med mindre du deler det.** Det finnes ingen kontoer, ingen skysynkronisering og ingen servere hos oss som kan lese appene du lager.

For at appen skal fungere, samler vi inn en liten mengde **anonyme bruks- og krasjdata**. Denne erklæringen forklarer nøyaktig hva dette er, hva det ikke er, og hvem som mottar det.

## Kortversjonen

| | |
|---|---|
| **Appene dine, koden deres og dataene deres** | Blir på enheten din. Hvis du deler en app med en lenke, oppbevarer vi en kryptert kopi som vi ikke kan lese, i 7 dager. |
| **Anonyme bruks- og krasjdata** | Samles inn via Google Firebase, slik at vi kan se hvilke skjermbilder som brukes, og rette krasj. |
| **Kontoer, navn, e-post, kontakter, posisjon, annonser** | Samles ikke inn. Ingen annonsering, ingen salg av data, ingen profilering av brukere. |
| **Kamera, mikrofon, posisjon** | Bare for apper du legger til, og først etter at du har tillatt det for den appen. Zeromade sender aldri noe av det til oss eller andre steder. |

## Hva som blir på enheten din

Alt du lager i Zeromade – appene du bygger eller importerer, koden deres (HTML, CSS, JavaScript), alle data disse appene lagrer, biblioteket ditt og innstillingene dine – lagres **lokalt, i appens private lagringsområde**. Vi ser det aldri. Bare en app du velger å dele med en lenke, lastes opp, og den er kryptert (se [Delte lenker](#shared-links)).

Fordi arbeidet ditt bare finnes på enheten din:

- Sletter du appen, slettes også appene dine og dataene deres.
- Vi kan ikke gjenopprette dataene dine for deg, fordi vi aldri har hatt dem.
- For å flytte arbeidet ditt til en annen enhet må du selv eksportere eller dele det.

Appene du installerer, leveres til Zeromades innebygde visning av en **lokal forhåndsvisningsserver som kjører inne i appen** (`127.0.0.1`). Den kan ikke nås fra internett og sender ingenting noe sted.

## Kamera, mikrofon og posisjon {#camera-microphone-location}

Zeromade bruker aldri selv kameraet, mikrofonen eller posisjonen din. **Apper du legger til**, kan be om dem gjennom de samme standard nettfunksjonene som et nettsted bruker, og Zeromade står imellom:

- **Du bestemmer, for hver app.** Første gang en app spør, spør Zeromade deg først og sier hvilken app det er og hva den vil ha. Svaret ditt huskes bare for den appen: å tillate én app slipper aldri inn en annen. Hvis du tillater det, kan enheten din deretter spørre én gang om Zeromade selv får bruke det.
- **Bare mens appen er åpen.** Posisjon gjelder bare «mens appen er i bruk», og Zeromade ber aldri enheten din om posisjon i bakgrunnen. Når en app forlater skjermen, stopper Zeromade dessuten appens tilgang til kamera, mikrofon og posisjon til du går tilbake til den. Mens en app bruker noe av dette, vises en liten indikator øverst på skjermen.
- **Ombestem deg når som helst** under **Innstillinger → Tillatelsessenter**, på appens egen side (hold inne appen, og trykk deretter på **Tillatelser**), eller ved å slå av tilgangen for hele Zeromade i innstillingene på enheten din.

**Zeromade sender aldri bilder fra kameraet, lyd fra mikrofonen eller posisjonen din til oss eller noen andre.** De gis bare videre til appen som ba om dem, inne i Zeromades visning på enheten din.

**Dette lagrer Zeromade, bare på enheten din:** svaret ditt for hver app og tillatelse (tillatt eller ikke, og når) og en kort brukslogg – når hver bruk startet og sluttet, der omtrent de siste 50 per app og tillatelse beholdes – som er det Tillatelsessenter viser. Ingen av delene sendes til oss. Sletter du en app, slettes svarene og loggen dens sammen med den; avinstallerer du Zeromade, slettes alt.

**Hva en app gjør med tilgangen du gir den, er opp til appen.** Apper du legger til, er tredjepartsinnhold – enten du har skrevet dem selv, en KI har gjort det, eller noen har sendt dem til deg – og vi går ikke gjennom dem. Som enhver nettside kan en app du gir tilgang, sende det den mottar over internett hvis koden dens gjør det. Gi bare tilgang til apper du stoler på.

## Hva vi samler inn

### Bruksanalyse (Google Analytics for Firebase)

Zeromade bruker Google Analytics for Firebase for å forstå hvordan appen brukes samlet sett – hvilke skjermbilder folk kommer til, og om en ny versjon har ødelagt noe. Dataene er knyttet til en tilfeldig generert **appinstans-ID**, ikke til deg.

Dette registreres:

- **Skjermvisninger** – navnet på skjermbildet du går til (for eksempel «Bibliotek», «Opprett», «Innstillinger»). Kun navn på skjermbilder, aldri innholdet i appene dine.
- **Varslingshendelser** – når et kampanjevarsel fra oss mottas eller åpnes, sammen med stedet i appen det peker til.
- **Standardhendelser i Firebase** – første åpning, appoppdateringer, øktstart og øktlengde.
- **Enhets- og appkontekst** som samles inn automatisk av Firebase SDK – enhetsmodell, versjon av operativsystemet, appversjon, språk og et omtrentlig land eller område utledet fra IP-adressen din.

Vi angir **ingen** egendefinerte brukeregenskaper, og vi samler ikke inn noen annonse-ID. Zeromade ber ikke om tillatelse via App Tracking Transparency på iOS, sporer deg ikke på tvers av andre apper eller nettsteder og viser ingen annonser.

### Krasjrapporter (Firebase Crashlytics)

Når Zeromade krasjer eller får en intern feil, oppretter Crashlytics en rapport slik at vi kan rette feilen. En rapport inneholder stakksporingen, app- og OS-versjon, enhetens tilstand på tidspunktet for krasjet, en tilfeldig generert Crashlytics-installasjons-ID og Zeromades egne nylige advarsels- og feillogglinjer som brødsmuler.

Disse brødsmulene er diagnostiske meldinger skrevet av Zeromade, ikke innholdet ditt. De kan likevel nevne den interne identifikatoren eller lagringsbanen til en app du har installert, eller gjengi en feilmelding produsert av appens egen JavaScript. Krasjrapporter inneholder aldri koden til appene du lager, dataene de lagrer, eller instruksjonene du skriver.

### Push-varsler (Firebase Cloud Messaging)

Hvis du tillater varsler, registrerer enheten din seg hos Firebase Cloud Messaging og mottar et **registreringstoken** fra Google, slik at vi kan sende sporadiske kunngjøringer om appen. Tokenet identifiserer en installasjon på en enhet, ikke en person; vi laster det ikke opp til noen server hos oss, og vi bygger ikke målgrupper ut fra det. Kampanjevarsler sendes til alle (eller til et bredt segment), aldri til enkeltpersoner.

Varsler som **appene du lager** planlegger, er noe annet: Det er lokale påminnelser som leveres av enhetens eget operativsystem. Ingen servere er involvert, og ingenting forlater enheten din. Du kan når som helst trekke tilbake varslingstillatelsen i systeminnstillingene.

### Slå det av

Det finnes foreløpig ingen bryter i appen for å deaktivere analyse eller krasjrapportering. Avinstallerer du Zeromade, stanser alt dette. Ønsker du at data knyttet til installasjonen din skal slettes, kan du [kontakte oss](#contact) – se [Dine rettigheter](#your-rights) nedenfor for hva vi kan og ikke kan gjøre med pseudonyme data.

## Hva vi aldri samler inn

- Ikke navn, e-postadresse, telefonnummer eller konto av noe slag – det finnes ingen registrering.
- Ikke nøyaktig posisjon, kontakter, bilder, kalender eller mikrofondata.
- Ingen bilder fra kameraet, lyd fra mikrofonen eller posisjon fra appene du legger til – de går bare til appen du har gitt lov (se [Kamera, mikrofon og posisjon](#camera-microphone-location)).
- Ikke innholdet i appene du lager, instruksjonene du skriver, eller dataene appene dine lagrer. En app du deler med en lenke, kommer kryptert til oss, så vi kan ikke lese den (se [Delte lenker](#shared-links)).
- Ingen annonse-ID, ingen sporing på tvers av apper eller nettsteder, ingen annonsenettverk.
- Vi selger eller deler ikke personopplysninger, og vi bruker ikke dataene dine til å trene KI-modeller.

## Andre tjenester, og når de brukes

### KI-assistenter du velger

Zeromade kan overlevere en instruksjon for å bygge en app til en tredjeparts KI-chatassistent du allerede har (for eksempel ChatGPT, Claude, Gemini, Perplexity, Copilot eller Poe), og la deg lime inn resultatet igjen. Bruker du denne arbeidsflyten, sendes instruksjonen og eventuell kode du deler, til den aktuelle tjenesten **av deg, gjennom deres app**, under **deres** vilkår og personvernerklæring. Vi driver ikke, kontrollerer ikke og mottar ingenting fra dem.

### Tilbakemeldingsskjema

«Send tilbakemelding» åpner et Google-skjema i nettleseren din. Det du skriver der – inkludert eventuelle kontaktopplysninger du velger å oppgi – sendes til oss via Google Forms og er underlagt Googles personvernerklæring. Ikke oppgi passord eller API-nøkler.

### Utforsk

Når du åpner Utforsk, laster Zeromade ned listen over ferdige apper fra nettstedet vårt, **zerobeat.space**, høyst omtrent én gang om dagen. Hvis du forhåndsviser eller legger til en av disse appene, laster Zeromade den også ned derfra. Nedlastingene inneholder ingen identifikator og ingenting om deg eller appene dine. Som med alle nettsteder mottar vertsleverandøren vår, Cloudflare, IP-adressen din for å kunne levere filene.

### Delte lenker {#shared-links}

Når du deler en app, velger du mellom å opprette en lenke og å sende en fil. Hvis du sender en fil, lastes ingenting opp til oss.

Hvis du velger å **opprette en lenke**, krypterer Zeromade en kopi av appen på enheten din og laster den opp til lagringen vår på **zerobeat.space**, som driftes av Cloudflare:

- **Hva den inneholder:** appens kode, navn og ikon. Dataene du har lagret i appen, er ikke med, men alt som er skrevet inn i selve koden til appen, er det.
- **Hvem som kan åpne den:** alle som har lenken. Nøkkelen som dekrypterer appen, er en del av lenken og sendes aldri til serveren vår, så vi kan ikke lese filen.
- **Hvor lenge:** kopien slettes automatisk etter 7 dager. Vil du ha den slettet før, kan du [kontakte oss](#contact) med den delen av lenken som står før **#**.
- **Hva vi ellers mottar:** ingenting som identifiserer deg. Cloudflare mottar IP-adressen din for å kunne overføre filen, og IP-adressen til alle som åpner lenken. Den kan også brukes kortvarig til å begrense for mange opplastinger på rad.

Hvis noen rapporterer en delt app til oss, inneholder e-posten deres hele lenken, slik at vi da kan åpne appen og kontrollere den.

### Apper du installerer

En app du lager eller importerer, kjører i en isolert nettvisning (sandkasse) og kan sende egne nettverksforespørsler dersom koden gjør det. Zeromade overvåker, videreformidler eller logger ikke denne trafikken – men kan heller ikke gå god for den. Gå gjennom kode fra en KI eller en tredjepart før du installerer den. Hvis du lar en app bruke kameraet, mikrofonen eller posisjonen din, gjelder det samme for hva den gjør med dem – se [Kamera, mikrofon og posisjon](#camera-microphone-location).

### Oppsummering

| Tjeneste | Når den brukes | Hva den mottar |
|---|---|---|
| Google Analytics for Firebase | Alltid, mens appen kjører | Anonyme brukshendelser, enhets-/appkontekst, omtrentlig område fra IP |
| Firebase Crashlytics | Ved krasj eller intern feil | Stakksporing, enhetens tilstand, brødsmuler fra appens logg, installasjons-ID |
| Firebase Cloud Messaging | Hvis du tillater varsler | Et registreringstoken for enheten |
| zerobeat.space (driftet av Cloudflare) | Når du åpner Utforsk, eller forhåndsviser eller legger til en nedlastet app | IP-adressen din og hvilken fil som hentes |
| Delte lenker på zerobeat.space (driftet av Cloudflare) | Bare hvis du oppretter en lenke for å dele en app, eller åpner en | Den krypterte appen og IP-adressen til den som oppretter eller åpner lenken |
| Google Forms | Bare hvis du sender tilbakemelding | Det du skriver i skjemaet |
| Eksterne KI-assistenter | Bare hvis du bruker KI-arbeidsflyten | Det du selv deler med dem |
| Google Play / Apple App Store | Ved installasjon og oppdatering av appen | Underlagt Googles og Apples egne retningslinjer |

## Hvor dataene havner, og hvor lenge

Analyse- og krasjdata behandles av **Google LLC** som vår tjenesteleverandør, på Googles infrastruktur, som kan omfatte servere utenfor landet ditt. Googles behandling er beskrevet i [Firebases personverndokumentasjon](https://firebase.google.com/support/privacy) og [Googles personvernerklæring](https://policies.google.com/privacy).

- Analysedata oppbevares i perioden som er angitt i Firebase-prosjektet vårt, i tråd med Googles standard oppbevaringstid for data om appinstanser.
- Krasjrapporter oppbevares av Crashlytics i omtrent 90 dager.
- Apper som deles med en lenke, lagres av Cloudflare, muligens på servere utenfor landet ditt, og slettes etter 7 dager.
- Aggregert statistikk som ikke kan identifisere noen, kan oppbevares lenger.

Befinner du deg i EØS eller Storbritannia, er vårt behandlingsgrunnlag for innsamling av anonyme bruks- og krasjdata vår **berettigede interesse** i å holde Zeromade stabil og forbedre den (personvernforordningen (GDPR) art. 6 nr. 1 bokstav f). Når du oppretter en lenke, lagrer vi den krypterte appen for å levere delingen du har bedt om (personvernforordningen (GDPR) art. 6 nr. 1 bokstav b).

## Dine rettigheter {#your-rights}

Avhengig av hvor du bor, kan du ha rett til innsyn i, retting og sletting av personopplysningene dine, og til å protestere mot behandlingen av dem, samt rett til å klage til datatilsynsmyndigheten din.

Merk at alt som er beskrevet ovenfor, er **pseudonymt**: Det er knyttet til en tilfeldig installasjonsidentifikator, og vi har ingen mulighet til å koble det til deg som person. Derfor kan vi vanligvis ikke finne «dine» registreringer ut fra en e-postadresse alene. Kontakter du oss med opplysninger om installasjonen din, gjør vi det vi kan, og du kan alltid stanse all innsamling ved å avinstallere appen.

## Barns personvern

Zeromade er ikke rettet mot barn under 13 år (eller tilsvarende minstealder der du bor), og vi samler ikke bevisst inn personopplysninger fra dem. Mener du at et barn har gitt oss personopplysninger, kan du kontakte oss, så sletter vi det vi kan.

## Endringer i denne erklæringen

Endres Zeromades praksis for behandling av data, oppdaterer vi denne erklæringen og ikrafttredelsesdatoen før endringen tas i bruk. Vesentlige endringer vil også bli nevnt i appens versjonsmerknader.

## Kontakt {#contact}

Spørsmål om denne erklæringen, eller en forespørsel om personvern: **1008hertz@gmail.com**, eller via [støttesiden](support.no.html) vår.
