[proje_makalesi_md.md](https://github.com/user-attachments/files/35978088/proje_makalesi_md.md)
# Yapay Zeka Destekli Akıllı Kan Bağışı ve Acil Eşleştirme Uygulaması

## 1. Problem Tanımı ve Motivasyon
Acil kan ihtiyacı durumlarında en kritik faktör **zamandır**. Geleneksel kan bağışı süreçlerinde hastaneler veya hasta yakınları sosyal medya duyurularına, manuel telefon aramalarına ve statik veri tabanlarına bağımlı kalmaktadır. Bu durum:
* Uygun kan grubuna sahip gönüllü bağışçılara ulaşmada ciddi gecikmelere,
* Mesafe ve ulaşım süresi hesaplanmadığı için acil müdahale penceresinin kaçırılmasına,
* Bağışçının son bağış tarihi veya sağlık durumu gibi uygunluk kriterlerinin anlık doğrulanamamasına yol açmaktadır.

Bu proje, acil kan talebi oluşturan sağlık kuruluşları/hasta yakınları ile en yakın ve en uygun gönüllü bağışçıları **anlık bildirimler ve yapay zeka destekli önceliklendirme algoritması** üzerinden buluşturan bir **Uygulama (Mobil / Masaüstü)** çözümü sunmayı amaçlamaktadır.

---

## 2. Çözüm Mimarisi ve Uygulama Tasarımı
Sistem, doğrudan son kullanıcının cihazında çalışan etkileşimli bir uygulama arayüzü ile arka planda çalışan akıllı eşleştirme motorunun entegrasyonuna dayanır.

### 2.1. Sistem Bileşenleri
1. **Kullanıcı Arayüzü (Uygulama Katmanı):**
   * **Bağışçı Modülü:** Kullanıcıların kayıt olduğu, kan grubunu, konum iznini, son bağış tarihini ve bildirim tercihlerini yönettiği etkileşimli ekranlar.
   * **Acil Talep Modülü:** Yetkili personelin veya onaylı kullanıcıların ihtiyaç duyulan kan grubunu, ünite sayısını, hastane konumunu ve aciliyet derecesini girebildiği talep oluşturma ekranı.
2. **Yapay Zeka ve Akıllı Eşleştirme Motoru:**
   * Gelen acil talep üzerine veri tabanındaki aktif bağışçıları filtreler ve çok kriterli bir puanlama (skorlama) modeli çalıştırır.
3. **Veri Tabanı ve Bildirim Servisi:**
   * Bağışçı profilleri, geçmiş bağış kayıtları ve aktif kan taleplerinin tutulduğu ilişkisel/NoSQL veri tabanı ile eşleşen kullanıcılara anında uyarı gönderen bildirim mekanizması.

---

## 3. Yapay Zeka ve Algoritmik Yaklaşım
Projenin temel fark yaratan bileşeni, yalnızca kan grubu eşleşmesi yapmak yerine **en yüksek bağış ihtimaline ve en kısa erişim süresine** sahip bağışçıları sıralayan akıllı öneri sistemidir:

* **Kan Grubu Uyumluluk Matrisi:** Tam eşleşmenin yanı sıra acil durumlarda tıbbi olarak geçerli genel verici/alıcı kurallarını otomatik hesaplar.
* **Coğrafi Yakınlık ve Erişim Skoru (Haversine / Konum Analizi):** Bağışçının anlık veya kayıtlı konumu ile hastane arasındaki mesafeyi hesaplayarak ulaşım süresine göre ağırlıklandırma yapar.
* **Bağışçı Uygunluk ve Güvenilirlik Skoru:**
  * Son bağış tarihinden itibaren geçmesi gereken yasal sürenin (örneğin tam kan için 90 gün) dolup dolmadığını kontrol eder.
  * Kullanıcının geçmiş bildirimlere yanıt verme hızı ve onay oranını analiz ederek acil durumda geri dönüş yapma olasılığı en yüksek kişileri üst sıraya taşır.

---

## 4. Uygulama Kullanım Senaryosu (İş Akışı)
1. **Kayıt ve Profil Oluşturma:** Bağışçı uygulamayı cihazına kurar, temel bilgilerini, kan grubunu ve konum bilgisini sisteme tanımlar.
2. **Acil Talep Girişi:** Hastane veya talep sahibi uygulama üzerinden acil kan çağrısı başlatır (Örn: *A Rh(-), 2 Ünite, Acil*).
3. **Akıllı Analiz ve Sıralama:** Arka plan algoritması uygunluk süresini doldurmuş, konumu hastaneye en yakın ve yanıt skoru yüksek bağışçıları saniyeler içinde listeler.
4. **Anlık Bildirim ve Onay:** Önceliklendirilen bağışçıların uygulama ekranına acil bildirim düşer. Bağışçı uygulama üzerinden tek dokunuşla **"Bağışa Gidiyorum"** onayı verir.
5. **Süreç Takibi:** Gerekli ünite sayısına ulaşıldığında sistem diğer bağışçılara gereksiz bildirim gitmesini otomatik olarak durdurur ve talep sahibine yol tarifi/bilgilendirme sunar.

---

## 5. Beklenen Çıktılar ve Toplumsal Etki
* **Hız ve Verimlilik:** Acil kan bulma süresinin saatlerden dakikalara indirilmesi.
* **Hedefli İletişim:** Tüm kullanıcılara toplu mesaj atmak yerine yalnızca uygun ve yakın bağışçılara ulaşarak bildirim yorgunluğunun önlenmesi.
* **Sürdürülebilir Bağış Kültürü:** Uygulama içi hatırlatıcılar ve bağış geçmişi takibi ile düzenli kan bağışçısı sayısının artırılması.
