<p align="center">
  <img src="docs/brand/telemgrid-mark.svg" width="56" height="56" alt="TelemGrid logosu">
</p>

<h1 align="center">TelemGrid</h1>

<p align="center"><b>Every signal. One platform.</b></p>

<p align="center"><a href="README.md">English</a> · Türkçe</p>

TelemGrid, kendi sunucunuzda çalışan bir gözlemlenebilirlik ve güvenlik analitiği platformu. Uçtan uca benim tasarlayıp geliştirdiğim kişisel bir proje.
- **Girdi:** HTTP ve OpenTelemetry üzerinden yapılandırılmış olaylar.
- **İşleme hattı:** olaylar NATS JetStream'de kalıcı olarak tamponlanıyor, ardından OpenSearch'e indeksleniyor.
- **Tek web uygulaması:** log, metrik, trace, güvenlik detection'ları ve istatistiksel anomali sinyalleri aranıyor, grafiğe dökülüyor, alarma bağlanıyor ve inceleniyor.

> **Kaynak kod gizlidir; bu repository yalnızca tanıtım materyali içerir:** ekran görüntüleri, demo videosu, mimari diyagram ve bu açıklama. Gösterilen tüm veriler sentetiktir.

![TelemGrid Logs Explorer: seviye histogramı, kesin sayılarla alan keşfi ve yapılandırılmış sonuçlar](docs/screenshots/02-logs-explorer-light.png)

## Demo

- **[88 saniyelik demoyu izleyin](https://ozgenurozcan.com/tr/work/telemgrid/#demo)**: portfolyomda, tarayıcıda oynatılır.
- **[Demo videosunu indirin](docs/media/telemgrid-demo.webm)**: WebM, 16 MB, 1440 × 900.
- **[19 ekran görüntüsünün tamamı](docs/GALLERY.md)**: açık ve koyu tema.

## Yetenekler

| Yetenek | Gerçekte ne yapıyor |
|---|---|
| Merkezi log yönetimi | Olaylar kaynak bazında toplu olarak alınıyor; her kaynağın kendi API anahtarları ve boyut sınırları var. Sözleşme katı: id, zaman, seviye, gövde, attribute'lar, resource, trace ve span id. Olaylar günlük OpenSearch index'lerine yazılıyor; log saklama süresi en az 7 gün. |
| Yapılandırılmış log keşfi | Logs Explorer: zaman aralığı, tam metin ve yapılandırılmış filtreler, seviye seçimi, histogram, en sık değerleriyle alan keşfi, olay inceleyici, kayıtlı aramalar. Yeni olaylar gelirken sayfalama kaymıyor. |
| Gerçek zamanlı olay akışı | Ingest, NATS JetStream olayı kaydettikten sonra cevap veriyor; worker olayları bu akıştan indeksliyor. Kabul edilen olaylar, istemci cevabı almadan önce tek node üzerinde kalıcı. |
| Live Tail | Kabul edilen yeni olaylar, bekleyen veya indekslenmiş olarak işaretli. En iyi çaba esaslı ve hız sınırlı (saniyede en fazla 50 olay gösteriliyor); eksiksiz görünüm Logs Explorer'da. |
| Altyapı metrikleri | OTLP/HTTP metrikleri (gauge, sum, histogram); toplama ve gruplama yapan bir metrik gezgini. Uygulamaların ve collector'ların gönderdiğini alıyor; kendi host agent'ı yok. |
| Dağıtık izleme | OTLP/HTTP trace'leri, trace şelalesi ve her span'den ilgili loglara bağlantı. |
| Özel dashboard'lar | Ortak zaman aralığında tek değer, zaman serisi, kırılım ve top-N panelleri. Sunucu tarafındaki bir motor, panel tanımlarını sınırlı OpenSearch aggregation'larına çeviriyor. Grafikler bir grafik kütüphanesi kullanılmadan çiziliyor. |
| Alarm ve webhook bildirimleri | Olay sayısı, hata sayısı, hata oranı, ortalama süre veya olayların gelmemesi üzerine eşik kuralları. Pending, firing ve resolved durumları; onaylama; uygulama içi bildirimler. İsteğe bağlı imzalı webhook'lar varsayılan olarak kapalı ve yalnızca izin listesindeki host'lara gidiyor. Webhook TLS hatalarının kendi hata kodu var. |
| Güvenlik analitiği | Log sözleşmesinin üzerinde sürümlenmiş bir güvenlik şeması: kategori, eylem, sonuç, kullanıcı, kaynak ve hedef adres. |
| Detection kuralları | Eşik ve sıra kuralları; MITRE ATT&CK tekniklerine eşlenmiş şablonlar. Her değerlendirme, penceresindeki tüm entity'leri sabit bir bütçe içinde tarıyor ya da eksik kaldığını bildiriyor. |
| Incident yönetimi | Detection'lar kanıt olaylarını saklıyor. Incident'ların durumu, atanan kişisi, notları ve denetim geçmişi var. |
| İstatistiksel anomali tespiti | Her workspace için log hacmi ve hata oranı, beş dakikada bir, kayan bir günlük referansa karşı değerlendiriliyor. Robust z-score (medyan ve MAD) kullanılıyor. Her sinyal sayılarını açıklıyor ve o penceredeki loglara bağlanıyor. Bu istatistik, yapay zekâ değil: LLM yok, makine öğrenmesi yok, kök neden iddiası yok. |
| Çok kiracılık ve RBAC | Administrator ve Viewer rollerine sahip workspace'ler. Workspace yalnızca API anahtarından veya kullanıcının üyeliğinden belirleniyor, asla istek gövdesinden değil. Her sorgu sunucuda workspace ile sınırlanıyor. |
| Denetim kaydı | Yönetimsel değişiklikler (kaynaklar, API anahtarları, kurallar, ayarlar) workspace bazında tutulan denetim kaydına yazılıyor: kim, ne zaman, ne yaptı. Oturum açma, başarısız oturum açma, hesap kilitlenmesi ve oturum kapatma, hesabın workspace'lerinin denetim kaydına yazılıyor. Bilinmeyen e-posta adresleri için hiçbir şey yazılmıyor ve cevap her iki durumda da aynı `401`. Başarısız bir denetim yazımı oturum açma cevabını asla değiştirmiyor; loglanıyor ve sayılıyor. |
| İşleme hattı izleme | Throughput, indeksleme gecikmesi, bekleyen iş, worker heartbeat'leri, kural tabanlı içgörüler ve yeniden oynatılabilir dead-letter kuyruğu. Başarısız bir log saklama çalışması burada gösteriliyor. |
| Yedekleme ve geri yükleme | PostgreSQL, NATS JetStream ve OpenSearch için checksum'lı yedekleme ve geri yükleme. Geri yükleme ve sürüm yükseltme, izole kurulumlarda script'li tatbikatlarla doğrulanıyor. |
| .NET istemci SDK'sı | Ingest API'si için tipli bir `HttpClient`, olay id'lerini koruyan retry'lar (böylece yeniden gönderim kopya olarak bildiriliyor), sınırlı bir bellek içi tampon ve bir `ILogger` sağlayıcısı. Varsayılan paketler 500 olay veya 512 KiB; sunucunun varsayılan sınırlarının yarısı. Kaynak kodu kapalı: yalnızca özel kaynak sürümünün içinde dağıtılıyor, NuGet.org'da yayımlanmadı. |

## Mimari

![TelemGrid mimarisi: uygulamalar, OpenTelemetry ve dosya collector'ı olayları API'ye gönderir, API bunları NATS JetStream'e yayınlar; worker OpenSearch'e indeksler ve alarm, güvenlik ve anomali değerlendiricilerini çalıştırarak sonuçları PostgreSQL'de saklar](docs/architecture.svg)

**Olay işleme akışı**
1. **Kabul.** API, API anahtarını doğruluyor (anahtar pepper'lı hash olarak saklanıyor), toplu isteği doğruluyor ve her olayı JetStream'e yayınlıyor. Yalnızca JetStream onayından sonra cevap veriyor; onay alamazsa tekrar denenebilir bir `503` döndürüyor.
2. **Tampon.** Dosya tabanlı bir work-queue stream'i olayları worker alana kadar tutuyor. Boyut sınırına ulaşıldığında yeni olaylar reddediliyor; sessizce kaybolmuyor.
3. **İndeksleme.** Worker olayları toplu çekiyor ve deterministik doküman id'siyle bulk `create` ile yazıyor. Mesajı yalnızca OpenSearch kabul ettikten sonra onaylıyor.
4. **Tekrar deneme veya dead-letter.** Geçici hatalar artan bekleme süreleriyle tekrar deneniyor. Tekrar deneme bütçesi bittiğinde ya da hata hiçbir zaman düzelemeyecekse olay PostgreSQL'deki dead-letter kuyruğuna gidiyor. Yöneticiler olayı oradan yeniden oynatabiliyor.
5. **Değerlendirme.** Alarm, güvenlik ve anomali değerlendiricileri sabit zamanlamalarla sınırlı sorgular çalıştırıyor ve sonuçlarını PostgreSQL'de saklıyor.

## Teknoloji yığını

| Katman | Teknoloji | Neden |
|---|---|---|
| API ve worker | C#, .NET 10, ASP.NET Core minimal API'ler | İki ayrı süreç: indeksleme ve değerlendirme arka planda çalışırken ingest ve sorgular hızlı kalıyor. |
| Ingest tamponu | NATS JetStream (dosya depolama) | İstemciye cevaptan önce kalıcı onay; worker için açık ack ve yeniden teslim. |
| Olay deposu ve arama | OpenSearch 3 | Günlük index'ler, tam metin arama, sınırlı aggregation'lar. İstemciler hiçbir zaman ham OpenSearch sorgusu göndermiyor. |
| Metadata ve durum | PostgreSQL, Npgsql ile EF Core | Workspace'ler, kurallar, alarmlar, detection'lar, incident'lar, anomali sinyalleri, dead letter'lar ve denetim kaydı, hepsi transaction'lı depolamada. |
| Web uygulaması | React 19, TypeScript, Vite, TanStack Query | Açık ve koyu temalı, kendi grafik bileşenlerine sahip yoğun bir inceleme arayüzü. |
| Telemetri girişi | HTTP JSON, OpenTelemetry OTLP/HTTP, kalıcı yerel spool'u olan bir dosya collector'ı, bir .NET istemci SDK'sı | |
| Geliştirme ortamı | Image digest'leri sabitlenmiş Docker Compose, tüm portlar loopback'te | Tekrarlanabilir yerel bağımlılıklar ve izole test kurulumları. |
| Testler | xUnit v3, Testcontainers, Vitest, Testing Library, Playwright, axe-core | |

## Mühendislik kararları

- **At-least-once teslim, idempotent indeksleme.**
  - Exactly-once işleme iddiası yok.
  - Yeniden teslim edilen bir olay kopyaya dönüşemiyor: indeksleme deterministik id'yle `create` kullanıyor; mevcut bir id altında aynı içerik "zaten indekslenmiş" sayılıyor.
  - Aynı id altında farklı içerik gelirse üzerine yazılmıyor; çakışma olarak ayrı tutuluyor.
- **Tekrar denemeleri broker değil, worker sınırlıyor.** Broker sınırsız yeniden teslime izin veriyor, tekrar deneme bütçesini worker uyguluyor; böylece işlenmemiş hiçbir mesaj sessizce atılmıyor. Hiçbir zaman başarılı olamayacak hatalar nedeniyle birlikte doğrudan dead-letter kuyruğuna gidiyor.
- **Her deponun tek bir görevi var.**
  - JetStream tamponluyor.
  - OpenSearch arama ve aggregation'lara hizmet ediyor.
  - Transaction ya da geçmiş gerektiren her şey PostgreSQL'de.
  - API ve worker, üç depoda da kendi en az yetkili hesaplarını kullanıyor.
- **Kiracı izolasyonu tek bir yerde.**
  - Workspace, sunucuda API anahtarından veya oturumdaki üyelikten belirleniyor.
  - Her OpenSearch sorgusunu doğrulanmış bir sorgu modelinden sunucu kuruyor ve workspace'e göre filtreliyor.
  - Workspace'ler arası erişim integration testleriyle kontrol ediliyor.
- **Varsayılan olarak güvenli.**
  - HTTP-only, SameSite=Strict oturum çerezleri; durum değiştiren isteklerde antiforgery token.
  - Her endpoint'te rol kontrolü; inline script içermeyen bir Content Security Policy.
  - Giriş denemesi kısıtlama ve hız sınırları. Yönlendirilmiş başlıklara yalnızca açıkça yapılandırılmış proxy'lerden güveniliyor.
  - API anahtarları bir kez gösteriliyor, pepper'lı hash olarak saklanıyor ve örtüşme süresiyle döndürülebiliyor.
  - Webhook'lar imzalı ve izin listesindeki host'larla sınırlı.
  - Oturum anahtarları kurulumla birlikte, bir X.509 sertifikasıyla şifreli olarak saklanabiliyor. Development dışında sertifikasız bir anahtar klasörü reddediliyor.
- **Sınırlı iş, dürüstçe bildirilen sonuç.**
  - Dashboard'ların, alarmların ve güvenlik değerlendirmelerinin aralık, bucket, entity, aday ve süre için açık sınırları var.
  - Bir sınıra ulaşıldığında sonuç tamammış gibi görünmüyor; eksik ya da kısmi olduğunu söylüyor.
- **Kopyasız zamanlama.** Kurallar bir lease ile sahipleniliyor ve her zaman diliminde en fazla bir kez değerlendiriliyor. Sonuç kalıcı olarak saklandığı için yeniden başlatmalar ve paralel değerlendiriciler kopya alarm veya detection üretmiyor.
- **Kara kutu yerine açıklanabilir istatistik.** Anomali tespiti medyan ve MAD kullanıyor; böylece birkaç ani sıçrama referans değeri bozamıyor. Her sinyalin arkasındaki sayılar gösteriliyor.
- **Kararlar yazılı.** Kaynak repository'de 33 mimari karar kaydı (ADR-0020 – ADR-0052) var: olay kimliği, dead letter'lar, kiracı izolasyonu, sayfalama, alarm zamanlaması, güvenlik kapsamı ve diğerleri.
- **Release mühendisliği.** Her sürüm, dosya manifest'i ve SHA-256 checksum'ları olan ve çıkarıldıktan sonra doğrulanan bir kaynak paketi. Her sürümde ayrıca şunlar var:
  - secret taraması, bağımlılık denetimi ve lisans envanteri;
  - izole kurulumlarda bir yedekleme/geri yükleme tatbikatı ve önceki sürümden bir yükseltme tatbikatı.

## Doğrulama

Test sonuçları v0.3.0-rc3 release gate'inden: tek bir Windows 11 dizüstü bilgisayar, Docker Desktop, tek node'lu container'lar, sentetik veri.

> Integration test paketi tek bir tam koşuda geçti. Uçtan uca test paketi izole bir kurulumda 0 başarısızla koşuldu.

| Kontrol | Sonuç |
|---|---|
| Unit testler (.NET) | 606 geçti |
| İstemci SDK testleri (.NET) | 80 geçti |
| Integration testleri (container'larda gerçek PostgreSQL, NATS JetStream ve OpenSearch) | Tek bir tam koşuda 191 geçti |
| Web bileşen testleri (Vitest) | 133 geçti |
| Chromium, Firefox ve WebKit'te axe-core erişilebilirlik kurallarıyla uçtan uca testler | İzole bir kurulumda 217 geçti, 0 başarısız. 47 test tasarım gereği atlanıyor (ölçüm, ekran yakalama ve tarayıcıdan bağımsız testler) |
| İzole kurulumlarda yedekleme/geri yükleme tatbikatı | 43 / 43 kontrol |
| v0.3.0-rc2'den yükseltme tatbikatı | 24 / 24 kontrol |
| Bağımlılık denetimi | temiz |

- **İnceleme.** Sürümden önce bağımsız bir iç inceleme Critical veya High bulgu bulmadı. 2 Medium ve 3 Low bulgu buldu; hepsi düzeltildi. Harici bir güvenlik testi yapılmadı.

**Seçili ölçümler.** Bunlar tek bir dizüstü bilgisayarda sentetik veriyle yapılmış yerel ölçümler; üretim kapasitesi garantisi değil. İlk üç satır rc3 için ölçüldü; diğerleri önceki sürümler için.

| Ölçüm | Sonuç |
|---|---|
| İzole bir kurulumda dayanıklılık ve toparlanma testi: saniyede 100 olayla 40 dk, beş kasıtlı hatayla (worker çökmesi, NATS kesintisi, OpenSearch kesintisi, ikinci bir worker, yük altında çökme) | 233 800 olay kabul edildi, 233 800'ü aranabilir; kopya yok; dead-letter kuyruğu boş. Kapasite iddiası değil |
| Dayanıklılık testinin tekrarı, 15 dk, aynı kurulum | 67 040 / 67 040; ingest p95 25,9 ms |
| Bir değerlendirme diliminde 500 yeni adayla güvenlik değerlendirmesi | 506 yerine 7 SQL komutu, aynı detection'larla: tüm adayların saklanan en son detection'ı artık aday başına bir sorgu yerine 500 entity başına tek sorguyla okunuyor |
| Ingest kabulü, istek başına 500 olay, 8 istemci | medyan 7 219 olay/sn |
| 50 000 olay üzerinde 50 güvenlik kuralı | kararlı değerlendirme dilimi 534 ms; kopya detection yok |
| Güvenlik bütçesi, bir pencerede 12 000 entity | 1,1 sn'de 10 000 entity'de duruyor ve değerlendirmeyi eksik olarak bildiriyor |
| Anomali tespiti, 20 workspace | bir değerlendirme döngüsü 222 ms |
| Anomali recovery'si, her birinde 59 kaçırılmış bucket olan 10 workspace | 3 döngüde tamamlandı; en uzun döngü 1,3 sn; kopya yok |
| Logs araması p95, boşta / değerlendirmeler çalışırken | 27 ms / 33 ms |

## Mevcut sürüm ve bilinen sınırlamalar

**v0.3.0-rc3**, değerlendirme ve öğrenme amaçlı bir ön sürüm. Kararlı veya production'a hazır bir sürüm değil.

- **Kurulum.** Production'a kurulmadı; tek node, replikasyon yok. Sağlamlaştırılmış bir production profili yok: TLS sonlandırma ve API ile worker için container image'ı yok. İşletim sistemi sinyaliyle düzgün kapanma test edilmedi.
- **Ölçümler.** Hepsi tek bir makineden, sentetik veriyle.
- **.NET istemci SDK'sı.** NuGet.org'da yok; yalnızca .NET 10. At-least-once; exactly-once değil. Diske spool yok: süreç ölürse hâlâ bellek içi tamponda olan olaylar kaybolur.
- **Webhook'lar: kısmen doğrulandı.** TLS, yerel bir HTTPS alıcısına karşı doğrulandı: geçerli, güvenilmeyen, süresi dolmuş ve yanlış host'a ait sertifikalar. Gerçek bir harici HTTPS uç noktasına teslim ve TCP bağlantı zaman aşımı doğrulanmadı.
- **Dosya collector'ı: kısmen doğrulandı.** Yalnızca Windows x64'te; Linux, macOS ve arm64 doğrulanmadı.
- **Kiracı izolasyonu: sistematik bir taramayla doğrulandı.**
  - 56 workspace endpoint'i test edildi: üye olmayanlar, yabancı id'ler ve viewer rolleri.
  - Veri sızıntısı ve yan etki bulunmadı.
  - Bu, harici bir güvenlik testi değil.
- **Anomali tespiti.** Mevsimsellik yok: düzenli günlük veya haftalık zirveler işaretlenebiliyor. Worker dururken kaçırılan bucket'lar yalnızca son 24 saat için kurtarılıyor: workspace ve döngü başına en fazla 24 bucket, döngü başına 10 saniyelik bütçe. Zaten değerlendirilmiş bir bucket, geç gelen olaylarla yeniden değerlendirilmiyor.
- **Güvenlik değerlendirmeleri.** Bütçeye ulaştıklarında eksik kalabiliyorlar ve bunu bildiriyorlar. Detection ve incident'lar için henüz saklama politikası yok.
- **Teslim ve analitik.** At-least-once; exactly-once değil. Yüzdelikler, tekil sayımlar ve top-N değerleri yaklaşık.
- **Güvenlik testi.** Harici bir sızma testi yapılmadı.

## Geliştirme durumu

TelemGrid, fazlar halinde geliştirilen aktif bir kişisel proje. Her fazın kendi karar kayıtları, testleri ve sürüm kontrolleri var.

Kaynak kod gizli ve burada yayımlanmıyor. Değerlendirilen yönler; birer söz değil:
- bir production kurulum profili;
- mevsimselliği hesaba katan referans değerleri;
- detection ve incident'lar için saklama politikası;
- collector'ın daha fazla platformda doğrulanması;
- üye yönetimi ve davet akışı.

## Geliştirici

**Özgenur Özcan**, yazılım mühendisi (C# ve .NET).

- Portfolyo: [ozgenurozcan.com](https://ozgenurozcan.com/tr/)
- TelemGrid vaka çalışması: [Türkçe](https://ozgenurozcan.com/tr/work/telemgrid/) · [English](https://ozgenurozcan.com/work/telemgrid/)
- GitHub: [github.com/ozgezzcn](https://github.com/ozgezzcn)
- LinkedIn: [linkedin.com/in/ozgezzcn](https://www.linkedin.com/in/ozgezzcn/)

Telif hakkı © 2026 Özgenur Özcan. Tüm hakları saklıdır. Bkz. [NOTICE.md](NOTICE.md).
