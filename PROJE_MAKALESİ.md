[proje_makalesi.md](https://github.com/user-attachments/files/35976903/proje_makalesi.md)
#  Akıllı Kan Bağışı ve Acil Kan Eşleştirme Sistemi

## 1. Problem Tanımı
Acil kan ihtiyacı durumlarında doğru kan grubuna sahip, bağış yapmaya uygun (sağlık kriterlerini karşılayan ve son bağış süresini doldurmuş) gönüllü bağışçılara en hızlı şekilde ulaşmak hayati önem taşır. Günümüzde kan talepleri çoğunlukla sosyal medya duyuruları, mesajlaşma grupları veya hastanelerin geleneksel çağrı yöntemleriyle yapılmaktadır. Bu durum şu temel sorunlara yol açmaktadır:

* **Zaman Kaybı:** Acil durumlarda kan arayışı dağınık platformlarda yapıldığı için kritik dakikalar kaybedilmektedir.
* **Konum Uyumsuzluğu:** Duyuruyu gören kişilerin çoğu hastaneye uzak mesafede olduğu için fiili olarak bağışa katılamamaktadır.
* **Uygunluk Belirsizliği:** Kan grubu uysa dahi, kişinin kronik rahatsızlığı, ilaç kullanımı veya yakın zamanda kan vermiş olması gibi nedenlerle bağışa uygun olup olmadığı önceden bilinmemektedir.
* **Veri ve İletişim Eksikliği:** Hastaneler, kan merkezleri ve gönüllü bağışçılar arasında anlık, çift yönlü ve doğrulanmış bir iletişim ağı bulunmamaktadır.

---

## 2. Çözüm Mimarisi
Önerilen **Akıllı Kan Bağışı Sistemi**, yapay zeka destekli eşleştirme algoritmaları ve konum tabanlı anlık bildirim teknolojilerini kullanarak kan ihtiyacı olan kurumlar ile uygun bağışçıları saniyeler içinde bir araya getiren web ve mobil tabanlı bir platformdur.

### Sistemin Temel Bileşenleri ve İşleyişi:
1. **Akıllı Eşleştirme ve Önceliklendirme Motoru:**
   * Hastane veya yetkili sağlık personeli tarafından acil kan talebi girildiğinde sistem; **kan grubu uyumluluğu**, **coğrafi yakınlık (mesafe/trafik süresi)**, **bağışçının son bağış tarihi** ve **sağlık uygunluk durumu** parametrelerini analiz ederek en uygun adayları puanlar ve sıralar.
2. **Konum Tabanlı Anlık Bildirim (Geofencing & Push Notification):**
   * Sadece ilgili kan grubuna sahip ve hastaneye belirli bir yarıçap (örneğin 5-15 km) içindeki uygun bağışçılara acil durum bildirimi gönderilir. Böylece gereksiz bildirim kirliliği önlenir.
3. **Ön Tarama ve Uygunluk Kontrol Modülü:**
   * Bağışçı adayları, uygulama üzerinden kısa bir dijital sağlık/uygunluk anketini (son 3 ayda kan verme durumu, ilaç kullanımı, ateş vb.) onaylayarak hastaneye gitmeden önce ön elemeden geçer.
4. **Canlı Takip ve Randevu Yönetimi:**
   * Bildirimi onaylayan bağışçı için sistem otomatik bir QR kodlu hızlı geçiş/randevu oluşturur ve hastaneye tahmini varış süresini (ETA) sağlık personeline bildirir. İhtiyaç karşılandığında diğer adaylara sürecin tamamlandığı bilgisi iletilir.
5. **Oyunlaştırma (Gamification) ve Sadakat Sistemi:**
   * Düzenli kan bağışını teşvik etmek amacıyla bağışçılara rozetler, hayat kurtarma puanları ve düzenli bağış hatırlatıcıları sunulur.

### Teknik Mimari Özeti:
* **İstemci Katmanı (Frontend):** Kullanıcı dostu mobil uygulama (bağışçılar için) ve yönetim paneli (hastaneler ve kan merkezleri için).
* **Sunucu Katmanı (Backend & API):** RESTful API mimarisi, rol tabanlı yetkilendirme (RBAC) ve gerçek zamanlı bildirim servisleri (WebSocket / Firebase Cloud Messaging).
* **Veri ve Akıllı Karar Katmanı:** İlişkisel veritabanı (kullanıcı, bağış geçmişi, hastane kayıtları) ve coğrafi sorgulama (PostGIS / Geospatial indeksleme) destekli eşleştirme algoritması.
* **Güvenlik Katmanı:** KVKK ve sağlık verisi gizliliği standartlarına uygun uçtan uca şifreleme ve kimlik doğrulama mekanizmaları.

---

## 3. Hedef Kitle
Sistem, kan tedarik zincirindeki tüm paydaşlara hitap edecek şekilde tasarlanmıştır:

* **Gönüllü Kan Bağışçıları:** Düzenli kan veren veya acil durumlarda çevresindeki insanlara yardım etmek isteyen 18-65 yaş arası sağlıklı bireyler.
* **Hastaneler ve Kan Merkezleri:** Acil servisler, ameliyathaneler, hematoloji/onkoloji birimleri ve Kızılay gibi kan tedarik kuruluşları.
* **Hasta ve Hasta Yakınları:** Acil kan ihtiyacı doğduğunda güvenilir ve hızlı bir şekilde donör arayışına giren bireyler.
* **Sivil Toplum Kuruluşları (STK) ve Üniversite Toplulukları:** Kan bağışı kampanyaları düzenleyen gönüllü organizasyonlar.

---

## 4. Kazanımlar ve Beklenen Etkiler
Projenin hayata geçirilmesiyle birlikte sağlık ekosistemi ve toplum açısından şu somut kazanımlar elde edilecektir:

* **Hayati Zaman Tasarrufu:** Doğru bağışçıya ulaşma süresinin saatlerden dakikalara indirilmesiyle acil müdahalelerde ölüm oranlarının azaltılması.
* **Yüksek Eşleşme Verimliliği:** Ön uygunluk kontrolü ve konum filtresi sayesinde hastaneye giden bağışçıların reddedilme oranının minimuma indirilmesi.
* **Sürdürülebilir Bağış Kültürü:** Düzenli hatırlatmalar ve oyunlaştırma mekanizmaları ile tek seferlik bağışçıların düzenli kan bağışçılarına dönüştürülmesi.
* **Operasyonel Yükün Azalması:** Sağlık personelinin telefon trafiği ve manuel duyuru süreçleriyle vakit kaybetmesinin önlenmesi, stok ve talep yönetiminin dijitalleşmesi.
* **Veriye Dayalı Planlama:** Bölgesel ve mevsimsel kan ihtiyacı istatistiklerinin analiz edilerek kritik stok seviyeleri oluşmadan proaktif bağış kampanyaları düzenlenebilmesi.
