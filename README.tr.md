**Language / Dil / اللغة:** [English](README.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md)

---

# Âlâmenu — Çok Dilli QR Restoran Menüsü ve SaaS Platformu

![Platform](https://img.shields.io/badge/Platform-Flutter%20(Web%20%7C%20Android%20%7C%20iOS%20Planlandi)-02569B?logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Firebase%20%26%20Supabase-FFCA28?logo=firebase&logoColor=black)
![Languages](https://img.shields.io/badge/i18n-AR%20%7C%20EN%20%7C%20TR%20(RTL%2FLTR)-success)
![Repository](https://img.shields.io/badge/Kaynak%20Kod-Ozel%20%2F%20Sadece%20Tanitim-critical)

> **Not:** Âlâmenu, kaynak kodu **özel (private)** bir depoda tutulan ticari bir SaaS ürünüdür. Bu herkese açık depo; ürün özelliklerini, arayüz/deneyim (UI/UX) tasarımını, sistem mimarisini ve mühendislik kararlarını sergilemek amacıyla hazırlanmış bir **portföy tanıtım sayfasıdır**.

**Canlı Web Platformu:** [https://alamenu.web.app](https://alamenu.web.app)  
**Android Uygulaması:** Google Play yayınına hazırlanıyor (Google Play Billing entegrasyonu)  
**iOS Uygulaması (Apple):** Android yayınından hemen sonra App Store için planlanıyor

---

## Genel Bakış

**Âlâmenu**; tek bir **Flutter** kod tabanı üzerinden **Web**, **Android** ve **Apple iOS** platformlarını hedefleyen çok dilli, QR tabanlı dijital menü ve canlı restoran yönetimi SaaS platformudur. Kafeler, tek şubeli restoranlar ve çok şubeli zincirler (tek hesap altında 10 şubeye kadar) için tasarlanmıştır. Müşteriler masa QR kodunu okutarak menüyü inceleyebilir, sipariş verebilir ve hazırlık durumunu canlı takip edebilir; restoran ekipleri ise mutfak, kasa, masa rezervasyonları, personel yetkileri, şubeler ve abonelikleri tek bir arayüzden yönetebilir.

---

## Temel Özellikler

### Müşteri Deneyimi
- **Anında QR Menü:** Responsive Flutter Web yapısı sayesinde uygulama indirmeden hızlı erişim.
- **Tam Çoklu Dil Desteği:** **Arapça (RTL)**, **İngilizce (LTR)** ve **Türkçe (LTR)** arasında kesintisiz geçiş.
- **Canlı Sipariş Takibi ve Özel Notlar:** Gerçek zamanlı hazırlık durumu güncellemeleri, özel sipariş notları, indirim kampanyaları ve yıldızlı değerlendirme.

### Restoran ve Zincir Yönetimi
- **Aktif Siparişler Paneli:** Canlı siparişlerin, sonradan eklenen ürünlerin, hazırlık sayaçlarının, hesap taleplerinin, ödeme yöntemlerinin, faturaların ve sipariş arşivlemenin anlık takibi.
- **Masa ve Rezervasyon Yönetimi:** Masa düzeni kontrolü, karşılama/rezervasyon akışları ve küçük işletmeler için isteğe bağlı birleşik kasa-karşılama modu.
- **Menü ve Kategori Tasarımcısı:** Dinamik kategori yönetimi, ürün ekleme/düzenleme, indirim tanımlama ve anlık güncellemeler.
- **Birleşik Personel, Yetki ve Şube Yönetimi:** **Personel ve Ekran Yetkileri** (rol tabanlı erişim kontrolü — RBAC ve hızlı karşılama personeli hesabı oluşturma) ile **Şube Yönetimini** (hesap başına 10 bağımsız şubeye kadar) tek sekmeli alanda birleştiren çalışma ekranı.
- **Sadeleştirilmiş Hesap ve Üst Menü (UX):** Hesap bilgileri yönetimi, dil değiştirme, çıkış ve yetki kontrollü hesap silme işlemlerini tek bir menüde (`☰`) toplayarak çalışma alanını sade tutan yapı.
- **İşletme Analitiği:** Satış takibi, indirim özetleri ve müşteri geri bildirim görünümü.

---

## Sistem Mimarisi

```text
+-----------------------------------------------------------------------+
|                   Flutter İstemcisi (Tek Kod Tabanı)                  |
|   Web (alamenu.web.app)  |     Android App     |   iOS (Planlanan)    |
|     Polar.sh Ödeme       | Google Play Billing | Apple IAP (Planlanan)|
+------------+-------------+----------+----------+-----------+----------+
             |                        |                      |
             v                        v                      v
+--------------------------------+   +----------------------------------+
|       Firebase Servisleri      |   |     Supabase Edge Functions      |
|  - Hosting (Web Uygulaması)    |   |  - polar-webhook                 |
|  - Authentication              |   |  - verify-google-purchase        |
|  - Cloud Firestore             |   |  - google-play-webhook           |
|  - Security Rules              |   |  - Apple IAP doğrulama (sırada)  |
+--------------------------------+   +----------------------------------+
                ^                                      |
                |        Sunucu Taraflı Doğrulama      |
                +--------------------------------------+
            (Google Cloud Pub/Sub RTDN & Play Developer API)
```

---

## Teknoloji Yığını

| Katman | Teknolojiler |
| :--- | :--- |
| **Arayüz ve Çoklu Platform** | Flutter, Dart (Web, Android ve planlanan iOS), Responsive UI, RTL/LTR Yerelleştirme |
| **Backend ve Veritabanı** | Cloud Firestore, Firebase Auth, Firebase Hosting, Supabase Edge Functions (Deno/TypeScript) |
| **Ödeme ve Abonelikler** | Polar.sh (Web Merchant of Record), Google Play Billing (`in_app_purchase`, `in_app_purchase_android`), Apple In-App Purchase / StoreKit (iOS için planlanan) |
| **Bulut ve Bildirimler** | Google Cloud Service Accounts, Pub/Sub (Real-Time Developer Notifications — RTDN), Play Developer API |
| **Araçlar** | Git, GitHub, Android Studio, VS Code |

---

## Öne Çıkan Mühendislik Kararları

- **Platforma Göre Ayrılmış Faturalandırma Mimarisi:** Mağaza kurallarına uyum sağlamak amacıyla Web'de **Polar.sh**, Android'de **Google Play Billing** ve iOS için planlanan **Apple In-App Purchase (StoreKit)** birbirinden temiz şekilde ayrılmış; tüm platformlarda tek bir birleşik abonelik modeli korunmuştur.
- **Sunucu Taraflı Satın Alma Doğrulaması:** Satın alma belirteçlerine (purchase token) istemci tarafında güvenilmez. Supabase Edge Functions işlemleri doğrudan Google Play Developer API (`subscriptionsv2`) ile doğrular, onaylama (`acknowledge`) işlemini sunucuda yapar ve RTDN bildirimlerini idempotent olarak işler.
- **Çift Ödeme Önleme ve Arka Plan Senkronizasyonu:** Birleşik Firestore abonelik alanları platformlar arası mükerrer ödemeyi önlerken, uygulama seviyesindeki satın alma dinleyicisi arka planda geri yüklemeyi ve platforma uygun abonelik iptal yönlendirmelerini yönetir.
- **Firestore Güvenlik Sıkılaştırması:** Hassas abonelik alanlarına yazma yetkisi `firestore.rules` ile yalnızca sunucu tarafına kısıtlanmış, Hesap Bilgileri ekranı ise yalnızca düzenlenebilir profil alanlarında kapsamı sınırlandırılmış `update()` işlemleri kullanacak şekilde yapılandırılmıştır.
- **Çoklu Platform Derleme İzolasyonu:** Platforma özel faturalandırma import'ları ve yalnızca mobilde gösterilen tanıtım akışları `kIsWeb` ve hedef platform kontrolleriyle izole edilerek Web, Android ve gelecekteki iOS derlemelerinin sorunsuz çalışması sağlanmıştır.

---

## Yol Haritası

- [x] **Web Platformu Yayını:** Polar.sh abonelik altyapısıyla [alamenu.web.app](https://alamenu.web.app) adresinde yayında.
- [ ] **Android Yayını (Devam Ediyor):** Satıcı doğrulaması, Google Play Billing ve dahili test (Internal Testing) aşaması tamamlanıyor.
- [ ] **Apple iOS Yayını (Sırada):** Android yayınından hemen sonra aynı Flutter kod tabanı, Firestore yetkilendirme modeli ve sunucu taraflı doğrulama akışıyla App Store'a çıkılması planlanıyor.

---

## Ekran Görüntüleri

*(Tüm ekran görüntüleri gizli bilgi veya kişisel e-posta içermeyecek şekilde düzenlenmiştir.)*

| Aktif Siparişler Paneli | Personel, Yetki ve Şubeler | Menü Tasarımcısı | Abonelik Planları |
| :---: | :---: | :---: | :---: |
| ![Aktif Siparişler Paneli](assets/screenshots/tr/active-orders.jpeg) | ![Personel, Yetki ve Şubeler](assets/screenshots/tr/staff-and-branches.jpeg) | ![Menü Tasarımcısı](assets/screenshots/tr/menu-design.jpeg) | ![Abonelik Planları](assets/screenshots/tr/subscription-plans.jpeg) |

---

## Geliştirici

**Abdulrahman Faozi Abdo Saif**  
Flutter ve Çoklu Platform Geliştirici | Bartın, Türkiye  
GitHub: [https://github.com/abdoh20-m](https://github.com/abdoh20-m)  
Canlı Demo: [https://alamenu.web.app](https://alamenu.web.app)

---

## Lisans

Telif Hakkı © 2026 Abdulrahman Faozi Abdo Saif. **Tüm Hakları Saklıdır.**  
Bu depo yalnızca dokümantasyon ve görsel tanıtım içerir; markanın, arayüz varlıklarının veya ürün konseptinin açık izin olmadan kopyalanması, yeniden dağıtılması ya da ticari amaçla kullanılması yasaktır.
