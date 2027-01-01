# Patakaran sa Privacy

**Petsa ng bisa:** Enero 1, 2027

Whittle ang pangalan ng Zeromade bago ang bersyon 2.0.0.

*Ito ay salin na ibinigay para sa inyong kaginhawahan. Kung may pagkakaiba ito sa [bersyong Ingles](privacy.html), ang bersyong Ingles ang mananaig.*

Ang Zeromade ("ang app", "kami") ay binuo sa isang simpleng prinsipyo: **nananatili sa inyong device ang inyong gawa maliban kung ibahagi ninyo ito.** Walang mga account, walang cloud sync, at walang server namin na nakakabasa sa mga app na inyong binubuo.

Upang patuloy na gumana ang app, nangongolekta kami ng kaunting **anonimong datos tungkol sa paggamit at sa mga crash**. Ipinapaliwanag ng patakarang ito kung ano mismo ang datos na iyon, kung ano ang hindi ito, at kung sino ang tumatanggap nito.

## Ang maikling bersyon

| | |
|---|---|
| **Ang inyong mga app, ang code nila at ang datos nila** | Nananatili sa inyong device. Kung magbahagi kayo ng app gamit ang link, nagtatago kami sa loob ng 7 araw ng naka-encrypt na kopya na hindi namin nababasa. |
| **Anonimong datos ng paggamit at ng mga crash** | Kinokolekta sa pamamagitan ng Google Firebase, upang makita namin kung aling mga screen ang ginagamit at maayos ang mga crash. |
| **Mga account, pangalan, email, contact, lokasyon, ad** | Hindi kinokolekta. Walang advertising, walang pagbebenta ng datos, walang pag-profile ng user. |
| **Camera, mikropono, lokasyon** | Para lamang sa mga app na idinaragdag ninyo, at pagkatapos lamang ninyong payagan ito para sa app na iyon. Hindi kailanman ipinapadala ng Zeromade ang alinman dito sa amin o saanman. |

## Ano ang nananatili sa inyong device

Lahat ng nilikha ninyo sa Zeromade — ang mga app na inyong binuo o in-import, ang code ng mga ito (HTML, CSS, JavaScript), anumang datos na sine-save ng mga app na iyon, ang inyong library, at ang inyong mga setting — ay naka-imbak **nang lokal, sa pribadong storage ng app**. Hindi namin ito kailanman nakikita. Ang app lamang na pinili ninyong ibahagi gamit ang link ang ina-upload, at naka-encrypt ito (tingnan ang [Mga ibinahaging link](#shared-links)).

Dahil ang inyong gawa ay nasa inyong device lamang:

- Ang pagbura sa app ay nagbubura rin sa inyong mga app at sa datos ng mga ito.
- Hindi namin mababawi ang inyong datos para sa inyo, dahil hindi namin ito kailanman hinawakan.
- Upang mailipat ang inyong gawa sa ibang device, i-export o i-share ito nang kayo mismo.

Ang mga app na inyong ini-install ay inihahatid sa built-in na viewer ng Zeromade ng isang **lokal na preview server na tumatakbo sa loob ng app** (`127.0.0.1`). Hindi ito naaabot mula sa internet at wala itong ipinapadala kahit saan.

## Camera, mikropono at lokasyon {#camera-microphone-location}

Hindi kailanman ginagamit ng Zeromade mismo ang inyong camera, mikropono o lokasyon. **Ang mga app na idinaragdag ninyo** ay maaaring humingi ng mga ito sa pamamagitan ng parehong karaniwang web feature na ginagamit ng isang website, at ang Zeromade ang namamagitan:

- **Kayo ang nagpapasya, bawat app.** Sa unang beses na humingi ang isang app, tatanungin muna kayo ng Zeromade, at sasabihin kung aling app ito at kung ano ang gusto nito. Ang inyong sagot ay naaalala para sa app na iyon lamang: ang pagpayag sa isang app ay hindi kailanman nagpapapasok sa iba. Kung papayag kayo, maaaring magtanong ang inyong device nang isang beses kung puwede itong gamitin ng Zeromade mismo.
- **Habang bukas lamang ang app.** Ang lokasyon ay "habang ginagamit ang app" lamang, at hindi kailanman humihingi ang Zeromade sa inyong device ng lokasyon sa background. Kapag umalis sa screen ang isang app, pinuputol din ng Zeromade ang access nito sa camera, mikropono at lokasyon hanggang bumalik kayo rito. Habang ginagamit ng isang app ang alinman sa mga ito, may maliit na indicator sa itaas ng screen.
- **Baguhin ang inyong pasya anumang oras** sa **Mga setting → Permission Center**, sa sariling pahina ng app (pindutin nang matagal ang app, saka i-tap ang **Mga pahintulot**), o sa pag-off ng access para sa buong Zeromade sa mga setting ng inyong device.

**Hindi kailanman nagpapadala ang Zeromade ng mga larawan mula sa camera, audio mula sa mikropono o ng inyong lokasyon sa amin o kaninuman.** Ibinibigay lamang ang mga ito sa app na humingi, sa loob ng viewer ng Zeromade sa inyong device.

**Ang iniimbak ng Zeromade, sa inyong device lamang:** ang inyong sagot para sa bawat app at pahintulot (pinayagan o hindi, at kailan), at isang maikling log ng paggamit — kung kailan nagsimula at natapos ang bawat paggamit, na itinatabi ang humigit-kumulang 50 pinakahuli bawat app at pahintulot — na siyang ipinapakita ng Permission Center. Wala sa mga ito ang ipinapadala sa amin. Kapag binura ninyo ang isang app, kasama nitong mabubura ang mga sagot at log nito; kapag in-uninstall ninyo ang Zeromade, mabubura ang lahat.

**Ang app mismo ang bahala sa kung ano ang gagawin nito sa access na ibinigay ninyo.** Ang mga app na idinaragdag ninyo ay nilalaman ng third party — kayo man ang sumulat, isang AI, o may nagpadala nito sa inyo — at hindi namin sinusuri ang mga ito. Gaya ng anumang web page, ang app na pinayagan ninyo ay maaaring magpadala ng natatanggap nito sa internet kung ganoon ang ginagawa ng code nito. Payagan lamang ang mga app na pinagkakatiwalaan ninyo.

## Ano ang aming kinokolekta

### Analytics ng paggamit (Google Analytics for Firebase)

Gumagamit ang Zeromade ng Google Analytics for Firebase upang maunawaan kung paano ginagamit ang app sa kabuuan — kung aling mga screen ang naaabot ng mga tao, at kung may nasira ang isang release. Nakaugnay ito sa isang random na nabuong **app instance ID**, hindi sa inyo.

Ang itinatala:

- **Mga pagtingin sa screen** — ang pangalan ng screen na inyong pinupuntahan (halimbawa, "Aking mga App", "Bagong app", "Mga setting"). Mga pangalan lamang ng screen; hindi kailanman ang nilalaman ng inyong mga app.
- **Mga event ng notification** — kapag natanggap o binuksan ang isang campaign notification mula sa amin, kasama ang destinasyon sa loob ng app na itinuturo nito.
- **Mga karaniwang event ng Firebase** — unang pagbukas, mga update ng app, pagsisimula ng session at haba ng session.
- **Konteksto ng device at app** na awtomatikong kinokolekta ng Firebase SDK — modelo ng device, bersyon ng operating system, bersyon ng app, wika, at tinatayang bansa o rehiyon na hinango mula sa inyong IP address.

**Hindi** kami nagtatakda ng anumang custom na user property, at hindi kami nangongolekta ng advertising identifier. Hindi humihingi ang Zeromade ng pahintulot para sa App Tracking Transparency sa iOS, hindi kayo sinusubaybayan sa ibang mga app o website, at hindi ito nagpapakita ng mga ad.

### Mga ulat ng crash (Firebase Crashlytics)

Kapag nag-crash ang Zeromade o nagkaroon ng internal na error, gumagawa ang Crashlytics ng ulat upang maayos namin ito. Naglalaman ang ulat ng stack trace, bersyon ng app at ng OS, estado ng device sa oras ng crash, isang random na nabuong Crashlytics installation ID, at ang mga pinakabagong linya ng babala at error sa sariling log ng Zeromade bilang mga breadcrumb.

Ang mga breadcrumb na iyon ay mga diagnostic na mensaheng isinulat ng Zeromade, hindi ang inyong nilalaman. Gayunpaman, maaaring mabanggit sa mga ito ang internal na identifier o storage path ng isang app na inyong in-install, o maulit ang isang mensahe ng error na nilikha ng sariling JavaScript ng app na iyon. Hindi kailanman kasama sa mga ulat ng crash ang code ng mga app na inyong binubuo, ang datos na iniimbak ng mga ito, o ang mga prompt na inyong isinusulat.

### Mga push notification (Firebase Cloud Messaging)

Kung papayagan ninyo ang mga notification, magpaparehistro ang inyong device sa Firebase Cloud Messaging at makatatanggap ng **registration token** mula sa Google, upang makapagpadala kami paminsan-minsan ng mga anunsyo tungkol sa app. Tinutukoy ng token ang isang pag-install sa device, hindi ang isang tao; hindi namin ito ina-upload sa anumang server namin, at hindi kami bumubuo ng mga audience mula rito. Ang mga campaign notification ay ipinapadala sa lahat (o sa isang malawak na segment), hindi kailanman sa isang indibidwal.

Ang mga notification na iniiskedyul ng **mga app na inyong binubuo** ay ibang bagay: ang mga iyon ay mga lokal na paalala na inihahatid ng sariling operating system ng inyong device. Walang server na kasangkot at walang umaalis sa inyong device. Maaari ninyong bawiin ang pahintulot sa notification anumang oras sa mga setting ng system.

### Pag-off nito

Sa kasalukuyan, walang switch sa loob ng app para i-disable ang analytics o ang pag-uulat ng crash. Ang pag-uninstall sa Zeromade ay nagpapahinto sa lahat ng ito. Kung nais ninyong mabura ang datos na nauugnay sa inyong pag-install, [makipag-ugnayan sa amin](#contact) — tingnan ang [Inyong mga karapatan](#your-rights) sa ibaba para malaman kung ano ang magagawa at hindi namin magagawa sa pseudonymous na datos.

## Ano ang hindi namin kailanman kinokolekta

- Walang pangalan, email address, numero ng telepono, o anumang uri ng account — walang pag-sign up.
- Walang eksaktong lokasyon, mga contact, mga larawan, kalendaryo, o datos ng mikropono.
- Walang larawan mula sa camera, audio mula sa mikropono o lokasyon mula sa mga app na idinaragdag ninyo — napupunta lamang ang mga ito sa app na pinayagan ninyo (tingnan ang [Camera, mikropono at lokasyon](#camera-microphone-location)).
- Walang nilalaman ng mga app na inyong binubuo, ng mga prompt na inyong isinusulat, o ng datos na iniimbak ng inyong mga app. Naka-encrypt na dumarating sa amin ang app na ibinabahagi ninyo gamit ang link, kaya hindi namin ito nababasa (tingnan ang [Mga ibinahaging link](#shared-links)).
- Walang advertising ID, walang pagsubaybay sa iba't ibang app o site, walang ad network.
- Hindi kami nagbebenta o nagbabahagi ng personal na impormasyon, at hindi namin ginagamit ang inyong datos upang sanayin ang mga AI model.

## Ibang mga serbisyo, at kung kailan ginagamit ang mga ito

### Mga AI assistant na inyong pinipili

Maaaring ipasa ng Zeromade ang isang prompt para sa pagbuo ng app sa isang third-party na AI chat assistant na mayroon na kayo (halimbawa ChatGPT, Claude, Gemini, Perplexity, Copilot o Poe) at hayaan kayong i-paste pabalik ang resulta. Kung gagamitin ninyo ang workflow na ito, ang prompt at anumang code na inyong ibinabahagi ay ipinapadala sa serbisyong iyon **ninyo mismo, sa pamamagitan ng kanilang app**, sa ilalim ng **kanilang** mga tuntunin at patakaran sa privacy. Hindi namin pinapatakbo, kinokontrol, o tinatanggapan ng anuman ang mga ito.

### Form para sa feedback

Ang "Magpadala ng feedback" ay nagbubukas ng isang Google Form sa inyong browser. Anuman ang inyong i-type doon — kasama ang anumang detalye sa pakikipag-ugnayan na pipiliin ninyong ibigay — ay isinusumite sa amin sa pamamagitan ng Google Forms at saklaw ng patakaran sa privacy ng Google. Mangyaring huwag isama ang mga password o API key.

### Tuklasin

Kapag binuksan ninyo ang Tuklasin, dina-download ng Zeromade ang listahan ng mga handang gamiting app mula sa aming website, ang **zerobeat.space**, nang humigit-kumulang isang beses sa isang araw at hindi na hihigit pa. Kung i-preview o idagdag ninyo ang isa sa mga app na iyon, doon din ito dina-download ng Zeromade. Walang identifier ang mga download na ito at walang anumang tungkol sa inyo o sa inyong mga app. Gaya ng sa anumang website, natatanggap ng aming hosting provider na Cloudflare ang inyong IP address para maihatid ang mga file.

### Mga ibinahaging link {#shared-links}

Kapag nagbahagi kayo ng app, pipili kayo kung gagawa ng link o magpapadala ng file. Kung file ang ipapadala ninyo, walang ina-upload sa amin.

Kung pipiliin ninyong **gumawa ng link**, ine-encrypt ng Zeromade ang isang kopya ng app sa inyong device at ina-upload ito sa aming storage sa **zerobeat.space**, na pinapatakbo ng Cloudflare:

- **Ano ang laman nito:** ang code, pangalan at icon ng app. Hindi kasama ang datos na na-save ninyo sa app, pero kasama ang anumang nakasulat sa mismong code ng app.
- **Sino ang makakapagbukas nito:** sinumang may link. Bahagi ng link ang key na nagde-decrypt sa app at hindi ito kailanman ipinapadala sa aming server, kaya hindi namin nababasa ang file.
- **Gaano katagal:** awtomatikong binubura ang kopya pagkalipas ng 7 araw. Kung gusto ninyong mabura ito nang mas maaga, [makipag-ugnayan sa amin](#contact) at ibigay ang bahagi ng link bago ang **#**.
- **Ano pa ang natatanggap namin:** walang anumang tumutukoy sa inyo. Natatanggap ng Cloudflare ang inyong IP address para maihatid ang file, at ang IP address ng sinumang magbubukas ng link. Maaari din itong gamitin sandali para limitahan ang sobrang daming sunod-sunod na pag-upload.

Kung may mag-ulat sa amin ng ibinahaging app, nasa email nila ang buong link, kaya mabubuksan namin ang app na iyon para suriin.

### Mga app na inyong ini-install

Ang isang app na inyong binuo o in-import ay tumatakbo sa isang sandboxed na web view at maaaring gumawa ng sarili nitong mga network request kung gagawin iyon ng code nito. Hindi sinusubaybayan, pinapadaan sa proxy, o itinatala ng Zeromade ang trapikong iyon — ngunit hindi rin nito ito magagarantiyahan. Suriin ang code mula sa isang AI o third party bago ito i-install. Kung papayagan ninyo ang isang app na gamitin ang inyong camera, mikropono o lokasyon, ganoon din ang naaangkop sa ginagawa nito sa mga ito — tingnan ang [Camera, mikropono at lokasyon](#camera-microphone-location).

### Buod

| Serbisyo | Kailan ito ginagamit | Ano ang natatanggap nito |
|---|---|---|
| Google Analytics for Firebase | Palagi, habang tumatakbo ang app | Mga anonimong event ng paggamit, konteksto ng device/app, tinatayang rehiyon mula sa IP |
| Firebase Crashlytics | Sa isang crash o internal na error | Stack trace, estado ng device, mga breadcrumb mula sa log ng app, installation ID |
| Firebase Cloud Messaging | Kung papayagan ninyo ang mga notification | Isang registration token ng device |
| zerobeat.space (naka-host sa Cloudflare) | Kapag binuksan ninyo ang Tuklasin, o nag-preview o nagdagdag ng na-download na app | Ang inyong IP address at kung aling file ang hinihingi |
| Mga ibinahaging link sa zerobeat.space (naka-host sa Cloudflare) | Kung gagawa lamang kayo ng link para magbahagi ng app, o magbubukas ng ganoong link | Ang naka-encrypt na app, at ang IP address ng gumagawa o nagbubukas ng link |
| Google Forms | Kung magpapadala lamang kayo ng feedback | Anuman ang inyong isulat sa form |
| Mga panlabas na AI assistant | Kung gagamitin lamang ninyo ang AI workflow | Anuman ang kayo mismo ang magbahagi sa kanila |
| Google Play / Apple App Store | Pag-install at pag-update ng app | Saklaw ng sariling mga patakaran ng Google at ng Apple |

## Saan napupunta ang datos, at gaano katagal

Ang datos ng analytics at ng mga crash ay pinoproseso ng **Google LLC** bilang aming service provider, sa imprastraktura ng Google, na maaaring kabilangan ng mga server sa labas ng inyong bansa. Inilalarawan ang paghawak ng Google sa [dokumentasyon ng Firebase tungkol sa privacy](https://firebase.google.com/support/privacy) at sa [patakaran sa privacy ng Google](https://policies.google.com/privacy).

- Ang datos ng analytics ay pinananatili sa loob ng panahong itinakda sa aming Firebase project, alinsunod sa default na retention ng Google para sa datos ng app instance.
- Ang mga ulat ng crash ay pinananatili ng Crashlytics nang humigit-kumulang 90 araw.
- Ang mga app na ibinahagi gamit ang link ay iniimbak ng Cloudflare, posibleng sa mga server sa labas ng inyong bansa, at binubura pagkalipas ng 7 araw.
- Ang pinagsama-sama at hindi nagpapakilalang mga estadistika ay maaaring itago nang mas matagal.

Kung kayo ay nasa EEA o sa UK, ang aming legal na batayan para sa pagkolekta ng anonimong datos ng paggamit at ng mga crash ay ang aming **lehitimong interes** na panatilihing matatag at pagbutihin ang Zeromade (Art. 6(1)(f) GDPR). Kapag gumawa kayo ng link, iniimbak namin ang naka-encrypt na app para maibigay ang pagbabahaging hiniling ninyo (Art. 6(1)(b) GDPR).

## Inyong mga karapatan {#your-rights}

Depende sa kung saan kayo nakatira, maaaring may karapatan kayong i-access, iwasto, burahin, o tutulan ang pagproseso ng inyong personal na datos, at maghain ng reklamo sa inyong awtoridad sa proteksyon ng datos.

Pakitandaan na ang lahat ng inilarawan sa itaas ay **pseudonymous**: nakaugnay ito sa isang random na identifier ng pag-install, at wala kaming paraan upang iugnay ito sa inyo bilang isang tao, kaya kadalasan ay hindi namin mahahanap ang "inyong" mga rekord mula sa isang email address lamang. Kung makikipag-ugnayan kayo sa amin kasama ang mga detalye ng inyong pag-install, gagawin namin ang aming makakaya, at maaari ninyong ihinto anumang oras ang lahat ng pagkolekta sa pamamagitan ng pag-uninstall sa app.

## Privacy ng mga bata

Ang Zeromade ay hindi nakatuon sa mga batang wala pang 13 taong gulang (o sa katumbas na pinakamababang edad sa inyong lugar), at hindi kami sadyang nangongolekta ng personal na datos mula sa kanila. Kung naniniwala kayong nagbigay sa amin ng personal na datos ang isang bata, makipag-ugnayan sa amin at buburahin namin ang aming makakaya.

## Mga pagbabago sa patakarang ito

Kung magbabago ang mga gawi ng Zeromade sa datos, ia-update namin ang patakarang ito at ang petsa ng bisa nito bago ilabas ang pagbabago. Babanggitin din ang mahahalagang pagbabago sa release notes ng app.

## Makipag-ugnayan {#contact}

Mga tanong tungkol sa patakarang ito, o isang kahilingan tungkol sa privacy: **1008hertz@gmail.com**, o sa pamamagitan ng aming [pahina ng Suporta](support.fil.html).
