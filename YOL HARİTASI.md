Bu yol haritası, **Yapay Zeka Destekli Akıllı Kan Bağışı Uygulaması** projesinin sıfırdan canlı ortama kadar olan tüm geliştirme sürecini kapsamaktadır. Bağlam şişmesini (context bloat) önlemek ve yapay zeka destekli geliştirmeyi modüler tutmak amacıyla **10 ayrı token dostu faz dosyasına (`faz-0.md` — `faz-9.md`)** bölünmüştür.

---

## 1. Teknoloji Yığını ve Kesin Sürümler

Projede kararlılık ve uyumluluk sağlamak amacıyla aşağıdaki teknoloji ve kütüphane sürümleri sabitlenmiştir:

| Katman | Teknoloji / Kütüphane | Kesin Sürüm | Kullanım Amacı |
| :--- | :--- | :--- | :--- |
| **Mobil / Uygulama Arayüzü** | Flutter (Dart) | `3.24.5` (`Dart 3.5.4`) | Cross-platform (Android / iOS / Masaüstü) uygulama geliştirme |
| **Durum Yönetimi (State)** | Riverpod (`flutter_riverpod`) | `2.6.1` | Reaktif ve öngörülebilir uygulama durum yönetimi |
| **Ağ İletişimi (HTTP)** | Dio | `5.7.0` | Interceptor destekli REST API istemcisi |
| **Harita ve Konum** | Geolocator / Flutter Map | `13.0.1` / `7.0.2` | GPS konum alma ve OpenStreetMap tabanlı canlı harita |
| **Backend API** | Python / FastAPI / Uvicorn | `3.11.9` / `0.115.0` / `0.32.0` | Yüksek performanslı asenkron RESTful servis mimarisi |
| **Veritabanı ve ORM** | MySQL / SQLAlchemy / Alembic | `8.0.39` / `2.0.35` / `1.13.3` | İlişkisel veri depolama, asenkron ORM ve şema migrasyonu |
| **Yapay Zeka & Veri Bilimi** | Scikit-learn / NumPy / Pandas | `1.5.2` / `1.26.4` / `2.2.3` | Çok kriterli bağışçı skorlama ve akıllı eşleştirme algoritması |
| **Güvenlik ve Yetkilendirme** | PyJWT / Passlib (`bcrypt`) | `2.9.0` / `1.7.4` | Access/Refresh JWT üretimi ve tuzlanmış parola şifreleme |
| **Anlık Bildirimler** | Firebase Messaging / Local Notif | `15.1.3` / `18.0.1` | Acil kan çağrıları için gerçek zamanlı push bildirimleri |

---

## 2. Zorunlu Geliştirme İlkeleri (AI Kural Standartları)

`.cursor/rules/proje-kurallari.mdc` (ve `.windsurfrules`) dosyasında tanımlanan ve her fazda uygulanması zorunlu olan 4 temel ilke:

1. **(i) Güvenlik (Security First):**
   * Parolalar asla düz metin tutulmaz; `bcrypt` ile hashlenir.
   * Kişisel sağlık verileri (kan grubu, hastalık geçmişi) ve anlık GPS koordinatları Rol Tabanlı Erişim Kontrolü (RBAC) ile korunur.
   * Tüm API uç noktalarında `Pydantic` ile katı veri doğrulaması (Input Validation) uygulanır ve gizli anahtarlar yalnızca `.env` dosyasında saklanır.
2. **(ii) Performans ve Hız (Performance & Speed):**
   * Backend tarafında tüm G/Ç (I/O) işlemleri `async/await` ile bloklamadan çalışır.
   * Acil kan aramalarında tüm veritabanını taramak yerine Haversine formülü ve Bounding-Box uzamsal filtrelemesi kullanılır.
   * Uygulama tarafında yerel önbellekleme (caching) ve sayfalama (pagination) uygulanır.
3. **(iii) Kullanıcı Deneyimi (UX):**
   * **3 Adım Kuralı:** Kan ihtiyacı olan kullanıcı veya kurum en fazla 3 dokunuş/tıklama ile acil çağrı başlatabilir.
   * Tıbbi bekleme süresi (erkeklerde 90 gün, kadınlarda 120 gün) dolmayan bağışçılara gereksiz bildirim gönderilmez.
   * Hata bildirimleri teknik kodlar yerine sade, yönlendirici Türkçe mesajlarla sunulur.
4. **(iv) Front-End Tasarım Kalitesi:**
   * Tıbbi güven ve aciliyet hissi veren erişilebilir renk paleti (`#D32F2F` Acil Kırmızı, `#1E293B` Koyu Lacivert, `#F8FAFC` Yumuşak Arka Plan) kullanılır.
   * Veri yükleme süreçlerinde `Skeleton Screen` (iskelet ekran) ve boş durumlar için bilgilendirici kartlar yer alır.
   * Farklı ekran boyutlarına tam uyumlu (Responsive) arayüz bileşenleri inşa edilir.

---

## 3. Token Dostu Faz Mimarisi ve Klasör Yapısı

Her bir faz, yapay zeka asistanında ayrı bir sohbet oturumunda çalıştırılmak üzere bağımsız `.md` dosyalarına ayrılmıştır:

```text
docs/roadmap/
├── ROADMAP.md       <-- (Bu ana yol haritası dosyası)
├── faz-0.md         <-- Ortam Kurulumu, Git Yapısı ve Mimari Hazırlık
├── faz-1.md         <-- MySQL Veritabanı Şeması ve Temel Backend Çekirdeği
├── faz-2.md         <-- Kimlik Doğrulama (JWT), RBAC ve Kullanıcı Profil API'leri
├── faz-3.md         <-- Kan Grubu Uyumluluk Matrisi ve Tıbbi Uygunluk Motoru
├── faz-4.md         <-- Konum Filtreleme ve Yapay Zeka Bağışçı Skorlama Algoritması
├── faz-5.md         <-- Acil Kan Talebi Yaşam Döngüsü ve Bildirim Servisi
├── faz-6.md         <-- Flutter Uygulama İskeleti, Tema Sistemi ve Auth Ekranları
├── faz-7.md         <-- Canlı Harita ve 3 Adımda Acil Kan Talebi Arayüzü
├── faz-8.md         <-- Bağışçı Paneli, Rozet Sistemi ve Bildirim Merkezi
└── faz-9.md         <-- Uçtan Uca (E2E) Testler, Optimizasyon ve Final Sürüm
