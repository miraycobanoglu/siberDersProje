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

# Hafta 11: Web Uygulama Güvenliği ve Zafiyet Analizi

Bu çalışmada hedef web uygulaması (`http://172.16.107.45:9005`) üzerinde temel web güvenlik zafiyetleri test edilmiş, doğrulama adımları ekran görüntüleriyle belgelenmiş ve her zafiyet için çözüm önerileri sunulmuştur. Her zafiyete ait kanıt dosyaları ilgili alt klasörde yer almaktadır.

---

## 1. SQL Injection
* **Nedir:** Kullanıcıdan alınan girdilerin doğrulanmadan ve parametrelendirilmeden doğrudan veritabanı sorgularına eklenmesi sonucu, saldırganın SQL sorgu mantığını manipüle ederek veritabanından yetkisiz veri çekmesi veya kimlik doğrulamayı atlamasıdır.
* **Adım Adım Uygulama:**
  1. SQL Injection endpoint'indeki `username` parametresine tırnak işaretini kapatıp koşulu her zaman doğru (`True`) yapan bir payload girildi: `http://172.16.107.45:9005/sql/?username=%27%20OR%20%271%27=%271` (`' OR '1'='1`).
  2. Uygulama enjekte edilen SQL mantığını doğrudan çalıştırarak veritabanındaki kaydı ekrana döndürdü.
  3. Dönen çıktıda `nimda` kullanıcısına ait parola özeti (`pbkdf2_sha256$1000000$...`), e-posta adresi (`sametgumusaydin@gmail.com`) ve yetki durumları açıkça görüntülendi.
* **Çözüm:** Veritabanı sorgularında kullanıcı girdileri metin birleştirme (string concatenation) ile eklenmemeli; **Prepared Statements (Parametreli Sorgular)** veya güvenli ORM yapıları kullanılmalıdır.

---

## 2. Reflected Cross-Site Scripting (XSS)
* **Nedir:** Kullanıcıdan gelen girdilerin (URL parametresi, form alanı vb.) herhangi bir filtreleme veya HTML kodlaması (encoding) uygulanmadan doğrudan web sayfasına yansıtılmasıdır. Saldırgan bu yolla kurbanın tarayıcısında zararlı JavaScript kodu çalıştırabilir.
* **Adım Adım Uygulama:**
  1. XSS endpoint'ine `comment` parametresi ile bir metin gönderildi: `http://172.16.107.45:9005/xss/?comment=Merhaba`.
  2. Uygulama, URL'den aldığı parametreyi hiçbir işlemden geçirmeden sayfaya `Yorum: Merhaba` şeklinde doğrudan yansıttı.
  3. Girdinin temizlenmeden DOM üzerine basılması, bu alana `<script>alert(1)</script>` gibi JavaScript payload'larının enjekte edilebileceğini ve Reflected XSS zafiyetinin bulunduğunu doğruladı.
* **Çözüm:** Kullanıcıdan gelen tüm veriler ekrana yazdırılmadan önce bağlama uygun şekilde **HTML Encode** edilmeli ve tarayıcı tarafında **Content-Security-Policy (CSP)** başlıkları uygulanmalıdır.

---

## 3. Cross-Site Request Forgery (CSRF)
* **Nedir:** Kurbanın hedef sitede aktif bir oturumu varken, saldırganın hazırladığı harici bir sayfa üzerinden kurbanın haberi ve onayı olmadan hedef uygulamaya yetkili istek gönderilmesidir. Sunucu isteğin kaynağını ve kullanıcı niyetini doğrulamadığı için işlemi gerçekleştirir.
* **Adım Adım Uygulama:**
  1. Hedef uygulamadan bağımsız yerel bir HTML test sayfası (`csrf_test.html`) oluşturuldu.
  2. Sayfa içerisine hedef endpoint'e (`http://172.16.107.45:9005/csrf/`) `POST` isteği gönderen bir form ve **"Laboratuvar isteğini gönder"** butonu eklendi.
  3. Harici sayfa tarayıcıda açılıp butona tıklandığında sunucu doğrudan **"CSRF korumasız POST alındı"** yanıtını döndü.
  4. Farklı bir kaynaktan gönderilen `POST` isteğinin token doğrulaması olmadan kabul edilmesi CSRF zafiyetini kanıtladı.
* **Çözüm:** Her form işleminde sunucu taraflı üretilen, tahmin edilemez ve tekil **CSRF Token** kullanılmalı; oturum çerezlerinde `SameSite=Strict` veya `SameSite=Lax` niteliği aktif edilmelidir.

---

## 4. Session Fixation ve Yönetim Paneli Erişimi
* **Nedir:** Uygulamanın, kullanıcı giriş yaptıktan sonra mevcut oturum kimliğini (Session ID) yenilememesi ve yönetim panelinin zayıf/sabit kimlik bilgileriyle korunması sonucu saldırganın oturumu devralıp yönetimsel yetkiler elde etmesidir.
* **Adım Adım Uygulama:**
  1. Zayıf oturum ve erişim kontrolleri üzerinden Django yönetim paneline (`http://172.16.107.45:9005/admin/`) `admin` yetkisiyle erişim sağlandı.
  2. **Authentication and Authorization → Users → Add user** adımları izlenerek `miraycobanoglu` kullanıcı adıyla yeni bir hesap oluşturuldu.
  3. Kullanıcı listesinde (`http://172.16.107.45:9005/admin/auth/user/`) yeni hesabın eklendiği ve sistemdeki tüm kayıtlı kullanıcıların kullanıcı adı, ad-soyad ve e-posta bilgilerinin görüntülendiği doğrulandı.
* **Çözüm:** Kullanıcı girişi gerçekleştiği anda eski oturum sonlandırılıp sunucu tarafından yeni bir **Session ID** atanmalıdır. Varsayılan/sabit yönetici hesapları kaldırılmalı, yönetim panelleri güçlü parola politikaları ve çok faktörlü kimlik doğrulama (MFA) ile korunmalıdır.

---

## 5. Insecure Direct Object Reference (IDOR)
* **Nedir:** Uygulamanın veritabanı nesnelerine URL üzerindeki doğrudan bir referans (`user_id`) ile erişim sağlarken, isteği yapan kullanıcının bu veriye erişim yetkisi olup olmadığını kontrol etmemesidir.
* **Adım Adım Uygulama:**
  1. Tarayıcı adres çubuğundan IDOR endpoint'ine doğrudan `user_id` parametresi ile istek gönderildi: `http://172.16.107.45:9005/idor/?user_id=1`.
  2. Sunucu herhangi bir yetki doğrulaması yapmadan `1` numaralı kullanıcıya ait bilgileri ekrana döndürdü: `Kullanıcı: nimda, Email: sametgumusaydin@gmail.com`.
  3. Oturum veya yetki kontrolü olmadan parametre üzerinden başka kullanıcıların verilerine ulaşılabilmesi IDOR zafiyetini kanıtladı.
* **Çözüm:** Her veri erişim isteğinde sunucu tarafında oturum sahibi kullanıcının yetkisi (**Access Control**) doğrulanmalı ve tahmin edilebilir sıralı ID'ler yerine **UUID** gibi rastgele tanımlayıcılar tercih edilmelidir.

---

## 6. Clickjacking
* **Nedir:** Hedef web sayfasının, saldırganın kontrolündeki başka bir sayfada görünmez veya yarı saydam bir `<iframe>` içerisine gömülerek kullanıcının farkında olmadan hedef sayfadaki öğelere tıklamaya yönlendirilmesidir.
* **Adım Adım Uygulama:**
  1. Hedef uygulamayı (`http://172.16.107.45:9005/clickjacking/`) bir `<iframe>` içerisine gömen harici bir HTML test sayfası (`clickjacking_test.html`) oluşturuldu.
  2. Hazırlanan harici test sayfası tarayıcıda açılarak `<iframe>` katmanının sayfa üzerinde konumlandığı ve çerçeveleme (framing) davranışı test edildi.
* **Çözüm:** Sunucu HTTP yanıt başlıklarına `X-Frame-Options: DENY` (veya `SAMEORIGIN`) ya da modern tarayıcılar için `Content-Security-Policy: frame-ancestors 'self'` direktifi eklenmelidir.

  ------------------------------------------------------------------------------------------------------------------

# SON DERS DENEYLER --> Mini SIEM v2: Wireshark ve TShark ile Ağ Trafiği Analizi

## Genel Bakış
Bu laboratuvar çalışmasında, **Wireshark** ve **TShark** kullanılarak yakalanan ağ trafiğinin Python tabanlı kural motoru (`mini_siem_v2.py`) ile analiz edilmesi, üretilen güvenlik alarmlarının paket düzeyinde doğrulanması ve **yanlış alarm (False Positive / False Negative)** kavramlarının anlaşılması amaçlanmıştır. Uygulama tam kapsamlı bir kurumsal SIEM değil, eğitim amaçlı kural tabanlı bir ağ tespit motorudur.

## Kullanılan Araçlar
* **Python 3** (`mini_siem_v2.py`)
* **Wireshark** (Paket yakalama ve görsel analiz)
* **TShark** (Komut satırı üzerinden paket okuma ve canlı analiz)

---

## Yapılan Deneyler

### 1. Deney 1 — Wireshark ile Paket Yakalama
* **Amacı:** Analiz edilecek örnek ağ trafiğini oluşturmak ve kayıt altına almak.
* **Nasıl Yapıldı:** Wireshark üzerinden aktif ağ arayüzü (Ethernet/Wi-Fi) seçilerek 30–60 saniyelik normal internet trafiği yakalandı ve `trafik.pcapng` adıyla `mini_siem_v2.py` ile aynı klasöre kaydedildi. Arayüz adı, toplam paket sayısı ve gözlemlenen temel protokoller not edildi.

### 2. Deney 2 — PCAP Dosyası Analizi (Çevrimdışı Analiz)
* **Amacı:** Kaydedilmiş ağ trafiğini kural tabanlı tespit motorundan geçirerek olası anormallikleri ve alarmları görmek.
* **Nasıl Yapıldı:** Terminalden `python mini_siem_v2.py --pcap trafik.pcapng` komutu çalıştırıldı. Program paketleri TShark üzerinden okuyup kuralları uyguladı; toplam paket, alarm ve bilinen ARP IP sayılarını raporladı. Alarm oluşması durumunda kayıtlar `siem_alerts.log` dosyasına yazıldı.

### 3. Deney 3 — Canlı Trafik Analizi
* **Amacı:** Kayıtlı dosya analizi ile gerçek zamanlı ağ izleme arasındaki farkı gözlemlemek.
* **Nasıl Yapıldı:** `tshark -D` ile arayüzler listelendi ve `python mini_siem_v2.py --interface <arayüz>` komutuyla canlı trafik dinlendi. Normal trafik akarken oluşan çıktılar anlık olarak takip edildi ve `Ctrl+C` ile durduruldu.

### 4. Deney 4 — Alarmların Wireshark ile Doğrulanması
* **Amacı:** Otomatik üretilen alarmlara körü körüne güvenmek yerine, ilgili paketleri Wireshark'ta inceleyerek gerçekten bir anomali olup olmadığını kanıtlamak.
* **Nasıl Yapıldı:** `trafik.pcapng` dosyası Wireshark'ta açıldı. `arp`, `icmp`, `tcp.flags.syn == 1 && tcp.flags.ack == 0`, `dns.flags.response == 0`, `http.request`, `http.response.code == 401` gibi Display Filter ifadeleriyle protokoller incelendi; paket numarası, zaman ve başlık bilgileri üzerinden doğrulama yapıldı.

### 5. Deney 5 — Sliding Time Window ve Eşik Değerleri
* **Amacı:** Zaman penceresi (`WINDOW = 10` saniye) ve eşik (threshold) değerlerinin alarm hassasiyetini nasıl etkilediğini görmek.
* **Nasıl Yapıldı:** Aynı PCAP dosyası sırasıyla **varsayılan**, **düşük (3)** ve **yüksek (100)** eşik değerleriyle analiz edilerek alarm sayıları karşılaştırıldı. Eşiği düşürmenin gereksiz alarmları (**False Positive**), yükseltmenin ise gerçek olayları kaçırma riskini (**False Negative**) nasıl artırabileceği değerlendirildi.

### 6. Deney 6 — SOC Analisti Vaka Raporu
* **Amacı:** Teknik paket bulgularını bir güvenlik analisti (SOC) bakış açısıyla yorumlayıp raporlamak.
* **Nasıl Yapıldı:** Analizden seçilen bir alarm veya normal trafik gözlemi için; olay zamanı, kaynak/hedef IP, protokol ve OSI katmanı, paket numarası, gözlenen delil, alternatif normal açıklama (ör. DHCP kaynaklı MAC değişimi), risk değerlendirmesi ve müdahale önerisi içeren bir vaka raporu hazırlandı.

---

## Notlar ve Sınırlamalar
* Çalışma yalnızca izinli yerel trafik veya sağlanan PCAP dosyaları üzerinde yapılmış, aktif saldırı/tarama gerçekleştirilmemiştir.
* `mini_siem_v2.py` IPv4 ağırlıklı ve sezgisel kurallarla çalışır; TLS trafiğini çözme (decryption) veya otomatik engelleme özelliği içermez.
