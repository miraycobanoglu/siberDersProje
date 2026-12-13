# Hafta 3
Bu depoda, ders kapsamında gerçekleştirilen ağ güvenliği ve sızma testleri uygulamalarının ekran görüntüleri ve açıklamaları yer almaktadır.

Temel Kavramlar:

ARP (Address Resolution Protocol - Adres Çözümleme Protokolü): Yerel ağda (LAN) bir cihazın bildiği IP adresine karşılık gelen fiziksel MAC adresini bulmasını sağlayan ağ protokolüdür. Cihazlar birbirleriyle haberleşmeden önce ARP kullanarak "Bu IP adresine sahip cihazın MAC adresi nedir?" sorusunu ağa sorarlar.

Flooding (Taşkın / Seliçi Saldırı): Bir ağ cihazının veya sistemin kapasitesini aşacak büyüklükte ve hızda veri/istek gönderilerek kilitlenmesini veya normal işlevini yapamaz hale getirilmesini hedefleyen saldırı türüdür.
* **
Bu hafta gerçekleştirilen uygulamada, yerel ağlardaki anahtarlama (Switching) mekanizmasının çalışma mantığı ve güvenlik açıkları incelenmiştir.

Amaç: Switch cihazlarının üzerinde bulunan ve MAC adreslerini portlarla eşleştiren **CAM (Content Addressable Memory) tablosunu** kasıtlı olarak doldurmak ve ağ güvenliğindeki bir zafiyeti gözlemlemek.
Uygulama: Kali Linux işletim sistemi üzerinde `macof` aracı kullanılarak ağa saniyede yüzlerce sahte (random) MAC adresi ve paket gönderilmiştir.
Ekran görüntüsünde yer alan komut satırı (`sudo macof -i ...`) bu yoğun paket akışının üretildiğini ve sistemin trafiğe boğulduğunu göstermektedir.

### Sonuç ve Kazanımlar
1. **Bellek Taşması:** Switch'ler normalde gelen trafiği sadece ilgili hedef cihaza yönlendirir. Ancak `macof` ile tablo sonuna kadar doldurulduğunda switch belleği taşar.
2. **Hub Davranışı (Fail-Open):** Tablo dolunca switch güvenlik önlemi olarak trafiği yönetemez hale gelir ve gelen tüm paketleri bir hub gibi ağdaki herkese (**broadcast**) göndermeye başlar.
3. **Güvenlik Riski:** Bu durum, saldırganın aynı ağdaki diğer bilgisayarların trafiğini dinlemesine (Sniffing) ve Man-in-the-Middle (Ortadaki Adam) saldırılarına zemin hazırlar. Bu lab çalışması ile **Port Security** önlemlerinin neden hayati olduğu uygulamalı olarak kavranmıştır.

----------------------------------------------------------------------------------------------------------------------------------------

# Hafta 4
Basit Hedef Erişim Testi (Ping Script)

Bu proje, **Siber Güvenlik** dersi kapsamında Linux/Bash ortamında temel otomasyon becerileri kazanmak ve ağ üzerindeki hedeflerin erişilebilirliğini test etmek amacıyla geliştirilmiştir.

## Ne Amaçla Yapıldı? (Projenin Amacı)
Siber güvenlik testlerinde, ağ analizlerinde (Penetration Testing) veya günlük sistem yönetiminde hedeflenen bir IP adresinin veya web sitesinin aktif olup olmadığını (ağa yanıt verip vermediğini) hızlıca kontrol etmek kritik bir adımdır. 
Bu ödevin amacı; her defasında terminale uzun komutlar yazmak yerine, kullanıcıdan girdi (`read`) alabilen ve bu girdiyi sistem komutlarıyla (`ping`) otomatik işleyen **ilk temel Bash betiğini (script)** yazmayı öğrenmektir.

## Tam Olarak Ne İşe Yarar? (Çalışma Mantığı)
1. **Dinamik Girdi Alır:** Çalıştırıldığında kullanıcıya *"Saldırılacak websitesi veya IP adresini giriniz"* şeklinde bir komut istemi sunar.
2. **Kullanıcı Girdisini İşler:** Klavyeden girilen hedef adresi (`github.com`, `google.com` veya bir IP) hafızaya kaydeder.
3. **Erişilebilirlik Testi Yapar (Ping):** Alınan hedef adrese ICMP paketleri göndererek hedef sistemin ayakta olup olmadığını ve veri alışverişi yapıp yapamadığını test eder. Böylece hedef sistemin yanıt verip vermediği ekranda raporlanır.

-----------------------------------------------------------------------------------------------------------------------------------------


# Hafta 5

Bu depoda, Siber Güvenlik dersi kapsamında gerçekleştirilen Python ile UDP veri gönderme ve alma uygulamasına ait ekran görüntüleri ve açıklamalar yer almaktadır.

## Temel Kavramlar

**UDP (User Datagram Protocol - Kullanıcı Datagram Protokolü):** Ağ üzerindeki cihazlar arasında veri aktarımını sağlayan, bağlantı kurmadan çalışan bir taşıma katmanı protokolüdür.

**Socket (Soket):** Uygulamaların ağ üzerinden veri gönderip almasını sağlayan yazılım arayüzüdür. Python'da `socket` kütüphanesi kullanılarak ağ iletişimi gerçekleştirilebilir.

**IP Adresi ve Port:** IP adresi hedef cihazı, port numarası ise cihaz üzerindeki uygulamanın iletişim uç noktasını belirtir.

**MTU (Maximum Transmission Unit):** Bir ağ bağlantısında tek bir pakette taşınabilecek veri miktarını ifade eder. MTU sınırını aşan IP paketleri parçalanabilir veya iletim sırasında başarısız olabilir.

## Uygulamanın Amacı

Bu hafta gerçekleştirilen uygulamada, Python programlama dili kullanılarak UDP protokolü üzerinden veri gönderme ve alma işlemleri gerçekleştirilmiştir. Ayrıca büyük boyutlu verilerin aktarımı ve IP parçalanmasıyla ilgili ayarlar incelenmiştir.

## UDP Veri Gönderici (Sender)

Gönderici programında Python'un `socket` kütüphanesi kullanılarak bir UDP soketi oluşturulmuştur.

- **Hedef IP adresi:** `172.16.107.22`
- **Hedef port:** `5000`
- **Veri boyutu:** `4000` bayt
- **Protokol:** UDP

`b"A" * 4000` komutuyla 4000 baytlık veri oluşturulmuş ve `sendto()` fonksiyonu kullanılarak hedef IP adresine gönderilmiştir.

Programda ayrıca `IP_MTU_DISCOVER` ve `IP_PMTUDISC_DONT` seçenekleri kullanılarak Linux ortamındaki IPv4 Path MTU Discovery davranışıyla ilgili ayarlar yapılmıştır.

![UDP Veri Gönderici]

## UDP Veri Alıcı (Receiver)

Alıcı programında UDP soketi oluşturulmuş ve `bind()` fonksiyonu ile `0.0.0.0` adresinin `8000` portuna bağlanılmıştır.

- **Dinleme adresi:** `0.0.0.0`
- **Dinleme portu:** `8000`
- **Veri alma fonksiyonu:** `recvfrom()`

Program, gelen UDP verisini beklemekte ve veri ulaştığında gönderen cihazın IP adresini, portunu ve alınan verinin boyutunu ekrana yazdırmaktadır. Ayrıca alınan verinin ilk 40 baytı görüntülenmektedir.

Ekran görüntüsünde 4000 baytlık verinin alındığı ve gönderen adresinin `172.16.107.22` olduğu görülmektedir.

![UDP Veri Alıcı]

## Sonuç ve Kazanımlar

- Python ile UDP soketi oluşturma, veri gönderme ve veri alma işlemleri öğrenilmiştir.
- `sendto()` ve `recvfrom()` fonksiyonlarının kullanımı incelenmiştir.
- IP adresi ve port numaralarının ağ iletişimindeki önemi kavranmıştır.
- MTU ve IP parçalanması kavramları değerlendirilmiştir.
- UDP protokolünün bağlantısız yapısı ve veri teslimatını garanti etmemesi hakkında bilgi edinilmiştir.

Bu uygulama sayesinde Python ile temel ağ programlama becerileri geliştirilmiş ve UDP protokolünün çalışma mantığı uygulamalı olarak incelenmiştir.

-------------------------------------------------------------------------------------------------------------------------

# Hafta 5 (Otomatik Git ve GitHub Yükleme Betiği)

Bu proje, Siber Güvenlik dersi kapsamında Linux/Bash ortamında temel otomasyon, sürüm kontrol süreçlerini komut satırından yönetmek ve GitHub yükleme adımlarını otomatikleştirmek amacıyla geliştirilmiştir

### Ne Amaçla Yapıldı? (Projenin Amacı)
Yazılım geliştirme, siber güvenlik araçları yazımı ve sistem yönetimi süreçlerinde hazırlanan kodların veya analiz raporlarının GitHub gibi uzak depolara (remote repository) düzenli aktarılması gerekir. Normal şartlarda bir dosyayı uzak depoya yüklemek için birden fazla terminal komutunun (`git init`, `git add`, `git commit`, `git branch`, `git remote`, `git push`) her defasında sırayla ve hatasız yazılması gerekir. Bu ödevin amacı; her seferinde bu komutları tek tek elle girmek yerine, kullanıcıdan dinamik girdi (`read`) alarak yeni bir dosya oluşturan ve tüm Git adımlarını arka planda tek seferde tamamlayan bir Bash betiği (`saldiri.sh`) yazılır.

### Tam Olarak Ne İşe Yarar? (Çalışma Mantığı)
1. **Dinamik Girdileri Alır:** Betik çalıştırıldığında kullanıcıdan önce yüklenecek dosya adını (`FILE_NAME`), ardından dosyanın gönderileceği GitHub repo adresini (`REPO_URL`) girmesini ister.
2. **Dosyayı Otomatik Oluşturur:** Kullanıcının girdiği dosya adıyla sistemde sıfırdan bir dosya oluşturur ve içine başlık formatında dosya ismini ekler (`echo "# $FILE_NAME" > "$FILE_NAME"`).
3. **Yerel Git Deposunu Hazırlar:** Bulunulan dizinde `git init` ile Git yapısını başlatır, dosyayı `git add` ile takibe alır, `git commit -m "first commit"` ile ilk kaydı oluşturur ve ana dalı `git branch -M main` olarak ayarlar.
4. **Uzak Depoyu Bağlar ve Yükler (Push):** Varsa çakışan eski remote adresini temizler (`git remote remove origin 2>/dev/null`), kullanıcının verdiği bağlantıyı `git remote add origin "$REPO_URL"` ile ekler ve `git push -u origin main` komutuyla dosyayı doğrudan GitHub repoya aktarır. İşlem başarıyla bittiğinde ekrana tebrik mesajı verir


-----------------------------------------------------------------------------------------------------------------------


# Hafta 8: ICMP Spoofing ve Ortadaki Adam (MITM) Saldırısı

## Genel Bakış
Ağ üzerindeki cihazlar iletişim kurarken, gelen paketlerin gerçekten iddia edilen kaynaktan çıkıp çıkmadığını her zaman doğrulamaz. Günlük kullanımda "ping" olarak bilinen **ICMP** protokolü de bu şekilde çalışır: bir cihaz hedefe erişim isteği (`Echo Request`) gönderir, hedef ise yanıt (`Echo Reply`) döner. Ancak protokolde bu yanıtın gerçekten doğru cihazdan geldiğini denetleyen bir kimlik doğrulama mekanizması bulunmaz.

Bu çalışmada, `172.16.107.31` ve `172.16.107.25` IP adresli iki makine arasında normal ping trafiği akarken, ağdaki üçüncü bir makine (`172.16.107.32`) araya girerek kendini `172.16.107.31` gibi gösterir ve sahte ICMP paketleri üretir. İki tarafın iletişimine dışarıdan müdahale edilmesiyle **Ortadaki Adam (Man-in-the-Middle / MITM)** senaryosu gerçekleştirilmiş olur.

## Saldırı Nasıl Tespit Edilir?
Sahte paketler içerik bakımından gerçek trafiği birebir taklit etse de, IP başlığında yer alan **TTL (Time To Live / Yaşam Süresi)** değeri saldırıyı ele verir. Ağda dolaşan her paket bir TTL sayacı taşır ve geçtiği her yönlendirici veya ara düğümde bu sayı 1 azaltılır.

Doğrudan hedefe ulaşan gerçek paket ile saldırganın makinesi üzerinden geçirilen paket farklı TTL değerlerine sahip olur. Trafik kayıtlarında aynı paketin farklı TTL değerleriyle tekrarlanması, iletişime üçüncü bir cihazın müdahale ettiğinin kanıtıdır.

## Proje Dosyaları ve Ekran Görüntüleri Analizi

### 1. Scapy Saldırı Kodu (Python)
Saldırgan makine (`172.16.107.32`), Python **Scapy** kütüphanesi kullanarak kaynak IP adresini taklit eden (IP Spoofing) sahte bir ICMP yanıt paketi oluşturur ve hedefe gönderir:
```python
from scapy.all import IP, ICMP, send

paket = IP(src="172.16.107.31", dst="172.16.107.25") / ICMP(type=0)
send(paket, count=1)
```

-----------------------------------------------------------------------------------------------------------------------

# Hafta 9: TCP Client-Server İletişimi ve Wireshark Paket Analizi

## Genel Bakış
Bu projede, Python'un yerleşik `socket` ve `json` kütüphaneleri kullanılarak yerel ağ üzerinde çalışan bir **Client-Server (İstemci-Sunucu)** mimarisi geliştirilmiştir. İki uç nokta arasında kurulan TCP bağlantısı üzerinden JSON formatında matematiksel işlem istekleri gönderilmiş, sunucudan dönen yanıtlar alınmış ve bu iletişim süreci **Wireshark** ile yakalanarak paket düzeyinde incelenmiştir.

## Proje Kapsamı
* **Yerel İletişim:** Sunucu ve istemci aynı cihaz üzerinde, loopback arayüzü (`127.0.0.1`) ve `12345` numaralı port üzerinden haberleşir.
* **JSON Veri Alışverişi:** İstek ve yanıt mesajları JSON formatında serileştirilerek byte dizisi halinde iletilir.
* **Desteklenen İşlemler:** Sunucu tarafında toplama (`add`), çıkarma (`subtract`) ve çarpma (`multiply`) fonksiyonları tanımlanmıştır.
* **Wireshark Trafik Analizi:** `tcp.port == 12345` filtresi ile yakalanan loopback trafiğinde TCP bağlantı kurulumu (`SYN`, `SYN-ACK`, `ACK`), veri aktarımı (`PSH, ACK`) ve bağlantı sonlandırma (`FIN, ACK`) aşamaları gözlemlenmiştir.

## Kullanılan Teknolojiler
* **Python 3** (`socket`, `json`)
* **TCP (Transmission Control Protocol)**
* **Wireshark** (Loopback trafik yakalama ve paket analizi)

## Sistemin Çalışma Akışı
1. `server.py` başlatılır, `127.0.0.1:12345` adresine bağlanır (`bind`) ve gelen bağlantıları dinlemeye (`listen`) başlar.
2. `client.py` sunucuya bir TCP bağlantısı açar ve yapılacak işlemi JSON formatında gönderir:
```json
{
    "func": "subtract",
    "a": 5,
    "b": 3
}
```

----------------------------------------------------------------------------------------------------------------------------------

# Hafta 10: Ağ Güvenliği, Veri Kodlama ve Güvenli Sıkıştırma Uygulamaları

Bu çalışma, ağ iletişiminin üst katmanlarında (**Sunum** ve **Uygulama Katmanları**) veri güvenliğinin nasıl sağlandığını uygulamalı olarak göstermeyi amaçlar. Proje kapsamında şifreli ağ trafiğinin analizi, bellek taşması riskine karşı güvenli veri açma mekanizmaları ve web ortamında veri serileştirme/kodlama pratikleri bir arada ele alınmıştır.

## 1. TLS Protokolü ve Wireshark ile Şifreli Trafik İncelemesi
**Amaç:** İstemci ile sunucu arasındaki verilerin ağ üzerinde düz metin yerine şifreli olarak nasıl taşındığını gözlemlemek ve dinleme (sniffing) girişimlerine karşı TLS katmanının sağladığı korumayı doğrulamaktır.

* **TLS 1.2 ve TCP 443:** HTTPS trafiğinin güvenli kanal üzerinden ve standart `443` portu aracılığıyla yürütülmesini sağlar.
* **Application Data:** TLS el sıkışma (Handshake) süreci tamamlandıktan sonra taraflar arasında şifreli biçimde aktarılan gerçek uygulama verisidir.
* **Wireshark Gözlemi:** Ethernet arayüzünden `tls` filtresi ile yakalanan paketler incelendiğinde, trafiğin şifrelendiği ve paket içeriğinin doğrudan okunamadığı teyit edilmiştir.

## 2. Python `zlib` ile Güvenli Veri Açma (Decompression Bomb Koruması)
**Amaç:** Güvenilmeyen kaynaklardan gelen sıkıştırılmış verilerin kontrolsüz açılmasıyla oluşan ve sistem belleğini tüketerek servisi kilitleyen **Decompression Bomb (Zip Bomb)** saldırılarına karşı savunma geliştirmektir.

Bu doğrultuda `zlib.decompressobj()` kullanılarak boyut ve bütünlük denetimli bir açma (`safe_decompress`) yapısı kurulmuştur:
* **`MAX_OUTPUT`:** Açılacak verinin ulaşabileceği üst bayt sınırını belirleyerek aşırı bellek kullanımını engeller.
* **`eof`:** Sıkıştırılmış veri akışının eksiksiz biçimde sonlanıp sonlanmadığını doğrular; sınır aşımı veya eksik veri durumunda hata üretir.
* **`unused_data`:** Sıkıştırılmış bloğun bitiminden sonra pakete eklenmiş beklenmeyen fazladan verileri yakalar.

## 3. Tarayıcı Konsolu: API İstekleri, Serileştirme ve Veri Kodlama
**Amaç:** Web uygulamalarında verinin istemci ile sunucu arasında taşınabilir formatlara nasıl dönüştürüldüğünü ve HTTP üzerinden nasıl iletildiğini pratik etmektir.

* **HTTP İstekleri (`fetch` API):** `httpbin.org` servisi kullanılarak tarayıcı konsolundan **GET** ve JSON gövdeli **POST** istekleri gönderilmiş, dönen yanıtlar incelenmiştir.
* **JSON Serileştirme:** `JSON.stringify()` ile JavaScript nesneleri metin formatına çevrilmiş, `JSON.parse()` ile yeniden nesneye dönüştürülmüştür.
* **Veri Kodlama (Encoding):**
  * `TextEncoder` ve `TextDecoder` ile metinlerin UTF-8 bayt dizisine (`Uint8Array`) dönüştürülmesi ve geri çözülmesi uygulanmıştır.
  * `btoa()` ve `atob()` fonksiyonları ile Base64 kodlama ve çözümleme işlemleri test edilmiştir.


----------------------------------------------------------------------------------------------------------------------------------------

# HAFTA 11 Web Uygulama Güvenliği Zafiyetleri Laboratuvarı

Bu çalışmada, yerel laboratuvar ortamında (`172.16.107.45:9005`) barındırılan hedef web uygulaması üzerinde en yaygın web güvenlik açıkları (Clickjacking, CSRF, IDOR, Reflected XSS, SQL Injection ve Session Fixation) test edilmiş, zafiyetlerin istismar edilebilirliği doğrulanmış ve her biri için savunma yöntemleri değerlendirilmiştir.

---

## 1. Clickjacking (UI Redressing)
* **Zafiyetin Tanımı:** Hedef web sayfasının, saldırganın kontrolündeki başka bir sayfa içine görünmez veya yarı saydam bir `<iframe>` etiketiyle yerleştirilmesidir. Kullanıcı zararsız görünen bir öğeye tıkladığını düşünürken aslında arka plandaki gerçek sayfa üzerinde istenmeyen bir işlem gerçekleştirir.
* **Test ve Doğrulama:** Harici bir HTML dosyası (`clickjacking_test.html`) hazırlanarak içine `http://172.16.107.45:9005/clickjacking/` adresini çağıran bir `<iframe>` eklendi. Çerçeve CSS üzerinden yarı saydam (`opacity: 0.40`) hale getirilerek test edildi. Hedef sayfanın harici bir çerçeve içinde sorunsuz biçimde yüklenmesi, uygulamada çerçeveleme (framing) kısıtlaması bulunmadığını gösterdi.
* **Çözüm Önerisi:** Sunucu HTTP yanıt başlıklarına `X-Frame-Options: DENY` (veya `SAMEORIGIN`) ve modern tarayıcılar için `Content-Security-Policy: frame-ancestors 'self'` politikası eklenmelidir.

---

## 2. CSRF (Cross-Site Request Forgery)
* **Zafiyetin Tanımı:** Kullanıcının hedef sitede aktif bir oturumu varken, saldırganın hazırladığı harici bir sayfa üzerinden kullanıcının bilgisi ve onayı dışında hedef uygulamaya yetkili istekler gönderilmesidir.
* **Test ve Doğrulama:** Yerel bilgisayarda harici bir test sayfası (`csrf_test.html`) oluşturuldu ve içine `http://172.16.107.45:9005/csrf/` adresine gizli veri ile `POST` isteği atan bir form yerleştirildi. Sayfadaki **"Laboratuvar isteğini gönder"** butonuna tıklandığında sunucu doğrudan **"CSRF korumasız POST alındı"** yanıtını döndü. Farklı bir kaynaktan gelen isteğin doğrulama olmadan işlenmesi zafiyeti kanıtladı.
* **Çözüm Önerisi:** Durum değiştiren tüm formlarda sunucu tarafından üretilen ve her istekte doğrulanan tekil **CSRF Token** kullanılmalı, oturum çerezlerine `SameSite=Strict` veya `SameSite=Lax` niteliği tanımlanmalıdır.

---

## 3. IDOR (Insecure Direct Object Reference)
* **Zafiyetin Tanımı:** Uygulamanın veritabanındaki nesnelere doğrudan URL parametresi (örneğin `user_id`) üzerinden erişim sağlaması, ancak isteği yapan kullanıcının o kaydı görmeye yetkili olup olmadığını sunucu tarafında denetlememesidir.
* **Test ve Doğrulama:** Tarayıcı üzerinden `http://172.16.107.45:9005/idor/?user_id=1` adresine istek gönderildi. Herhangi bir yetki kontrolüne takılmadan `1` numaralı kullanıcıya ait bilgiler (`Kullanıcı: nimda, Email: sametgumusaydin@gmail.com`) doğrudan görüntülendi. Parametre değerinin değiştirilmesiyle başka hesapların verilerine erişilebilmesi IDOR zafiyetini doğruladı.
* **Çözüm Önerisi:** Her veri erişim isteğinde oturum açmış kullanıcının ilgili kaynağa yetkisi sunucu tarafında doğrulanmalı, tahmin edilebilir ardışık kimlikler yerine **UUID** gibi rastgele tanımlayıcılar kullanılmalıdır.

---

## 4. Reflected XSS (Cross-Site Scripting)
* **Zafiyetin Tanımı:** Kullanıcıdan URL parametresi veya form aracılığıyla alınan girdinin, herhangi bir filtreleme veya HTML kaçış (escaping) işlemi uygulanmadan doğrudan web sayfasına yansıtılmasıdır. Bu durum saldırganın kurbanın tarayıcısında zararlı JavaScript kodu çalıştırmasına olanak tanır.
* **Test ve Doğrulama:** `http://172.16.107.45:9005/xss/?comment=Merhaba` adresine gidildiğinde, `comment` parametresine yazılan değerin sayfaya doğrudan **"Yorum: Merhaba"** şeklinde yansıdığı görüldü. Girdinin temizlenmeden ekrana basılması, `<script>alert(1)</script>` gibi JavaScript payload'larının da doğrudan çalıştırılabileceğini ve Reflected XSS zafiyetinin mevcut olduğunu gösterdi.
* **Çözüm Önerisi:** Kullanıcıdan gelen tüm veriler ekrana yazdırılmadan önce bağlama uygun şekilde kodlanmalı (HTML encoding) ve güçlü bir **Content-Security-Policy (CSP)** başlığı yapılandırılmalıdır.

---

## 5. SQL Injection (SQLi)
* **Zafiyetin Tanımı:** Kullanıcı girdilerinin doğrudan veritabanı sorgusuna birleştirilmesi sonucunda saldırganın SQL sorgu yapısını manipüle ederek yetkisiz veri çekebilmesi veya kimlik doğrulamayı atlayabilmesidir.
* **Test ve Doğrulama:** `http://172.16.107.45:9005/sql/?username=' OR '1'='1` şeklinde her zaman doğru dönen bir mantıksal ifade gönderildi. Uygulama girdiyi sorgu içinde doğrudan çalıştırdı ve veritabanındaki ilk kayıt olan `nimda` kullanıcısına ait hassas satırı (`pbkdf2_sha256` parola özeti, e-posta adresi ve yetki bayrakları dahil) ekrana döndürdü.
* **Çözüm Önerisi:** Dinamik sorgu birleştirmelerinden kaçınılmalı, tüm veritabanı işlemlerinde **Parametreli Sorgular (Prepared Statements)** veya güvenli ORM yapıları kullanılmalıdır.

---

## 6. Session Fixation ve Yetkisiz Yönetim Paneli Erişimi
* **Zafiyetin Tanımı:** Saldırganın giriş öncesinde belirlediği veya bildiği bir oturum kimliğinin (Session ID), kullanıcı sisteme giriş yaptıktan sonra yenilenmeden kullanılmaya devam etmesidir. Bu sayede saldırgan aynı oturum kimliğiyle kurbanın hesabını devralabilir.
* **Test ve Doğrulama:** Giriş öncesindeki oturum kimliği korunarak sisteme giriş yapıldığında uygulamanın oturum kimliğini yenilemediği ve Session Fixation zafiyetine açık olduğu doğrulandı. Ardından zayıf korunan Django yönetim paneline (`http://172.16.107.45:9005/admin/`) `admin` yetkisiyle erişilerek **Authentication and Authorization → Users → Add user** adımlarıyla yeni bir hesap (`miraycobanoglu`) oluşturuldu ve kullanıcı listesinde tüm hesapların e-posta adresleriyle birlikte görüntülendiği teyit edildi.
* **Çözüm Önerisi:** Kullanıcı girişi veya yetki değişikliği gerçekleştiğinde mevcut oturum kimliği mutlaka geçersiz kılınmalı ve sunucu tarafından yeni bir Session ID üretilmelidir.
