# ŞANTİYE TAKİP SİSTEMİ
## Proje Tanıtım ve Kapsam Makalesi

### 1. Projenin Tanımı

Şantiye Takip Sistemi, inşaat firmalarının yürüttükleri projeleri ve şantiyelerde gerçekleşen günlük faaliyetleri tek bir dijital platform üzerinden yönetebilmelerini sağlayan web tabanlı bir yönetim yazılımıdır.

Sistem; şantiye yönetimi, personel takibi, görev dağılımı, malzeme ve stok yönetimi, gelir-gider takibi ve günlük raporlama gibi temel işletme süreçlerini bir araya getirmeyi amaçlamaktadır.

Platformun farklı büyüklükteki inşaat firmalarının ihtiyaçlarına cevap verebilecek şekilde geliştirilmesi hedeflenmektedir. Küçük işletmeler temel takip özelliklerinden yararlanabilirken, daha büyük işletmeler birden fazla şantiyeyi merkezi olarak yönetebilecektir.

### 2. Problem Tanımı

İnşaat sektöründe birden fazla şantiyenin yönetilmesi; personel, malzeme, iş programı, bütçe ve günlük faaliyetlerin düzenli olarak takip edilmesini gerektirmektedir.

Bu süreçlerin farklı dosyalar, tablolar, mesajlaşma uygulamaları veya manuel kayıt yöntemleriyle yürütülmesi çeşitli sorunlara neden olabilmektedir.

Başlıca problemler şunlardır:

- Şantiyelerde gerçekleşen çalışmaların düzenli takip edilememesi.
- Personel görevlerinin ve sorumluluklarının yönetiminde yaşanan zorluklar.
- Malzeme giriş ve çıkışlarının kontrolünde yaşanan eksiklikler.
- Gelir, gider ve bütçe bilgilerinin farklı ortamlarda tutulması.
- Günlük şantiye faaliyetlerinin raporlanmasının zaman alması.
- Birden fazla şantiyenin genel durumunun tek noktadan görüntülenememesi.
- Bilgilerin dağınık tutulması nedeniyle geçmiş kayıtlara ulaşmanın zorlaşması.

Bu problemler işletmelerin zaman kaybetmesine, kaynakların verimsiz kullanılmasına ve yönetim süreçlerinin zorlaşmasına neden olabilmektedir.

### 3. Projenin Amacı ve Sunulan Çözüm

Projenin temel amacı, şantiye yönetim süreçlerini dijital ortama taşıyarak daha düzenli, hızlı ve kontrollü bir yönetim imkânı sunmaktır.

Bu amaç doğrultusunda geliştirilecek sistem aşağıdaki çözümleri sunacaktır:

- Şantiyelerin dijital ortamda oluşturulması ve yönetilmesi.
- Personel bilgilerinin ve görevlerinin takip edilmesi.
- Yapılacak işlerin kaydedilmesi ve ilerleme durumlarının izlenmesi.
- Malzeme stoklarının ve hareketlerinin kontrol edilmesi.
- Gelir ve gider kayıtlarının tutulması.
- Günlük şantiye faaliyetlerinin raporlanması.
- Birden fazla şantiyenin merkezi yönetim panelinden görüntülenmesi.
- Şantiye faaliyetlerine ilişkin istatistiklerin ve raporların sunulması.

Böylece işletmelerin farklı ortamlarda tuttuğu kayıtların tek bir platformda birleştirilmesi hedeflenmektedir.

### 4. Çözüm Mimarisi

Proje, web tabanlı ve modüler bir yazılım mimarisi kullanılarak geliştirilecektir.

Sistemin temel mimarisi üç ana bölümden oluşacaktır:

**4.1. Kullanıcı Arayüzü (Front-End)**

Kullanıcıların sistemle etkileşim kurduğu bölümdür.

Bu bölümde şirket yönetim paneli, şantiye listeleri, personel ekranları, görev takip sayfaları, malzeme yönetimi ve raporlama ekranları bulunacaktır.

Arayüzün bilgisayar, tablet ve telefon ekranlarına uyumlu olması hedeflenmektedir.

**4.2. Uygulama ve İş Mantığı (Back-End)**

Kullanıcı işlemlerinin, veri kontrollerinin, yetkilendirme süreçlerinin ve sistem içerisindeki işlemlerin yönetildiği bölümdür.

Kullanıcıların yetkilerine göre işlem yapabilmesi ve şirketlerin yalnızca kendi verilerine erişebilmesi sağlanacaktır.

**4.3. Veritabanı ve Veri Yönetimi**

Sistemde bulunan şirket, kullanıcı, şantiye, personel, görev, malzeme, stok, finans ve rapor bilgilerinin düzenli şekilde saklanacağı bölümdür.

Veriler ilişkisel bir veritabanında tutulacak ve kullanıcı erişimleri güvenlik politikalarıyla sınırlandırılacaktır.

### 5. Hedef Kitle

Şantiye Takip Sistemi, farklı büyüklüklerdeki inşaat işletmelerine hitap edecek şekilde tasarlanmaktadır.

**Küçük ölçekli inşaat firmaları:**

Personel, malzeme, gider ve günlük faaliyetlerini düzenli takip etmek isteyen küçük işletmeler.

**Orta ölçekli inşaat firmaları:**

Birden fazla şantiyeyi, çalışanları, görevleri ve bütçeleri birlikte yönetmek isteyen işletmeler.

**Büyük ölçekli inşaat şirketleri:**

Birden fazla projeyi merkezi olarak takip etmek, yetkilendirme yapmak ve kapsamlı raporlar elde etmek isteyen şirketler.

Sistemin temel kullanıcıları şirket yöneticileri, şantiye şefleri ve yetkilendirilmiş çalışanlar olacaktır.

### 6. Temel Sistem Modülleri

**6.1. Şirket Yönetimi**

Şirket hesabının oluşturulması, kullanıcıların yönetilmesi ve şirket bilgilerinin düzenlenmesi.

**6.2. Şantiye Yönetimi**

Yeni şantiye oluşturma, şantiye bilgilerini düzenleme ve mevcut şantiyelerin durumlarını takip etme.

**6.3. Personel Yönetimi**

Çalışan bilgilerinin kaydedilmesi, personel görevlerinin belirlenmesi ve personel kayıtlarının yönetilmesi.

**6.4. Görev ve İş Takibi**

Şantiyelerde yapılacak işlerin oluşturulması, sorumluların belirlenmesi ve görevlerin tamamlanma durumlarının izlenmesi.

**6.5. Malzeme ve Stok Yönetimi**

Şantiyelerde kullanılan malzemelerin kaydedilmesi, stok giriş ve çıkışlarının takip edilmesi ve mevcut stok durumunun görüntülenmesi.

**6.6. Finans Yönetimi**

Şantiyelere ait gelir, gider ve bütçe kayıtlarının tutulması ve finansal durumun takip edilmesi.

**6.7. Günlük Raporlama**

Şantiyelerde gün içerisinde gerçekleştirilen faaliyetlerin, çalışmaların ve karşılaşılan sorunların raporlanması. Gerektiğinde raporlara fotoğraf eklenebilmesi.

**6.8. Yönetim ve Analiz Paneli**

Şirketin şantiyelerine ait genel durumun, görevlerin, stokların ve finansal bilgilerin özetlenerek görüntülenmesi.

### 7. Güvenlik ve Veri Koruma

Sistem içerisinde farklı şirketlere ait veriler bulunacağı için veri güvenliği önemli bir geliştirme önceliğidir.

Bu doğrultuda:

- Kullanıcı kayıt ve giriş işlemleri güvenli şekilde gerçekleştirilecektir.
- Kullanıcıların yetkileri doğrultusunda işlem yapması sağlanacaktır.
- Şirketlerin verileri birbirinden ayrılacaktır.
- Yetkisiz veri erişimleri engellenecektir.
- Veritabanı erişim politikaları uygulanacaktır.
- Hassas bilgiler güvenli şekilde yönetilecektir.

### 8. Projenin Kazanımları

Projenin tamamlanmasıyla birlikte aşağıdaki kazanımların elde edilmesi hedeflenmektedir:

- Şantiye yönetim süreçlerinin dijital ortama aktarılması.
- İşletmelerin farklı kayıt sistemleri yerine tek bir platform kullanabilmesi.
- Personel ve görev takibinin kolaylaştırılması.
- Malzeme ve stok kontrolünün daha düzenli yapılması.
- Gelir ve gider bilgilerinin merkezi olarak takip edilmesi.
- Günlük faaliyetlerin kayıt altına alınması.
- Birden fazla şantiyenin tek panelden yönetilebilmesi.
- Yönetim süreçlerinde zaman ve iş gücü tasarrufu sağlanması.
- İşletmelerin daha düzenli ve veriye dayalı kararlar alabilmesine katkı sağlanması.

### 9. Projenin Gelecekteki Geliştirme Potansiyeli

İlk sürümün tamamlanmasının ardından sistemin ticari bir yazılıma dönüştürülmesi hedeflenmektedir.

Gelecekte aşağıdaki özelliklerin eklenmesi değerlendirilebilir:

- Abonelik ve paket yönetimi.
- Gelişmiş finansal raporlama.
- Yapay zekâ destekli rapor analizi.
- Otomatik bildirim sistemi.
- Gelişmiş personel ve çalışma takibi.
- Mobil uygulama.
- Gelişmiş proje planlama ve analiz araçları.

Bu özellikler ilk sürümün kapsamı dışında tutulacak ve ihtiyaçlara göre sonraki geliştirme aşamalarında değerlendirilecektir.

### 10. Sonuç

Şantiye Takip Sistemi, inşaat sektöründeki yönetim ve takip süreçlerini tek bir dijital platformda birleştirmeyi amaçlayan web tabanlı bir yazılım projesidir.

Proje kapsamında şantiye, personel, görev, malzeme, stok, finans ve raporlama süreçlerinin bir arada yönetilebildiği bir sistem geliştirilecektir.

Güvenlik, performans, kullanıcı deneyimi ve tasarım kalitesi temel geliştirme ilkeleri olarak benimsenmiştir.

Projenin yalnızca akademik bir çalışma olarak kalmayıp gelecekte farklı büyüklükteki inşaat işletmelerinin kullanabileceği ticari bir ürüne dönüştürülmesi hedeflenmektedir.