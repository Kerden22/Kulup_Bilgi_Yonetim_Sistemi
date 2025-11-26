
## KBS – Kulüp Bilgi Yönetim Sistemi

  

Kulüp Bilgi Yönetim Sistemi (KBS), üniversite öğrencileri ve SKS birimleri için geliştirilmiş, kulüp ve topluluk süreçlerini tek bir çatı altında toplayan bir web uygulamasıdır. Amaç; kulüplerin üyelik, etkinlik, duyuru ve resmi karar süreçlerini dijitalleştirerek hem öğrenciler hem de idari birimler için daha şeffaf ve takip edilebilir bir yapı sunmaktır.

  
  

Youtube: https://www.youtube.com/watch?v=v6OLMKyyJC8


## Genel Bakış

  

KBS iki ana katmandan oluşur:

  

-  **Frontend (`/src`)** – React 19 + TypeScript, TailwindCSS, React Router 7, Axios. Dashboard, kulüp detay sayfaları, üyelik başvuru ve onay ekranları, şifre sıfırlama adımları ve koyu/açık tema yönetimi bu katmanda yer alır.

-  **Backend (`/backend`)** – FastAPI, SQLAlchemy 2, PostgreSQL. Kullanıcılar, kulüpler, etkinlikler, duyurular, kararlar, üniversite birimleri, dosya yükleme ve şifre sıfırlama gibi tüm iş kuralları ve veri modelleri bu katmanda çalışır.

  

Destekleyen yapılar:

  

-  **`database/`** – Veritabanı şemasını ve örnek verileri oluşturan SQL ve Python scriptleri.

- **`upload/`** – Kulüplerin yüklediği logo gibi medya dosyalarının tutulduğu klasör.

  

Bu mimari sayesinde frontend tamamen API üzerinden haberleşir; böylece istenirse ileride farklı arayüzler (mobil uygulama, farklı bir web istemcisi vb.) aynı backend’i kullanarak sisteme entegre olabilir.

  
  

## Ne İşe Yarar?

  

### Kulüpler ve Üyelikler

  

- Üniversitedeki tüm kulüplerin listelenmesi, kategorilere ayrılması ve detaylarının görüntülenmesini sağlar.

- Öğrenciler kulüplere **online üyelik başvurusu** yapabilir; başvurular kulüp yetkilileri tarafından onaylanır veya reddedilir.

- Üyelik iptali ve iptal onayı süreçleri sistem üzerinden takip edilir; böylece hangi öğrencinin hangi dönemde hangi kulüpte aktif olduğu geriye dönük olarak da izlenebilir.

- Kulüp yönetim kurulu ve denetim kurulu üyeleri dönem bazlı olarak sistemde tutulur; kim hangi dönemde hangi görevi üstlenmiş net şekilde görülebilir.

  

### Etkinlik Yönetimi

  

- Kulüpler, üniversite içinde gerçekleştirecekleri etkinlikleri sistem üzerinden tanımlar.

- Etkinlik türü, kategorisi, mekânı, konuşmacısı, talep edilen destekler gibi bilgiler standart bir form üzerinden toplanır.

- Etkinliklerin onay süreci (bekliyor, onaylandı, reddedildi, süresi doldu vb.) izlenebilir; geçmiş etkinlikler arşivlenir.

  

### Duyurular ve Kararlar

  

- Üniversite birimleri (örneğin fakülteler veya SKS), öğrencilere ve kulüplere yönelik duyuruları sistem üzerinden yayınlar.

- Karar modülü ile, özellikle resmi nitelikteki kurul veya yönetim kararları sistemde kayıt altına alınabilir; bölüm ve kategori bazlı filtrelenebilir.

  

### Üniversite Yapısı

  

- Fakülteler, bölümler ve akademik dönemler (örneğin 2024-2025 Güz/Bahar) sistemde tanımlıdır.

- Bu yapı; kulüplerin hangi fakülte/bölüm öğrencilerine açık olduğunu veya hangi dönemde hangi yönetim/denetim kurulunun görev yaptığını ilişkilendirmek için kullanılır.

  

### Kullanıcı Hesapları ve Güvenlik

  

- Öğrenciler üniversite e-posta adresleri ile sisteme kayıt olur ve giriş yapar.

- Roller (örneğin sistem yöneticisi, kulüp başkanı, normal üye vb.) backend tarafında yönetilir ve yetkiler buna göre şekillenir.

- Şifresini unutan kullanıcılar için **e-posta ile kod gönderilen** bir şifre sıfırlama akışı vardır; kullanıcılar bu kodu girerek yeni şifre belirleyebilir.

  
  

## Katmanların Rolü

  

### Frontend Katmanı (`/src`)

  

Bu katman, kullanıcının gördüğü tüm ekranlardan sorumludur:

  

-  **Giriş/Kayıt/Şifre Sıfırlama**: Modern bir login ekranı, kayıt formu ve üç adımlı (e-posta, kod doğrulama, yeni şifre) şifre sıfırlama süreci.

-  **Dashboard**: Kulüpler, duyurular, kararlar, etkinlikler ve kullanıcılar için sekmeli bir ana kontrol paneli.

-  **Detay Sayfaları**: Kulüp detayları, üye listeleri, yönetim/denetim kurulları, etkinlik detayları gibi daha ayrıntılı ekranlar.

-  **Tema Yönetimi**: Açık ve koyu tema arasında geçiş yapılabilir; tercih tarayıcıda saklanır.

  

Amaç; teknik detaya girmeden, son kullanıcı için sade ve anlaşılır bir arayüz sunmaktır.

  

### Backend Katmanı (`/backend`)

  

Bu katman, sistemin "beyni" gibidir ve tüm iş kuralları burada tanımlıdır:

  

-  **Modeller (models)**: Kullanıcı, rol, kulüp, kulüp üyeliği, yönetim kurulu, denetim kurulu, etkinlik, etkinlik yeri/türü/kategorisi, duyuru, karar, fakülte, bölüm, akademik dönem ve şifre sıfırlama gibi kavramların veritabanı tabloları.

- **Router’lar (routers)**: Her iş alanı için ayrı modüller (örneğin `users`, `clubs`, `events`, `announcements`, `decisions`, `university`, `upload`, `password_reset`) ile okunabilir ve genişletilebilir bir API yapısı.

-  **Servisler (services)**: Örneğin şifre sıfırlama e-postalarını gönderen mail servisi gibi, tekrarlanan iş mantıklarının merkezi olarak toplandığı katman.

  

Bu yapı sayesinde; kulüp yönetimi, etkinlik onayı veya şifre sıfırlama gibi süreçler net kurallar ile API seviyesinde tanımlanır ve frontend bunları sadece kullanır.

  
  

## Hangi Problemleri Çözüyor?

  

- Kulüp üyelikleri ve yönetimlerinin Excel dosyaları, kağıt formlar veya dağınık e-postalar yerine tek bir sistemde tutulmasını sağlar.

- Etkinlik taleplerinin kim tarafından, ne zaman açıldığı ve hangi aşamada olduğu net şekilde izlenebilir.

- Resmi duyuru ve kararlar geriye dönük olarak daha kolay bulunur; arama ve filtreleme imkânı sağlar.

- Öğrencilerin hangi kulüplerde aktif olduğu, hangi dönemde hangi görevi üstlendiği sade bir arayüz üzerinden izlenebilir.

- Şifre unutma ve erişim kaybı gibi durumlar için güvenli bir self-servis çözüm sunar.

  
  

## Genel Değerlendirme

  

KBS, bir üniversitedeki kulüp ekosistemini uçtan uca dijitalleştirmeyi hedefleyen, modüler ve genişletilebilir bir uygulamadır. Hem öğrenci deneyimini iyileştirmeyi hem de SKS/idari birimlerin iş yükünü azaltmayı amaçlar. Kod tarafı React ve FastAPI üzerine kuruludur; ancak bu README, projeyi kullanan veya inceleyen kişiler için daha çok **ne işe yaradığına** ve **nasıl bir yapıda kurgulandığına** odaklanır.

###  Mahmut Kerem Erden - k.erden03@gmail.com
