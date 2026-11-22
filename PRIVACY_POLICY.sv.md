# Integritetspolicy

**Gäller från:** 30 juli 2026

*Detta är en översättning som tillhandahålls för din bekvämlighet. Om den skiljer sig från den [engelska versionen](PRIVACY_POLICY.html) har den engelska versionen företräde.*

Whittle (”appen”, ”vi”) bygger på en enkel princip: **ditt arbete stannar på din enhet.** Det finns inga konton, ingen molnsynkronisering och inga servrar hos oss som någonsin ser de appar du bygger.

För att appen ska fungera samlar vi in en liten mängd **anonym användnings- och kraschdata**. Den här policyn förklarar exakt vad det är, vad det inte är och vem som tar emot den.

## I korthet

| | |
|---|---|
| **Dina appar, deras kod och deras data** | Stannar på din enhet. Vi tar aldrig emot dem. |
| **Anonym användnings- och kraschdata** | Samlas in via Google Firebase, så att vi kan se vilka skärmar som används och åtgärda krascher. |
| **Konton, namn, e-post, kontakter, plats, annonser** | Samlas inte in. Ingen reklam, ingen försäljning av data, ingen profilering av användare. |

## Det som stannar på din enhet

Allt du skapar i Whittle – de appar du bygger eller importerar, deras kod (HTML, CSS, JavaScript), all data som dessa appar sparar, ditt bibliotek och dina inställningar – lagras **lokalt, i appens privata lagringsutrymme**. Vi ser det aldrig, och det laddas aldrig upp.

Eftersom ditt arbete bara finns på din enhet gäller följande:

- Om du raderar appen raderas dina appar och deras data.
- Vi kan inte återställa dina data åt dig, eftersom vi aldrig har haft dem.
- Om du vill flytta ditt arbete till en annan enhet får du exportera eller dela det själv.

De appar du installerar levereras till Whittles inbyggda visare av en **lokal förhandsgranskningsserver som körs inuti appen** (`127.0.0.1`). Den går inte att nå från internet och skickar ingenting någonstans.

## Vad vi samlar in

### Användningsanalys (Google Analytics for Firebase)

Whittle använder Google Analytics for Firebase för att på aggregerad nivå förstå hur appen används – vilka skärmar användare når och om en version har förstört något. Uppgifterna är knutna till ett slumpmässigt genererat **app-instans-ID**, inte till dig.

Följande registreras:

- **Skärmvisningar** – namnet på den skärm du navigerar till (till exempel ”Bibliotek”, ”Skapa”, ”Inställningar”). Endast skärmnamn, aldrig innehållet i dina appar.
- **Notishändelser** – när en kampanjnotis från oss tas emot eller öppnas, tillsammans med det mål i appen som den pekar på.
- **Standardhändelser i Firebase** – första öppning, appuppdateringar, sessionsstarter och sessionslängd.
- **Enhets- och appkontext** som samlas in automatiskt av Firebase SDK – enhetsmodell, operativsystemversion, appversion, språk samt ett ungefärligt land eller en ungefärlig region som härleds från din IP-adress.

Vi anger **inga** anpassade användaregenskaper och samlar inte in någon annonsidentifierare. Whittle ber inte om behörighet för App Tracking Transparency på iOS, spårar dig inte i andra appar eller på andra webbplatser och visar inga annonser.

### Kraschrapporter (Firebase Crashlytics)

När Whittle kraschar eller drabbas av ett internt fel skapar Crashlytics en rapport så att vi kan åtgärda felet. En rapport innehåller stackspårningen, app- och OS-versionen, enhetens tillstånd vid kraschen, ett slumpmässigt genererat installations-ID för Crashlytics samt Whittles egna senaste varnings- och felloggrader som spårpunkter (breadcrumbs).

Dessa spårpunkter är diagnostiska meddelanden som skrivits av Whittle, inte ditt innehåll. De kan dock nämna den interna identifieraren eller lagringssökvägen för en app du har installerat, eller återge ett felmeddelande som genererats av den appens egen JavaScript. Vi laddar aldrig upp koden till de appar du bygger, de data de lagrar eller de prompter du skriver.

### Pushnotiser (Firebase Cloud Messaging)

Om du tillåter notiser registreras din enhet hos Firebase Cloud Messaging och får en **registreringstoken** från Google, så att vi kan skicka enstaka meddelanden om appen. Token identifierar en installation på en enhet, inte en person. Vi laddar inte upp den till någon server hos oss och bygger inga målgrupper utifrån den. Kampanjnotiser skickas till alla (eller till ett brett segment), aldrig till en enskild person.

Notiser som **appar du bygger** schemalägger är något annat: det är lokala påminnelser som levereras av enhetens eget operativsystem. Inga servrar är inblandade och ingenting lämnar din enhet. Du kan när som helst återkalla behörigheten för notiser i systeminställningarna.

### Stänga av insamlingen

Det finns för närvarande inget reglage i appen för att inaktivera analys eller kraschrapportering. Om du avinstallerar Whittle upphör all insamling. Om du vill att data som är kopplade till din installation ska raderas kan du [kontakta oss](#contact) – se [Dina rättigheter](#your-rights) nedan för vad vi kan och inte kan göra med pseudonyma data.

## Vad vi aldrig samlar in

- Inget namn, ingen e-postadress, inget telefonnummer och inget konto av något slag – det finns ingen registrering.
- Ingen exakt plats och inga uppgifter från kontakter, foton, kalender eller mikrofon.
- Inget innehåll från de appar du bygger, de prompter du skriver eller de data dina appar lagrar.
- Inget annons-ID, ingen spårning mellan appar eller webbplatser, inga annonsnätverk.
- Vi säljer eller delar inte personuppgifter, och vi använder inte dina data för att träna AI-modeller.

## Andra tjänster och när de används

### AI-assistenter som du väljer

Whittle kan lämna över en prompt för att bygga en app till en AI-chattassistent från tredje part som du redan har (till exempel ChatGPT, Claude, Gemini, Perplexity, Copilot eller Poe) och låta dig klistra in resultatet igen. Om du använder detta arbetsflöde skickas prompten och all kod du delar till den tjänsten **av dig, via dess app**, enligt **dess** villkor och integritetspolicy. Vi driver inte, kontrollerar inte och tar inte emot något från dessa tjänster.

### Feedbackformulär

”Skicka feedback” öppnar ett Google-formulär i din webbläsare. Allt du skriver där – inklusive eventuella kontaktuppgifter du väljer att lämna – skickas till oss via Google Forms och omfattas av Googles integritetspolicy. Ange inga lösenord eller API-nycklar.

### Appar du installerar

En app som du bygger eller importerar körs i en sandlådad webbvy och kan göra egna nätverksanrop om dess kod gör det. Whittle övervakar, vidarebefordrar eller loggar inte den trafiken – men kan inte heller gå i god för den. Granska kod från en AI eller en tredje part innan du installerar den.

### Sammanfattning

| Tjänst | När den används | Vad den tar emot |
|---|---|---|
| Google Analytics for Firebase | Alltid, medan appen körs | Anonyma användningshändelser, enhets- och appkontext, ungefärlig region utifrån IP-adress |
| Firebase Crashlytics | Vid en krasch eller ett internt fel | Stackspårning, enhetens tillstånd, spårpunkter från appens logg, installations-ID |
| Firebase Cloud Messaging | Om du tillåter notiser | En registreringstoken för enheten |
| Google Forms | Endast om du skickar feedback | Det du skriver i formuläret |
| Externa AI-assistenter | Endast om du använder AI-arbetsflödet | Det du själv delar med dem |
| Google Play / Apple App Store | Vid installation och uppdatering av appen | Omfattas av Googles respektive Apples egna policyer |

## Vart data tar vägen och hur länge de sparas

Analys- och kraschdata behandlas av **Google LLC** som vår tjänsteleverantör, på Googles infrastruktur, vilket kan omfatta servrar utanför ditt land. Hur Google hanterar uppgifterna beskrivs i [Firebase dokumentation om integritet](https://firebase.google.com/support/privacy) och i [Googles integritetspolicy](https://policies.google.com/privacy).

- Analysdata sparas under den period som har angetts för vårt Firebase-projekt, i enlighet med Googles standardlagringstid för data om appinstanser.
- Kraschrapporter sparas av Crashlytics i cirka 90 dagar.
- Aggregerad statistik som inte identifierar någon kan sparas längre.

Om du befinner dig inom EES eller i Storbritannien är vår rättsliga grund för att samla in anonym användnings- och kraschdata vårt **berättigade intresse** av att hålla Whittle stabil och förbättra appen (Art. 6(1)(f) GDPR).

## Dina rättigheter {#your-rights}

Beroende på var du bor kan du ha rätt att få tillgång till, rätta, radera eller invända mot behandlingen av dina personuppgifter, samt att lämna in ett klagomål till din dataskyddsmyndighet.

Observera att allt som beskrivs ovan är **pseudonymt**: det är knutet till en slumpmässig installationsidentifierare, och vi har inget sätt att koppla det till dig som person. Därför kan vi oftast inte hitta ”dina” uppgifter enbart utifrån en e-postadress. Om du kontaktar oss med uppgifter om din installation gör vi vad vi kan, och du kan alltid stoppa all insamling genom att avinstallera appen.

## Barns integritet

Whittle riktar sig inte till barn under 13 år (eller motsvarande lägsta ålder där du bor), och vi samlar inte medvetet in personuppgifter från dem. Om du tror att ett barn har lämnat personuppgifter till oss, kontakta oss så raderar vi det vi kan.

## Ändringar i denna policy

Om Whittles hantering av data ändras uppdaterar vi den här policyn och dess giltighetsdatum innan ändringen lanseras. Väsentliga ändringar anges även i appens versionsinformation.

## Kontakt {#contact}

Frågor om den här policyn eller en begäran som rör integritet: **1008hertz@gmail.com**, eller via vår [supportsida](SUPPORT.sv.html).
