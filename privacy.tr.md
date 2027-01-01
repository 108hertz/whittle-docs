# Gizlilik Politikası

**Yürürlük tarihi:** 1 Ocak 2027

Zeromade'in adı 2.0.0 sürümünden önce Whittle'dı.

*Bu çeviri kolaylık sağlamak amacıyla sunulmaktadır. [İngilizce sürüm](privacy.html) ile arasında bir farklılık bulunması hâlinde İngilizce sürüm esas alınır.*

Zeromade ("uygulama", "biz") basit bir ilke üzerine kurulmuştur: **siz paylaşmadıkça çalışmalarınız cihazınızda kalır.** Hesap yoktur, bulut eşitlemesi yoktur ve oluşturduğunuz uygulamaları okuyabilen, bize ait hiçbir sunucu yoktur.

Uygulamanın çalışmaya devam etmesi için az miktarda **anonim kullanım ve çökme verisi** topluyoruz. Bu politika, bu verilerin tam olarak ne olduğunu, ne olmadığını ve kimlere ulaştığını açıklar.

## Kısaca

| | |
|---|---|
| **Uygulamalarınız, kodları ve verileri** | Cihazınızda kalır. Bir uygulamayı bağlantıyla paylaşırsanız, okuyamadığımız şifrelenmiş bir kopyasını 7 gün saklarız. |
| **Anonim kullanım ve çökme verileri** | Hangi ekranların kullanıldığını görebilmek ve çökmeleri giderebilmek için Google Firebase aracılığıyla toplanır. |
| **Hesaplar, adlar, e-posta, kişiler, konum, reklamlar** | Toplanmaz. Reklam yoktur, veri satışı yoktur, kullanıcı profili oluşturma yoktur. |
| **Kamera, mikrofon, konum** | Yalnızca eklediğiniz uygulamalar için ve yalnızca o uygulamaya izin verdikten sonra. Zeromade bunların hiçbirini bize ya da başka bir yere göndermez. |

## Cihazınızda kalanlar

Zeromade'de oluşturduğunuz her şey — oluşturduğunuz veya içe aktardığınız uygulamalar, bunların kodu (HTML, CSS, JavaScript), bu uygulamaların kaydettiği tüm veriler, kitaplığınız ve ayarlarınız — **yerel olarak, uygulamanın özel depolama alanında** saklanır. Bunları hiçbir zaman görmeyiz. Yalnızca bağlantıyla paylaşmayı seçtiğiniz bir uygulama, şifrelenmiş olarak karşıya yüklenir (bkz. [Paylaşılan bağlantılar](#shared-links)).

Çalışmalarınız yalnızca cihazınızda bulunduğundan:

- Uygulamayı silmek, uygulamalarınızı ve verilerini de siler.
- Verilerinizi sizin için kurtaramayız, çünkü bu veriler hiçbir zaman bizde olmamıştır.
- Çalışmalarınızı başka bir cihaza taşımak için bunları kendiniz dışa aktarmanız veya paylaşmanız gerekir.

Yüklediğiniz uygulamalar, Zeromade'in yerleşik görüntüleyicisine **uygulamanın içinde çalışan ve yalnızca yerel olan bir önizleme sunucusu** (`127.0.0.1`) tarafından sunulur. Bu sunucuya internetten erişilemez ve hiçbir yere hiçbir şey göndermez.

## Kamera, mikrofon ve konum {#camera-microphone-location}

Zeromade'in kendisi kameranızı, mikrofonunuzu veya konumunuzu hiçbir zaman kullanmaz. **Eklediğiniz uygulamalar**, herhangi bir web sitesinin kullandığı standart web özellikleriyle bunları isteyebilir; Zeromade ise araya girer:

- **Her uygulama için siz karar verirsiniz.** Bir uygulama ilk kez istediğinde Zeromade önce size sorar ve hangi uygulamanın ne istediğini belirtir. Yanıtınız yalnızca o uygulama için hatırlanır: bir uygulamaya izin vermek, başka bir uygulamaya asla erişim açmaz. İzin verirseniz cihazınız ardından Zeromade'in kendisinin bunu kullanıp kullanamayacağını bir kez sorabilir.
- **Yalnızca uygulama açıkken.** Konum yalnızca "uygulama kullanılırken" geçerlidir ve Zeromade cihazınızdan hiçbir zaman arka planda konum erişimi istemez. Bir uygulama ekrandan çıktığında Zeromade, siz ona geri dönene kadar uygulamanın kamera, mikrofon ve konum erişimini ayrıca keser. Bir uygulama bunlardan birini kullanırken ekranın üst kısmında küçük bir gösterge görünür.
- **Fikrinizi istediğiniz zaman değiştirin**: **Ayarlar → İzin Merkezi**'nden, uygulamanın kendi sayfasından (uygulamayı basılı tutun, ardından **İzinler**'e dokunun) ya da cihazınızın ayarlarında Zeromade'in tamamı için erişimi kapatarak.

**Zeromade, kameradan görüntüleri, mikrofondan sesi veya konumunuzu hiçbir zaman bize ya da başka birine göndermez.** Bunları yalnızca isteyen uygulamaya, cihazınızdaki Zeromade görüntüleyicisinin içinde iletir.

**Zeromade'in yalnızca cihazınızda sakladıkları:** her uygulama ve izin için yanıtınız (izin verilip verilmediği ve ne zaman) ve kısa bir kullanım kaydı — her kullanımın ne zaman başlayıp bittiği; uygulama ve izin başına yaklaşık son 50 kullanım tutulur. İzin Merkezi'nin gösterdiği de budur. Bunların hiçbiri bize gönderilmez. Bir uygulamayı sildiğinizde yanıtları ve kaydı da onunla birlikte silinir; Zeromade'i kaldırdığınızda her şey silinir.

**Bir uygulamanın verdiğiniz erişimle ne yapacağı o uygulamaya bağlıdır.** Eklediğiniz uygulamalar, ister kendiniz yazmış olun, ister bir yapay zekâ yazmış olsun, ister biri size göndermiş olsun, üçüncü taraf içeriktir ve biz bunları incelemeyiz. Her web sayfası gibi, erişim verdiğiniz bir uygulama da kodu böyle yapıyorsa aldıklarını internet üzerinden gönderebilir. Yalnızca güvendiğiniz uygulamalara erişim verin.

## Topladıklarımız

### Kullanım analizi (Google Analytics for Firebase)

Zeromade, uygulamanın toplu olarak nasıl kullanıldığını — kullanıcıların hangi ekranlara ulaştığını ve bir sürümün bir şeyi bozup bozmadığını — anlamak için Google Analytics for Firebase'i kullanır. Bu veriler size değil, rastgele oluşturulan bir **uygulama örneği kimliğine** bağlıdır.

Kaydedilenler:

- **Ekran görüntülemeleri** — gittiğiniz ekranın adı (örneğin "Kitaplık", "Oluştur", "Ayarlar"). Yalnızca ekran adları; uygulamalarınızın içeriği hiçbir zaman kaydedilmez.
- **Bildirim olayları** — tarafımızdan gönderilen bir kampanya bildiriminin alınması veya açılması ile birlikte, bildirimin yönlendirdiği uygulama içi hedef.
- **Standart Firebase olayları** — ilk açılış, uygulama güncellemeleri, oturum başlangıçları ve oturum süresi.
- **Cihaz ve uygulama bağlamı** — Firebase SDK'sı tarafından otomatik olarak toplanan cihaz modeli, işletim sistemi sürümü, uygulama sürümü, dil ve IP adresinizden türetilen yaklaşık ülke veya bölge.

Herhangi bir özel kullanıcı özelliği **tanımlamıyoruz** ve reklam kimliği toplamıyoruz. Zeromade, iOS'ta Uygulama İzleme Şeffaflığı (App Tracking Transparency) izni istemez, sizi diğer uygulamalar veya web siteleri genelinde izlemez ve reklam göstermez.

### Çökme raporları (Firebase Crashlytics)

Zeromade çöktüğünde veya dahili bir hatayla karşılaştığında, sorunu giderebilmemiz için Crashlytics bir rapor oluşturur. Rapor; yığın izini (stack trace), uygulama ve işletim sistemi sürümünü, çökme anındaki cihaz durumunu, rastgele oluşturulan bir Crashlytics kurulum kimliğini ve iz kayıtları (breadcrumb) olarak Zeromade'in kendi son uyarı ve hata günlüğü satırlarını içerir.

Bu iz kayıtları, sizin içeriğiniz değil, Zeromade tarafından yazılan tanılama mesajlarıdır. Ancak bunlar, yüklediğiniz bir uygulamanın dahili tanımlayıcısından veya depolama yolundan söz edebilir ya da o uygulamanın kendi JavaScript kodunun ürettiği bir hata mesajını tekrarlayabilir. Çökme raporları, oluşturduğunuz uygulamaların kodunu, bu uygulamaların depoladığı verileri veya yazdığınız istemleri hiçbir zaman içermez.

### Anlık bildirimler (Firebase Cloud Messaging)

Bildirimlere izin verirseniz, uygulamayla ilgili ara sıra duyurular gönderebilmemiz için cihazınız Firebase Cloud Messaging'e kaydolur ve Google'dan bir **kayıt belirteci** alır. Bu belirteç bir kişiyi değil, bir cihaz kurulumunu tanımlar; belirteci bize ait herhangi bir sunucuya yüklemeyiz ve bu belirteçten hedef kitleler oluşturmayız. Kampanya bildirimleri herkese (veya geniş bir kesime) gönderilir, hiçbir zaman tek bir kişiye gönderilmez.

**Oluşturduğunuz uygulamaların** planladığı bildirimler ise ayrı bir konudur: bunlar, cihazınızın kendi işletim sistemi tarafından iletilen yerel hatırlatıcılardır. Hiçbir sunucu devreye girmez ve hiçbir şey cihazınızdan çıkmaz. Bildirim iznini dilediğiniz zaman sistem ayarlarından geri alabilirsiniz.

### Kapatma

Şu anda analizi veya çökme raporlamasını devre dışı bırakmaya yarayan bir uygulama içi anahtar bulunmamaktadır. Zeromade'i kaldırmak tüm veri toplamayı durdurur. Kurulumunuzla ilişkili verilerin silinmesini istiyorsanız [bizimle iletişime geçin](#contact) — takma adlı (pseudonim) verilerle neler yapabileceğimizi ve neler yapamayacağımızı öğrenmek için aşağıdaki [Haklarınız](#your-rights) bölümüne bakın.

## Hiçbir zaman toplamadıklarımız

- Ad, e-posta adresi, telefon numarası veya herhangi bir türde hesap yoktur — kayıt olma yoktur.
- Kesin konum, kişiler, fotoğraflar, takvim veya mikrofon verisi yoktur.
- Eklediğiniz uygulamalardan kamera görüntüsü, mikrofon sesi veya konum yok — bunlar yalnızca izin verdiğiniz uygulamaya gider (bkz. [Kamera, mikrofon ve konum](#camera-microphone-location)).
- Oluşturduğunuz uygulamaların içeriği, yazdığınız istemler veya uygulamalarınızın depoladığı veriler yoktur. Bağlantıyla paylaştığınız bir uygulama bize şifrelenmiş olarak ulaşır, bu yüzden onu okuyamayız (bkz. [Paylaşılan bağlantılar](#shared-links)).
- Reklam kimliği yoktur, uygulamalar veya siteler arası izleme yoktur, reklam ağı yoktur.
- Kişisel bilgileri satmayız veya paylaşmayız ve verilerinizi yapay zekâ modellerini eğitmek için kullanmayız.

## Diğer hizmetler ve ne zaman kullanıldıkları

### Seçtiğiniz yapay zekâ asistanları

Zeromade, uygulama oluşturma istemini halihazırda kullandığınız üçüncü taraf bir yapay zekâ sohbet asistanına (örneğin ChatGPT, Claude, Gemini, Perplexity, Copilot veya Poe) aktarabilir ve sonucu geri yapıştırmanıza olanak tanır. Bu iş akışını kullanırsanız, istem ve paylaştığınız tüm kodlar o hizmete **sizin tarafınızdan, o hizmetin uygulaması aracılığıyla** ve **o hizmetin** koşulları ile gizlilik politikası kapsamında gönderilir. Bu hizmetleri işletmeyiz, kontrol etmeyiz ve onlardan hiçbir şey almayız.

### Geri bildirim formu

"Geri bildirim gönder", tarayıcınızda bir Google Form açar. Oraya yazdığınız her şey — vermeyi seçtiğiniz iletişim bilgileri de dahil — Google Forms aracılığıyla bize iletilir ve Google'ın gizlilik politikasına tabidir. Lütfen parola veya API anahtarı eklemeyin.

### Keşfet

Keşfet'i açtığınızda Zeromade, hazır uygulamaların listesini web sitemiz **zerobeat.space** üzerinden, günde en fazla yaklaşık bir kez indirir. Bu uygulamalardan birini önizler veya eklerseniz Zeromade onu da oradan indirir. Bu indirmeler herhangi bir tanımlayıcı ya da siz veya uygulamalarınız hakkında bilgi içermez. Her web sitesinde olduğu gibi, barındırma sağlayıcımız Cloudflare dosyaları iletmek için IP adresinizi alır.

### Paylaşılan bağlantılar {#shared-links}

Bir uygulamayı paylaşırken bağlantı oluşturmak ile dosya göndermek arasında seçim yaparsınız. Dosya gönderirseniz bize hiçbir şey yüklenmez.

**Bağlantı oluşturmayı** seçerseniz Zeromade, uygulamanın bir kopyasını cihazınızda şifreler ve Cloudflare tarafından işletilen **zerobeat.space** üzerindeki depolama alanımıza yükler:

- **İçinde ne var:** uygulamanın kodu, adı ve simgesi. Uygulamaya kaydettiğiniz veriler dahil değildir, ancak uygulamanın kendi kodunda yazılı olan her şey dahildir.
- **Kim açabilir:** bağlantıya sahip olan herkes. Uygulamanın şifresini çözen anahtar bağlantının bir parçasıdır ve sunucumuza hiçbir zaman gönderilmez; bu yüzden dosyayı okuyamayız.
- **Ne kadar süre:** kopya 7 gün sonra otomatik olarak silinir. Daha erken silinmesini isterseniz, bağlantının **#** işaretinden önceki kısmıyla [bize ulaşın](#contact).
- **Başka ne alırız:** kimliğinizi belirten hiçbir şey. Cloudflare, dosyayı iletmek için IP adresinizi ve bağlantıyı açan herkesin IP adresini alır. Bu adres, art arda çok fazla yüklemeyi sınırlamak için de kısa süreliğine kullanılabilir.

Biri paylaşılan bir uygulamayı bize bildirirse e-postası bağlantının tamamını içerir; böylece o uygulamayı incelemek için açabiliriz.

### Yüklediğiniz uygulamalar

Oluşturduğunuz veya içe aktardığınız bir uygulama, korumalı alanda (sandbox) çalışan bir web görünümünde yürütülür ve kodu bunu gerektiriyorsa kendi ağ isteklerini yapabilir. Zeromade bu trafiği izlemez, bir ara sunucu üzerinden geçirmez veya günlüğe kaydetmez — ancak bu trafiğin güvenilirliğine de kefil olamaz. Yapay zekâdan veya üçüncü bir taraftan gelen kodu yüklemeden önce inceleyin. Bir uygulamanın kameranızı, mikrofonunuzu veya konumunuzu kullanmasına izin verirseniz, bunlarla ne yaptığı için de aynısı geçerlidir — bkz. [Kamera, mikrofon ve konum](#camera-microphone-location).

### Özet

| Hizmet | Ne zaman kullanılır | Ne alır |
|---|---|---|
| Google Analytics for Firebase | Her zaman, uygulama çalışırken | Anonim kullanım olayları, cihaz/uygulama bağlamı, IP'den türetilen yaklaşık bölge |
| Firebase Crashlytics | Bir çökme veya dahili hata olduğunda | Yığın izi, cihaz durumu, uygulama günlüğü iz kayıtları, kurulum kimliği |
| Firebase Cloud Messaging | Bildirimlere izin verirseniz | Bir cihaz kayıt belirteci |
| zerobeat.space (Cloudflare üzerinde barındırılır) | Keşfet'i açtığınızda veya indirilen bir uygulamayı önizlediğinizde ya da eklediğinizde | IP adresiniz ve hangi dosyanın istendiği |
| zerobeat.space üzerindeki paylaşılan bağlantılar (Cloudflare üzerinde barındırılır) | Yalnızca bir uygulamayı paylaşmak için bağlantı oluşturursanız veya böyle bir bağlantıyı açarsanız | Şifrelenmiş uygulama ve bağlantıyı oluşturan veya açan kişinin IP adresi |
| Google Forms | Yalnızca geri bildirim gönderirseniz | Forma yazdığınız her şey |
| Harici yapay zekâ asistanları | Yalnızca yapay zekâ iş akışını kullanırsanız | Onlarla bizzat sizin paylaştığınız her şey |
| Google Play / Apple App Store | Uygulamanın yüklenmesi ve güncellenmesi | Google'ın ve Apple'ın kendi politikalarına tabidir |

## Verilerin nereye gittiği ve ne kadar süre saklandığı

Analiz ve çökme verileri, hizmet sağlayıcımız olarak **Google LLC** tarafından, ülkeniz dışındaki sunucuları da içerebilen Google altyapısında işlenir. Google'ın verileri nasıl işlediği [Firebase gizlilik belgelerinde](https://firebase.google.com/support/privacy) ve [Google'ın gizlilik politikasında](https://policies.google.com/privacy) açıklanmaktadır.

- Analiz verileri, Google'ın uygulama örneği verileri için varsayılan saklama süresine uygun olarak, Firebase projemizde belirlenen süre boyunca saklanır.
- Çökme raporları Crashlytics tarafından yaklaşık 90 gün boyunca saklanır.
- Bağlantıyla paylaşılan uygulamalar Cloudflare tarafından, muhtemelen ülkeniz dışındaki sunucularda saklanır ve 7 gün sonra silinir.
- Toplulaştırılmış ve kimlik belirlemeyen istatistikler daha uzun süre saklanabilir.

AEA'da (Avrupa Ekonomik Alanı) veya Birleşik Krallık'ta bulunuyorsanız, anonim kullanım ve çökme verilerini toplamamızın hukuki dayanağı, Zeromade'i istikrarlı tutma ve geliştirme konusundaki **meşru menfaatimizdir** (GDPR Madde 6(1)(f)). Bağlantı oluşturduğunuzda, istediğiniz paylaşımı sağlamak için şifrelenmiş uygulamayı saklarız (GDPR Madde 6(1)(b)).

## Haklarınız {#your-rights}

Yaşadığınız yere bağlı olarak, kişisel verilerinize erişme, bunları düzeltme, silme veya işlenmesine itiraz etme ve veri koruma otoritenize şikâyette bulunma hakkına sahip olabilirsiniz.

Lütfen yukarıda açıklanan her şeyin **takma adlı (pseudonim)** olduğunu unutmayın: bu veriler rastgele bir kurulum tanımlayıcısına bağlıdır ve bunları kişi olarak sizinle ilişkilendirmemizin hiçbir yolu yoktur; bu nedenle genellikle yalnızca bir e-posta adresinden yola çıkarak "sizin" kayıtlarınızı bulamayız. Kurulumunuzun ayrıntılarıyla bizimle iletişime geçerseniz elimizden geleni yaparız; ayrıca uygulamayı kaldırarak tüm veri toplamayı her zaman durdurabilirsiniz.

## Çocukların gizliliği

Zeromade, 13 yaşın (veya yaşadığınız yerdeki eşdeğer asgari yaşın) altındaki çocuklara yönelik değildir ve bu çocuklardan bilerek kişisel veri toplamayız. Bir çocuğun bize kişisel veri sağladığını düşünüyorsanız bizimle iletişime geçin; silebildiğimiz her şeyi sileriz.

## Bu politikadaki değişiklikler

Zeromade'in veri uygulamaları değişirse, değişiklik yayına girmeden önce bu politikayı ve yürürlük tarihini güncelleriz. Önemli değişiklikler ayrıca uygulamanın sürüm notlarında da belirtilir.

## İletişim {#contact}

Bu politikayla ilgili sorular veya gizlilikle ilgili talepler için: **1008hertz@gmail.com** ya da [Destek sayfamız](support.tr.html) aracılığıyla.
