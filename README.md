<h1 align="center">📚 Soru Takip</h1>
<p align="center"><b>YKS'ye hazırlanan öğrenciler ve velileri için çalışma takip, analiz ve AI koç platformu</b></p>

<p align="center">
  <a href="https://sorutakip.online"><img src="https://img.shields.io/badge/canlı-sorutakip.online-7c3aed?style=flat-square" /></a>
  <img src="https://img.shields.io/badge/Next.js-16-000?style=flat-square&logo=nextdotjs" />
  <img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20RLS-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude%20API-AI%20Koç-D97757?style=flat-square&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/PWA-offline--first-5A0FC8?style=flat-square&logo=pwa" />
  <img src="https://img.shields.io/badge/iOS-SwiftUI%20·%20App%20Store%20yakında-000000?style=flat-square&logo=apple&logoColor=white" />
</p>

> **EN:** Soru Takip is a live study-tracking platform for Turkish university entrance exam (YKS) candidates. Students log daily questions by subject and topic. An AI coach turns that data into weekly analyses and plans, and parents follow progress from their own panel. A native SwiftUI iOS app with App Store subscriptions is being prepared for release. Built and run solo, from product design to payments, security and compliance (KVKK).

🌐 **Canlı:** [sorutakip.online](https://sorutakip.online) · 🔐 [KVKK Aydınlatma Metni](https://sorutakip.online/kvkk)

> ℹ️ Bu depo projenin **Ekim 2026** tarihli vitrinidir: veritabanı şeması ve mimariyi gösteren seçilmiş dosyalar içerir. Ürün aktif olarak geliştiriliyor ve tam kaynak kod özel bir depoda tutuluyor. Aşağıdaki açıklamalar ürünün güncel halini anlatır.

> 📱 **Aralık 2026:** Web sürümü yayında ve ücretsiz plan açık. Ürünün ana hedefi artık SwiftUI ile yazılan **iOS uygulaması**: App Store'da yayınlanmak üzere hazırlanıyor, ücretli plan yalnızca uygulama içi abonelikle sunulacak. Android sonra gelecek.

---

## Neyi çözüyor?

YKS öğrencisi her gün yüzlerce soru çözüyor ama nerede iyi, nerede geride olduğunu göremiyor. Velisi de "bugün çalıştı mı?" sorusunun cevabını bilmiyor. Soru Takip bu iki sorunu birlikte çözüyor:

- **Öğrenci için:** 30 saniyede günlük kayıt, konu bazlı başarı oranı, net gelişimi grafikleri, AI koçtan "bugün ne çalışmalıyım?" önerisi
- **Veli için:** Veli paneli (ücretsiz planda haftalık özet, Premium'da tam panel ve pazar e-posta raporu), çalışma ısı haritası, öğrenciye motivasyon mesajı
- **Hedef için:** 40.000+ YÖKATLAS kaydıyla sıralamaya göre "yeterli / sınırda" üniversite önerileri

## Son güncellemeler

- **Ekim 2026:** Tanıtım ana sayfası; veli panelinde deneme sonuçları ve hedefe kalan net; konu takibi, aralıklı tekrar ve AI pratik soruları; AI maliyet takibi ve bütçe tavanı; veritabanının AB'ye (Frankfurt) taşınması; gece yedeği ve sabah sağlık kontrolü; güvenlik sıkılaştırmaları (AI istek kilidi, fail-closed kontroller, ödeme durumu doğrulaması); sinematik yeni arayüz (ana sayfa ve uygulama içi sayfalar, yapay zekâyla üretilmiş video bölümleri, tema uyumlu e-postalar ve paylaşım görseli); 3 aylık ve yıllık Premium paketleri; bağımlılık güvenlik güncellemeleri
- **Kasım 2026:** Hata defteri v2 (hata nedeni etiketi, çözümden önce kademeli ipucu, zaman ağırlıklı konu ustalığı); seri dondurma ve günde tek sabah bildirimi; MEBİ ulusal deneme kısayolu; fotoğraftan çözümde önbellek ve haftalık raporlarda toplu (Batch) AI işleme; AI yanıtlarında kriz işaretine destek kartı; güvenlik sıkılaştırmaları (sıkı CSP, dış CDN'siz ikonlar, çıkışta cihaz verisi temizliği, push abonelik doğrulaması, site geneli günlük AI harcama tavanı, veritabanı rol yetkilerinin daraltılması); herkese açık sayfalarda tarayıcı trafiği için kaynak yönetimi; yeni plan yapısı (ücretsiz planda AI özellikleri için deneme hakları, veli panelinde haftalık özet; tam panel ve geçmiş Premium'da); Veri Gir'de kaydedilmemiş dersler için cihazda taslak ve sayfadan çıkış uyarısı; veliye imzalı onay bağlantısıyla açık rıza akışı; sosyal medyadan gelenler için telefona özel karşılama sayfası ve kişisel veri içermeyen kayıt hunisi ölçümü; e-posta gönderim kotası koruması (kritik e-postalara ayrılmış pay, günlük hatırlatmada önce push bildirimi); haftalık "Bu hafta zorlandığın 3 konu" kartı ve e-posta bölümü, hata defterinde otomatik konu etiketleme; herkese açık bölüm sayfalarında YÖK verisinden hesaplanan sıra dağılımı, şehir özeti, sık sorulan sorular ve benzer bölümler; güvenlik sıkılaştırmaları (kayıt ve girişte CAPTCHA, oturumlu sayfalarda nonce tabanlı CSP, veli çıkışında tüm cihazlarda oturum kapatma, veritabanı yazmalarında aralık ve uzunluk kısıtları, hata izlemede kişisel veri toplamanın kapatılması); AI istemlerinden öğrenci adının tamamen çıkarılması; Premium'un App Store ve Google Play uygulamalarına taşınması için sitede ödemenin kapatılması (ücretsiz plan aynen sürüyor); sitedeki öğrenci özelliklerinin tamamını ve veli panelini kapsayan SwiftUI iOS uygulaması; StoreKit 2 abonelikleri ve sunucuda Apple imzalı işlem doğrulaması; deneme sonuç belgesinin fotoğrafından net okuma; branş denemesi ve Kitaplarım (kaynak kitap takibi, veli panelinde de görünür); kayıt ve şifre işlemlerinde sızdırılmış şifre kontrolü; haftalık raporda süren haftanın geçen haftanın aynı günleriyle kıyaslanması; hesap ayarlarında e-posta hatırlatmalarını açıp kapatma
- **Aralık 2026:** Ana sayfa iPhone uygulamasını öne çıkaracak şekilde yenilendi (uygulamadaki özellikleri anlatan tanıtım bölümü, mağaza bağlantıları "yakında"; sitede ücretsiz kayıt açık); günlük kayıt silindiğinde çalışma serisi veritabanı tetikleyicisiyle önceki haline dönüyor; kod tabanında ESLint hatalarının sıfırlanması; veli kendi hesabını şifresini yeniden doğrulayarak silebiliyor (site ve iOS uygulaması); App Store ödeme doğrulamasında güvenlik sıkılaştırmaları; iOS uygulamasının mağaza metinleri ve ekran görüntüleri hazırlandı; yapay zekâ izninin aydınlatma metninden ayrılması (isteğe bağlı, sunucuda saklanan, sonradan kapatılabilen izin); yapay zekâ yanıtlarının altında uyarı ve "Sorunlu yanıtı bildir" bağlantısı, öğrenciye giden yanıtlar için yaşa uygunluk kuralları; kayıtta en küçük yaş 13; fotoğraftan soru çözümünde cevap ile çözüm arasında tutarlılık kontrolü; iOS uygulamasında açık/koyu tema; haftalık öğrenci ve veli raporlarında kayıtlar sayfa sayfa okunuyor, okuma hatasında eksik veriyle rapor yazılmıyor ve sonraki çalışmada yeniden deneniyor; çevrimdışı kuyruğa yalnızca gereken alanlar yazılıyor ve elle seçilen ders/konu korunuyor; hata defterinde AI çözümden emin değilse kayda sabit uyarı ekleniyor; hata izlemede referer başlığı da toplanmıyor; App Store'da plan değişikliği (aylıktan yıllığa) bildirimleri işleniyor ve iadede yalnızca iade edilen paketin süresi düşüyor; iOS uygulamasının App Store Connect kaydı, abonelik ürünleri, gizlilik beyanı ve yaş derecelendirmesi tamamlandı
- **Yolda:** LGS (7–8. sınıf) modu geliştirme aşamasında

## Özellikler

| Alan | Neler var |
|---|---|
| 📝 **Takip** | TYT/AYT ders ve konu bazlı D/Y/B kaydı (kaydedilmemiş dersler cihazda taslak olarak korunuyor), deneme takibi (genel ve branş denemesi, MEBİ ulusal denemeleri için hazır kısayol, sonuç belgesinin fotoğrafından net okuma), Kitaplarım (kaynak kitap ilerlemesi), haftalık hedef, çalışma takvimi, Pomodoro |
| 📊 **Analiz** | Haftalık ve 30 günlük net grafikleri, geçen haftayla karşılaştırma, paylaşılabilir PNG rapor kartı |
| 🤖 **AI Koç** | Konu analizi, deneme yorumu, haftalık çalışma planı, günlük öneri, hata nedeni dağılımına göre yorum (Claude API) |
| 📕 **Hata Defteri** | Yanlış sorunun fotoğrafı, AI ile çözüm, ders/konu/zorluk tespiti ve güven skoru (AI emin değilse kayda uyarı düşülüyor); hata nedeni etiketi (Bilgi · İşlem · Dikkat · Süre · Okuma; AI önerir, öğrenci tek dokunuşla değiştirir) ve neden dağılımı; çözümden önce tek tek açılan 3 kademeli ipucu (kavram → strateji → ilk adım); FSRS ile aralıklı tekrar ("Bugün tekrar et" listesi), ipucu kullanımı tekrar aralığına yansıyor; konusu resmi listede olmayan hatalara soru metninden otomatik konu etiketi (düşük güvenli tahminler kullanılmıyor) |
| 🧠 **Konu Takibi** | TYT/AYT konu listesi, zaman ağırlıklı konu ustalığı (Beta-Binomial; az soru çözülen konu da değerlendiriliyor), Zayıf / Gelişiyor / Sağlam bantları, en zayıf konular; haftalık raporda "Bu hafta zorlandığın 3 konu" kartı (yanlış/boş sayıları ve geçen haftayla karşılaştırma kodda hesaplanıyor, AI her konu için neden ve görev öneriyor; aynı bölüm haftalık e-postada) |
| ✏️ **Pratik Soru** | Yanlış yapılan konudan YKS formatında (5 şık) AI soruları; her soru ayrı bir model çağrısıyla bağımsız doğrulanıyor |
| 🎯 **Üniversite** | YÖKATLAS 2025 + 2026 verisi, başarı sırasına göre eşleşen programlar, hedef bölüme kalan net; herkese açık bölüm/program sayfaları ve puan hesaplayıcı; bölüm sayfalarında veriden hesaplanan sıra dağılımı, en çok programın olduğu şehirler, sık sorulan sorular ve benzer bölümlere bağlantılar |
| 👨‍👩‍👦 **Veli Paneli** | E-posta daveti, haftalık özet (ücretsiz); 30 günlük grafikler, geçmiş haftalar, tüm denemeler ve hedef analizi Premium'da (kısıt sunucuda uygulanıyor); haftalık rapor, ısı haritası, deneme sonuçları, kitap ilerlemesi, sınava kalan gün ve hedefe kalan net, mesaj gönderme; 3-5 gün kayıt girilmezse veliye nazik hatırlatma e-postası; veli kendi hesabını panelden silebiliyor |
| 🔥 **Motivasyon** | Duolingo tarzı seri (streak) ve seri dondurma hakkı (her 7 günde 1, en fazla 2; kayıt silinirse seri veritabanında geri alınıyor), kilometre taşları, günde tek sabah bildirimi (tekrar bekleyen hatalar ve günün odağı), push bildirimleri, paylaşılabilir haftalık başarı kartı (story formatı), "arkadaşını getir" |
| 📱 **Karşılama** | Sosyal medyadan gelenler için telefona özel tek ekranlık karşılama sayfası: örnek zayıf konu görünümü, tek "Ücretsiz başla" düğmesi ve kayıtta neler istendiğini (18 yaş altında veli e-postası, kart istenmemesi) önceden anlatan kutu |
| 📲 **iOS uygulaması** | SwiftUI ile yazıldı, harici paket yok (URLSession, Keychain); sitedeki öğrenci özelliklerinin tamamı ve veli paneli; StoreKit 2 ile aylık ve yıllık abonelik ile "YKS'ye kadar" paketi; açık/koyu tema (Sistem / Açık / Koyu seçimi); yalnızca iPhone; arayüz akışları Maestro ile test ediliyor. Mağaza metinleri, ekran görüntüleri, abonelik ürünleri ve gizlilik beyanı App Store Connect'e girildi; App Store'da yayınlanmak üzere hazırlanıyor |
| 💎 **Premium · Yakında** | Ücretli plan App Store ve Google Play uygulamalarıyla gelecek; sitede ödeme şimdilik kapalı ve sayfalarda "yakında" karşılaştırması gösteriliyor. Ücretsiz plan aynen sürüyor: AI koç, soru çözümü ve pratik soru için tek seferlik deneme hakları, veli panelinde haftalık özet |
| 🎬 **Tasarım** | Sinematik arayüz (koyu-sıcak tonlar, serif başlıklar); ana sayfada yapay zekâyla (Google Veo) üretilmiş döngü videoları: yalnızca geniş ekranda ve bölüm görünürken yüklenir, telefonda sabit kare gösterilir |
| 📴 **Offline** | Telefona uygulama olarak yüklenebilen PWA; internet yokken kayıtlar kuyruğa alınıp bağlantı gelince gönderiliyor |

## Mimari

```mermaid
flowchart LR
  subgraph İstemci
    O[Öğrenci<br/>PWA]
    I[iOS uygulaması<br/>SwiftUI]
    V[Veli paneli]
  end

  subgraph Vercel["Vercel · Next.js 16"]
    P[Proxy<br/>oturum kontrolü]
    API[Route handler'lar<br/>AI · ödeme · veli · push]
  end

  subgraph Supabase
    DB[(PostgreSQL<br/>RLS + trigger'lar)]
    AUTH[Auth]
    ST[Özel depolama<br/>imzalı URL]
  end

  O --> P --> API
  I -- Bearer jeton --> API
  I -- RLS ile doğrudan --> DB
  V --> P
  O -- RLS ile doğrudan --> DB
  API --> DB
  API --> AUTH
  API --> ST
  API --> CL[Claude API]
  API --> R[(Upstash Redis<br/>rate limit · AI kotası)]
  API --> RS[Resend e-posta]
  API --> AP[App Store<br/>işlem doğrulama]
  RW[Railway · Python<br/>YÖKATLAS güncelleyici] --> DB
  CR[Vercel Cron<br/>hatırlatma · haftalık rapor · ödeme kontrolü] --> API
  API -. hatalar .-> SE[Sentry EU]
  GA[GitHub Actions<br/>gece yedeği · sağlık kontrolü] --> DB
```

## Teknik öne çıkanlar

**Güvenlik**
- Her tabloda Row Level Security: öğrenci yalnızca kendi verisine erişir, kimlik `auth.uid()` üzerinden çözülür
- Sunucu tarafında kimlik: API'ler öğrenci kimliğini istek gövdesinden değil oturumdan alır (IDOR koruması)
- Veli oturumu HMAC imzalı, `httpOnly` çerezle sunucuda doğrulanıyor; oturum sürümlü olduğu için çıkış yapılınca o veliye ait tüm cihazlardaki oturumlar kapanıyor
- Kayıt, giriş ve şifre belirlemede sızdırılmış şifre kontrolü (HaveIBeenPwned; k-anonimlik, şifrenin kendisi gönderilmez)
- Kayıt, giriş, şifre sıfırlama ve şifre değiştirmede Cloudflare Turnstile CAPTCHA (iOS uygulamasında da aynı doğrulama); kimlik doğrulama hataları kullanıcıya teknik ayrıntı içermeyen Türkçe mesajlarla gösteriliyor
- Proxy, oturumu imzası doğrulanmış token bilgisinden okuyor
- Upstash Redis ile IP bazlı rate limit ve öğrenci başına AI kotası; AI uç noktalarında öğrenci başına aynı anda tek istek (Redis kilidi), böylece eşzamanlı isteklerle kota aşılamıyor
- Yetki ve bütçe kontrolleri hata anında kapalı kalıyor (fail-closed): altyapı yanıt vermezse erişim açılmıyor
- E-posta gönderen uçlarda öğrenci başına günlük sınır ve sabit konu satırı (oltalama için kötüye kullanılamıyor)
- Çıkışta cihaz temizliği: push aboneliği sunucudan ve tarayıcıdan, çevrimdışı kuyruk ve sayfa önbelleği cihazdan siliniyor; push abonelikleri yalnızca bilinen bildirim servislerinden kabul ediliyor
- Veritabanı rolleri en az yetki ilkesiyle: oturumsuz erişim yalnızca herkese açık katalog verisini okuyabiliyor, istemci rolünden gereksiz yazma yetkileri kaldırıldı; tarayıcının doğrudan yazdığı tablolarda aralık ve uzunluk kısıtları (CHECK) var
- Giriş gerektiren öğrenci ve veli sayfalarında her istekte yeni nonce ile `strict-dynamic` CSP (satır içi script yasak); herkese açık sayfalarda önbelleği bozmayan genel CSP
- Hata izleme (Sentry) kişisel veri toplamadan çalışıyor: çerez, istek gövdesi, kullanıcı bilgisi, URL sorguları ve referer başlığı açıkça kapalı; veri toplama ayarları tip düzeyinde eksiksiz tanımlı, SDK'ya eklenen yeni bir alan derlemede yakalanıyor ve sessizce açılamıyor; e-posta hatalarında alıcı adresi loglanmıyor
- Güvenlik başlıkları (script, bağlantı, görsel ve font kaynaklarını kısıtlayan sıkı CSP, COOP, HSTS, `nosniff`; dış CDN yok, ikonlar kendi sunucusundan), hata defteri fotoğrafları özel depoda ve kısa süreli imzalı URL'lerle sunuluyor

**Yapay zekâ**
- Sayısal hesaplar (net, başarı oranı, seri, sıralama eşleştirme) kodda yapılıyor. LLM sadece yorum ve plan üretiyor.
- Göreve göre model seçimi: görsel soru çözümü için Sonnet, kısa günlük öneri için Haiku
- Kotayla maliyet kontrolü: ücretsiz planda hesap başına toplam deneme hakkı, premium'da günlük adil kullanım sınırı
- Her AI çağrısı token ve maliyetiyle kaydediliyor; öğrenci başına aylık bütçe tavanı ve site geneli günlük harcama tavanı var, tavana yaklaşınca daha ucuz modele geçiliyor
- Fotoğraftan çözüm önbelleği: aynı görsel (SHA-256) tekrar gelirse model çağrılmıyor ve öğrencinin hakkı düşmüyor; kayıt başkalarına yalnızca birden fazla öğrencinin bağımsız çözümü aynı şıkta buluşunca veriliyor, fotoğraf saklanmıyor
- Haftalık rapor yorumları Message Batches API ile toplu işleniyor (yarı maliyet); toplu iş bitmezse anlık çağrıya düşülüyor
- Konu etiketleme: model yalnızca resmi konu listesindeki bir seçeneği seçebiliyor (enum şeması), güveni düşük tahminler rapora girmiyor; model seçimi için 50 soruluk bir değerlendirme setiyle yerel (Ollama) ve Claude modelleri karşılaştırıldı
- Haftalık zayıf konu yorumu mevcut toplu rapor çağrısına araç şemasıyla eklendi, ek AI çağrısı yok
- Soru çözümünde model şıkkı çözümden sonra yazıyor; ikisi çelişirse çözümün sonucu gösteriliyor, güven "Düşük" işaretleniyor ve yanıt önbelleğe alınmıyor
- Öğrenciye giden tüm AI isteklerine yaşa uygunluk kuralları ekleniyor; yanıtların altında "yapay zekâ hata yapabilir" uyarısı ve bildirme bağlantısı var
- İpucu merdiveninde cevabı ele veren ipuçları sunucuda eleniyor; AI yanıtında kriz işareti varsa destek kartı (112, ALO 183) gösteriliyor, içerik saklanmıyor

**Ödeme ve iş modeli**
- Ücretli plan mobil mağaza uygulamalarına taşınıyor: sitede yeni ödeme ve deneme tek bir bayrakla kapatıldı, önceden başlamış ödemelerin bildirimleri işlenmeye devam ediyor
- App Store abonelikleri StoreKit 2 ile; satın alma sunucuda Apple imzasıyla doğrulanıyor, yenileme, plan değişikliği ve iade App Store sunucu bildirimleriyle işleniyor (iadede yalnızca iade edilen paketin süresi düşüyor, hediye ve davet süreleri korunuyor; aynı öğrencinin eşzamanlı işlemleri satır kilidiyle sıraya giriyor); davet ödülleri mağaza ödemelerinde de geçerli
- Test ortamı (Sandbox) satın almaları gelir ya da davet ödülü sayılmıyor ve yalnızca kısa süreli Premium veriyor; iade edilen bir işlemin eski imzalı kaydı sonradan yeniden Premium açamıyor
- Site için kurulan Shopier entegrasyonu (şu an kapalı):
  - imza doğrulamalı bildirim, sipariş Shopier API'sinden yeniden okunuyor ve yalnızca açıkça "ödendi" durumundakiler işleniyor; her ödeme isteği yalnızca bir kez kredilendirilir
- Fiyat ve süre her zaman sunucuda hesaplanıyor. "YKS'ye kadar" paketin süresi ödeme anında sınav tarihine göre belirleniyor.
- Ücretsiz plan limitleri veritabanı trigger'larıyla ve sunucuda uygulanıyor, istemciden aşılamıyor; veli panelindeki plan kısıtı da API düzeyinde
- Mesafeli satış sözleşmesi, ön bilgilendirme ve cayma onayı akışın içinde

**Veri**
- Railway üzerindeki Python servisi YÖKATLAS'tan 20.000+ programı çekip yıllık olarak güncelliyor
- SEO: site haritası en çok aranan bölümlere odaklanıyor; bölüm sayfalarındaki özet ve sık sorulan sorular (`FAQPage` yapılandırılmış verisi) doğrudan YÖK verisinden hesaplanıyor, veride karşılığı olmayan soru üretilmiyor
- 308 TYT/AYT konusu, sınav tarihleri cron + AI web araması ile otomatik güncelleniyor

**Altyapı ve operasyon**
- Veritabanı (Supabase) ve sunucu fonksiyonları (Vercel) Frankfurt'ta, AB bölgesinde; Tokyo'dan Frankfurt'a taşıma GitHub Actions iş akışıyla yapıldı
- Her gece şifreli (AES-256) `pg_dump` yedeği, bozuk/boş yedek kontrolüyle (GitHub Actions)
- Her sabah otomatik sağlık kontrolü (yayın durumu ve sayfalar) ve salt okunur bir AI ajanının hazırladığı durum raporu: hatalar, veritabanı uyarıları, kullanım sayıları, yedek sonucu
- On binlerce herkese açık program sayfası için kaynak yönetimi: 30 günlük ISR, bağlantılarda ön yükleme kapalı, agresif tarayıcılar sayfa üretilmeden reddediliyor; program sayfaları yalnızca site içi gezinmede üretiliyor
- Önizleme (Preview) derlemeleri gizli anahtar olmadan çalışıyor: e-posta, veritabanı yönetici ve AI istemcileri ihtiyaç anında oluşturuluyor
- Hatırlatma, haftalık rapor e-postaları ve sabah bildirimi Vercel cron ile; aynı e-postanın iki kez gitmesi veritabanı kaydıyla engelleniyor; haftalık raporlar veriyi sayfa sayfa okuyor, okuma hatasında eksik veriyle rapor ya da yanlış hatırlatma gönderilmiyor, iş sonraki çalışmada yeniden deneniyor. Günlük hatırlatma önce web push ile gidiyor, push yoksa e-postaya düşüyor
- E-posta kotası koruması: gönderimler Redis'te günlük sayılıyor; rutin e-postalar sınıra yaklaşınca duruyor ve kalan pay veli onayı, doğrulama gibi kritik e-postalara ayrılıyor; o gün gidemeyen haftalık raporlar sonraki günlerde yeniden deneniyor
- Kayıt hunisi ölçümü (Vercel Web Analytics özel olayları): karşılama, form açılışı, gönderim, hata türü ve tamamlanma adımları yalnızca kategori olarak ölçülüyor; ad, e-posta ya da girilen değerler gönderilmiyor

**Uyumluluk (KVKK)**
- 18 yaş altı kayıtta veli beyanı, veliye bilgilendirme e-postası ve imzalı, süreli "Onaylıyorum" bağlantısı; 15 yaş altındaki öğrencide veli onayı gelmeden AI özellikleri açılmıyor
- Kayıtta aydınlatma metni onayı ile yapay zekâ açık rızası ayrı kutular: rıza isteğe bağlı ve kapalı başlıyor, sunucuda saklanıyor, hesap ayarlarından değiştirilebiliyor; izin yoksa AI özellikleri çalışmıyor, haftalık rapor AI yorumu olmadan hazırlanıyor
- Kayıt için en küçük yaş 13
- Aydınlatma metni, veri işleme envanteri; AI istemlerine öğrenci adı gönderilmiyor; modele giden soru metinlerinden e-posta, telefon ve ad satırları temizleniyor
- Tek tıkla hesap silme: tüm kayıtlar, fotoğraflar ve e-posta gönderim kayıtları siliniyor; veli de kendi hesabını şifresini yeniden doğrulayarak silebiliyor (veli kaydı, davetler ve veliye giden e-posta kayıtları siliniyor)

## Teknolojiler

`Next.js 16` `React 19` `TypeScript` `Tailwind CSS v4` `Supabase (PostgreSQL, Auth, Storage)` `Claude API` `Upstash Redis` `Resend` `Web Push` `Recharts` `Sentry` `Vercel` `Vercel Web Analytics` `Railway` `Python` `Swift` `SwiftUI` `StoreKit 2` `Maestro` `Shopier` `Cloudflare Turnstile` `GitHub Actions` `Google Veo`

## Bu depodaki dosyalar

```
app/
├── api/bugun-ne-calisayim/route.ts   # AI günlük öneri: veriyi sunucuda özetler, kotadan düşer, Claude'a sorar
├── lib/
│   ├── sunucu.ts                     # Oturumdan öğrenci çözümleme, HMAC imzalı veli oturumu
│   ├── aiKota.ts                     # Upstash ile plan bazlı AI kullanım kotası
│   ├── plan.ts                       # Plan limitleri ve fiyatlandırma sabitleri
│   └── offlineQueue.ts               # IndexedDB tabanlı offline kayıt kuyruğu
└── components/SyncManager.tsx        # Bağlantı gelince kuyruğu senkronize eder
proxy.ts                              # Korunan rotalar (Next.js 16 proxy)
supabase/schema.sql                   # Şema, RLS politikaları, premium trigger'ları
.env.example                          # Gerekli ortam değişkenleri (değerler boş)
```

---

<p align="center">
  Geliştiren: <a href="https://github.com/ayberkfurkan1212">Ayberk Furkan Kaya</a> · <a href="https://www.linkedin.com/in/ayberkfurkankaya">LinkedIn</a><br/>
  <sub>Tam kaynak kod özeldir. Ürünü canlı olarak <a href="https://sorutakip.online">sorutakip.online</a> adresinde görebilirsiniz.</sub>
</p>
