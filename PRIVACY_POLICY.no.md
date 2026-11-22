# Personvernerklæring

**Gjelder fra:** 30. juli 2026

*Dette er en oversettelse som tilbys av praktiske hensyn. Dersom den avviker fra den [engelske versjonen](PRIVACY_POLICY.html), er det den engelske versjonen som gjelder.*

Whittle («appen», «vi») er bygget rundt et enkelt prinsipp: **arbeidet ditt blir på enheten din.** Det finnes ingen kontoer, ingen skysynkronisering og ingen servere hos oss som noen gang ser appene du lager.

For at appen skal fungere, samler vi inn en liten mengde **anonyme bruks- og krasjdata**. Denne erklæringen forklarer nøyaktig hva dette er, hva det ikke er, og hvem som mottar det.

## Kortversjonen

| | |
|---|---|
| **Appene dine, koden deres og dataene deres** | Blir på enheten din. Vi mottar dem aldri. |
| **Anonyme bruks- og krasjdata** | Samles inn via Google Firebase, slik at vi kan se hvilke skjermbilder som brukes, og rette krasj. |
| **Kontoer, navn, e-post, kontakter, posisjon, annonser** | Samles ikke inn. Ingen annonsering, ingen salg av data, ingen profilering av brukere. |

## Hva som blir på enheten din

Alt du lager i Whittle – appene du bygger eller importerer, koden deres (HTML, CSS, JavaScript), alle data disse appene lagrer, biblioteket ditt og innstillingene dine – lagres **lokalt, i appens private lagringsområde**. Vi ser det aldri, og det lastes aldri opp.

Fordi arbeidet ditt bare finnes på enheten din:

- Sletter du appen, slettes også appene dine og dataene deres.
- Vi kan ikke gjenopprette dataene dine for deg, fordi vi aldri har hatt dem.
- For å flytte arbeidet ditt til en annen enhet må du selv eksportere eller dele det.

Appene du installerer, leveres til Whittles innebygde visning av en **lokal forhåndsvisningsserver som kjører inne i appen** (`127.0.0.1`). Den kan ikke nås fra internett og sender ingenting noe sted.

## Hva vi samler inn

### Bruksanalyse (Google Analytics for Firebase)

Whittle bruker Google Analytics for Firebase for å forstå hvordan appen brukes samlet sett – hvilke skjermbilder folk kommer til, og om en ny versjon har ødelagt noe. Dataene er knyttet til en tilfeldig generert **appinstans-ID**, ikke til deg.

Dette registreres:

- **Skjermvisninger** – navnet på skjermbildet du går til (for eksempel «Bibliotek», «Opprett», «Innstillinger»). Kun navn på skjermbilder, aldri innholdet i appene dine.
- **Varslingshendelser** – når et kampanjevarsel fra oss mottas eller åpnes, sammen med stedet i appen det peker til.
- **Standardhendelser i Firebase** – første åpning, appoppdateringer, øktstart og øktlengde.
- **Enhets- og appkontekst** som samles inn automatisk av Firebase SDK – enhetsmodell, versjon av operativsystemet, appversjon, språk og et omtrentlig land eller område utledet fra IP-adressen din.

Vi angir **ingen** egendefinerte brukeregenskaper, og vi samler ikke inn noen annonse-ID. Whittle ber ikke om tillatelse via App Tracking Transparency på iOS, sporer deg ikke på tvers av andre apper eller nettsteder og viser ingen annonser.

### Krasjrapporter (Firebase Crashlytics)

Når Whittle krasjer eller får en intern feil, oppretter Crashlytics en rapport slik at vi kan rette feilen. En rapport inneholder stakksporingen, app- og OS-versjon, enhetens tilstand på tidspunktet for krasjet, en tilfeldig generert Crashlytics-installasjons-ID og Whittles egne nylige advarsels- og feillogglinjer som brødsmuler.

Disse brødsmulene er diagnostiske meldinger skrevet av Whittle, ikke innholdet ditt. De kan likevel nevne den interne identifikatoren eller lagringsbanen til en app du har installert, eller gjengi en feilmelding produsert av appens egen JavaScript. Vi laster aldri opp koden til appene du lager, dataene de lagrer, eller instruksjonene du skriver.

### Push-varsler (Firebase Cloud Messaging)

Hvis du tillater varsler, registrerer enheten din seg hos Firebase Cloud Messaging og mottar et **registreringstoken** fra Google, slik at vi kan sende sporadiske kunngjøringer om appen. Tokenet identifiserer en installasjon på en enhet, ikke en person; vi laster det ikke opp til noen server hos oss, og vi bygger ikke målgrupper ut fra det. Kampanjevarsler sendes til alle (eller til et bredt segment), aldri til enkeltpersoner.

Varsler som **appene du lager** planlegger, er noe annet: Det er lokale påminnelser som leveres av enhetens eget operativsystem. Ingen servere er involvert, og ingenting forlater enheten din. Du kan når som helst trekke tilbake varslingstillatelsen i systeminnstillingene.

### Slå det av

Det finnes foreløpig ingen bryter i appen for å deaktivere analyse eller krasjrapportering. Avinstallerer du Whittle, stanser alt dette. Ønsker du at data knyttet til installasjonen din skal slettes, kan du [kontakte oss](#contact) – se [Dine rettigheter](#your-rights) nedenfor for hva vi kan og ikke kan gjøre med pseudonyme data.

## Hva vi aldri samler inn

- Ikke navn, e-postadresse, telefonnummer eller konto av noe slag – det finnes ingen registrering.
- Ikke nøyaktig posisjon, kontakter, bilder, kalender eller mikrofondata.
- Ikke innholdet i appene du lager, instruksjonene du skriver, eller dataene appene dine lagrer.
- Ingen annonse-ID, ingen sporing på tvers av apper eller nettsteder, ingen annonsenettverk.
- Vi selger eller deler ikke personopplysninger, og vi bruker ikke dataene dine til å trene KI-modeller.

## Andre tjenester, og når de brukes

### KI-assistenter du velger

Whittle kan overlevere en instruksjon for å bygge en app til en tredjeparts KI-chatassistent du allerede har (for eksempel ChatGPT, Claude, Gemini, Perplexity, Copilot eller Poe), og la deg lime inn resultatet igjen. Bruker du denne arbeidsflyten, sendes instruksjonen og eventuell kode du deler, til den aktuelle tjenesten **av deg, gjennom deres app**, under **deres** vilkår og personvernerklæring. Vi driver ikke, kontrollerer ikke og mottar ingenting fra dem.

### Tilbakemeldingsskjema

«Send tilbakemelding» åpner et Google-skjema i nettleseren din. Det du skriver der – inkludert eventuelle kontaktopplysninger du velger å oppgi – sendes til oss via Google Forms og er underlagt Googles personvernerklæring. Ikke oppgi passord eller API-nøkler.

### Apper du installerer

En app du lager eller importerer, kjører i en isolert nettvisning (sandkasse) og kan sende egne nettverksforespørsler dersom koden gjør det. Whittle overvåker, videreformidler eller logger ikke denne trafikken – men kan heller ikke gå god for den. Gå gjennom kode fra en KI eller en tredjepart før du installerer den.

### Oppsummering

| Tjeneste | Når den brukes | Hva den mottar |
|---|---|---|
| Google Analytics for Firebase | Alltid, mens appen kjører | Anonyme brukshendelser, enhets-/appkontekst, omtrentlig område fra IP |
| Firebase Crashlytics | Ved krasj eller intern feil | Stakksporing, enhetens tilstand, brødsmuler fra appens logg, installasjons-ID |
| Firebase Cloud Messaging | Hvis du tillater varsler | Et registreringstoken for enheten |
| Google Forms | Bare hvis du sender tilbakemelding | Det du skriver i skjemaet |
| Eksterne KI-assistenter | Bare hvis du bruker KI-arbeidsflyten | Det du selv deler med dem |
| Google Play / Apple App Store | Ved installasjon og oppdatering av appen | Underlagt Googles og Apples egne retningslinjer |

## Hvor dataene havner, og hvor lenge

Analyse- og krasjdata behandles av **Google LLC** som vår tjenesteleverandør, på Googles infrastruktur, som kan omfatte servere utenfor landet ditt. Googles behandling er beskrevet i [Firebases personverndokumentasjon](https://firebase.google.com/support/privacy) og [Googles personvernerklæring](https://policies.google.com/privacy).

- Analysedata oppbevares i perioden som er angitt i Firebase-prosjektet vårt, i tråd med Googles standard oppbevaringstid for data om appinstanser.
- Krasjrapporter oppbevares av Crashlytics i omtrent 90 dager.
- Aggregert statistikk som ikke kan identifisere noen, kan oppbevares lenger.

Befinner du deg i EØS eller Storbritannia, er vårt behandlingsgrunnlag for innsamling av anonyme bruks- og krasjdata vår **berettigede interesse** i å holde Whittle stabil og forbedre den (personvernforordningen (GDPR) art. 6 nr. 1 bokstav f).

## Dine rettigheter {#your-rights}

Avhengig av hvor du bor, kan du ha rett til innsyn i, retting og sletting av personopplysningene dine, og til å protestere mot behandlingen av dem, samt rett til å klage til datatilsynsmyndigheten din.

Merk at alt som er beskrevet ovenfor, er **pseudonymt**: Det er knyttet til en tilfeldig installasjonsidentifikator, og vi har ingen mulighet til å koble det til deg som person. Derfor kan vi vanligvis ikke finne «dine» registreringer ut fra en e-postadresse alene. Kontakter du oss med opplysninger om installasjonen din, gjør vi det vi kan, og du kan alltid stanse all innsamling ved å avinstallere appen.

## Barns personvern

Whittle er ikke rettet mot barn under 13 år (eller tilsvarende minstealder der du bor), og vi samler ikke bevisst inn personopplysninger fra dem. Mener du at et barn har gitt oss personopplysninger, kan du kontakte oss, så sletter vi det vi kan.

## Endringer i denne erklæringen

Endres Whittles praksis for behandling av data, oppdaterer vi denne erklæringen og ikrafttredelsesdatoen før endringen tas i bruk. Vesentlige endringer vil også bli nevnt i appens versjonsmerknader.

## Kontakt {#contact}

Spørsmål om denne erklæringen, eller en forespørsel om personvern: **1008hertz@gmail.com**, eller via [støttesiden](SUPPORT.no.html) vår.
