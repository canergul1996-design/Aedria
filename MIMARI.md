# AEDRIA — Sistem Mimarisi ve Güvenlik Yol Haritası

> Bu belge projenin **baki referansıdır**. Her yeni sayfa, özellik veya faz bu belgeye göre inşa edilir.
> Son güncelleme: Temmuz 2026

---

## 1. Hedef Mimari (Faz 3 sonu)

```
Kullanıcı (tarayıcı)
        │
        ▼
CDN / Edge (Netlify)          ← statik site, cache, rate limiting, güvenlik başlıkları
        │
        ▼
Serverless API fonksiyonları  ← doğrulama, sipariş mantığı, gizli anahtarlar
        │
   ┌────┴─────────┐
   ▼              ▼
Supabase        iyzico
(Auth, Postgres  (ödeme,
 + RLS, Storage)  webhook imzası)

İzleme katmanı (yatay): Sentry · Uptime izleme · Platform logları
```

**Katman mantığı:** Kullanıcı hiçbir zaman veritabanına veya iyzico'ya doğrudan
dokunmaz. Her istek önce edge katmanından (cache + rate limit), sonra serverless
fonksiyonlardan (doğrulama + iş mantığı) geçer. Gizli olan her şey yalnızca
fonksiyon katmanında ve sonrasında yaşar.

---

## 2. Faz Planı

### Faz 1 — MVP (mevcut durum)

**Durum:** Tamamen statik site. Backend yok, database yok, auth yok.
**Saldırı yüzeyi:** Neredeyse sıfır. En düşük riskli faz.

Yapılacaklar:
- [x] index.html, urunler.html, urun.html, cart.html, hikayemiz.html
- [ ] hakkimizda.html
- Sepet: `localStorage` (`aedria-cart` anahtarı)
- Hosting: GitHub Pages (`cgul147/Aedria`, `main` = production)

Bu fazın tek güvenlik görevi: **hiçbir gizli bilgiyi frontend koduna yazmamak.**

---

### Faz 2 — Ödeme ve içerik (iyzico, belgeler, blog)

**Dönüm noktası:** İlk kez sunucu tarafı kod gerekiyor.

**Altyapı kararları:**
- GitHub Pages → **Netlify** geçişi bu fazın başında yapılır
  (path routing + serverless functions + environment variables için).
- Backend = **Netlify Functions** (sunucu kiralamak yok, bakım yükü yok,
  ölçek otomatik).
- Sipariş kayıtları için **Supabase** bu fazda kurulur (Faz 3'ü öne çekmek
  yerine iki kez altyapı kurmamak için).

**Ödeme akışı:**
```
Tarayıcı ("Ödemeye Geç")
   → Netlify Function (fiyatı SUNUCUDA yeniden hesaplar)
      → iyzico API (anahtarlar sadece burada, env variable)
   ← ödeme sonucu
iyzico webhook → Netlify Function (imza doğrulanır) → sipariş DB'ye yazılır
   → teşekkür sayfası
```

**Bu fazın güvenlik kuralları:**
1. iyzico API anahtarları **yalnızca Netlify environment variables** içinde.
   Asla frontend'de, asla GitHub'a commit'lenen bir dosyada.
2. **Fiyat doğrulaması sunucuda.** Tarayyıcıdan gelen sepet toplamına asla
   güvenilmez; fonksiyon fiyatı kendi katalogundan yeniden hesaplar.
3. **Webhook imza doğrulaması zorunlu.** İmzasız/geçersiz imzalı bildirim
   reddedilir (sahte "ödeme başarılı" saldırısına karşı).
4. Ödeme endpoint'ine **rate limiting** (IP başına dakikada sınırlı deneme).
5. Form girdileri (ad, adres, e-posta) sunucuda **valide edilir** — uzunluk,
   format, beklenmeyen karakterler.

---

### Faz 3 — Kullanıcı hesapları, sipariş yönetimi, admin paneli

**Dönüm noktası:** Kişisel veri saklanmaya başlıyor. En yüksek sorumluluk fazı.

**Database:** Evet, kesinlikle gerekli. Karar: **Supabase**
(Postgres + Auth + Storage tek pakette, ücretsiz katman yeterli,
yönetim paneli kod bilmeyene uygun).

**Tablolar (başlangıç şeması):**
| Tablo | İçerik | Erişim kuralı (RLS) |
|---|---|---|
| `profiles` | kullanıcı profili, rol kolonu | kullanıcı sadece kendi satırı |
| `orders` | siparişler | kullanıcı kendi siparişleri; admin hepsi |
| `order_items` | sipariş kalemleri | üst siparişin kuralını izler |
| `products` | ürün kataloğu | herkese okuma; sadece admin yazma |

**Auth — en kritik başlık:**
1. **Kendi auth sistemini ASLA yazma.** Supabase Auth kullanılır.
   Şifre hash'leme, session yönetimi, brute-force koruması hazır gelir.
2. **RLS (Row Level Security) her tabloda açık.** API'de hata olsa bile
   bir kullanıcı başkasının verisini çekemez — koruma veritabanının kendisinde.
3. **Rol tabanlı yetki (RBAC):** "admin" bilgisi tarayıcıda değil, DB'deki
   rol kolonunda. Her admin işlemi sunucuda rolü kontrol eder.
4. **Admin hesabında MFA zorunlu.** Şifre çalınsa bile ikinci adım olmadan
   giriş yok.
5. Admin paneli ayrı alanda (`/admin`), her isteğinde rol kontrolü.
6. Kullanılmayan/test hesapları düzenli silinir. Varsayılan şifre yok.
7. Login endpoint'inde rate limiting (Supabase Auth'ta hazır).

**Sipariş yönetim tool'u:** Ayrı bir API entegrasyonuna gerek yok —
Supabase zaten otomatik API sağlar. Admin paneli bu API üzerinden
siparişleri listeler, durum günceller (hazırlanıyor → kargoda → teslim).

---

## 3. Yatay Konular (her fazda geçerli)

### Rate limiting
| Faz | Gereklilik |
|---|---|
| Faz 1 | Gerekmez (statik site) |
| Faz 2 | Ödeme endpoint'i + form gönderimlerine şart |
| Faz 3 | + login, kayıt, şifre sıfırlama endpoint'lerine şart |

Nereden: Netlify/Cloudflare edge katmanı + Supabase Auth yerleşik korumaları.
Sıfırdan yazılmaz.

### Caching & CDN & görseller
- GitHub Pages ve Netlify **zaten birer CDN** — statik dosyalar otomatik
  cache'lenir, bu iş büyük ölçüde hazır.
- Görseller: **WebP formatı** + `srcset` ile responsive boyutlar
  (mobile küçük, desktop'a büyük).
- Dosya adı kuralı: **tireli** (`aedria-logo.png`) — istisnasız.
- Ürün sayısı ciddi artarsa: Cloudflare Images değerlendirilir (şimdilik gerek yok).

### Error tracking, loglar, monitoring
| Araç | Ne yapar | Ne zaman kurulur |
|---|---|---|
| **Sentry** | JS hataları + fonksiyon çökmelerinde e-posta bildirimi, hata detayı (satır, tarayıcı, kullanıcı sayısı) | Faz 2 başında |
| **Better Stack / UptimeRobot** | Siteyi birkaç dakikada bir yoklar, erişilemezse anında bildirim | Faz 2 başında |
| **Netlify paneli** | Fonksiyon logları, deploy geçmişi | Netlify geçişiyle otomatik |
| **Supabase paneli** | DB sorguları, auth denemeleri, storage | Supabase kurulumuyla otomatik |

Model: her katmanın kendi paneli + kritik olaylarda otomatik bildirim.
Hepsi ücretsiz katmanla başlar.

### Güvenlik başlıkları (Netlify geçişinde eklenir)
`netlify.toml` üzerinden: `Content-Security-Policy`, `X-Frame-Options`,
`X-Content-Type-Options`, `Referrer-Policy`, `Strict-Transport-Security`.

---

## 4. Baki Altın Kurallar

1. **Gizli anahtarlar yalnızca sunucu tarafında** (environment variables) yaşar.
   Asla frontend'de, asla repo'da.
2. **Güvenlik-kritik sistemler sıfırdan yazılmaz** — auth, ödeme, şifreleme için
   kanıtlanmış servis kullanılır (Supabase Auth, iyzico).
3. **Tarayıcıdan gelen hiçbir veriye güvenilmez** — fiyat, rol, kullanıcı ID…
   doğrulama her zaman sunucuda tekrarlanır.
4. **Veri koruması en derin katmanda kurulur** (RLS). Üst katmanlar ek savunmadır
   (defense in depth).
5. **Her yeni yüzeye rate limiting** — login, ödeme, form eklendikçe koruma da eklenir.
6. **Admin hesapları:** MFA zorunlu, güçlü tekil şifre, kullanılmayan hesap silinir.
7. **Bağımlılıklar güncel tutulur** — kütüphane eklendikçe güvenlik güncellemeleri izlenir.
8. **Yedekleme:** Supabase kurulduğu gün otomatik yedekleme doğrulanır;
   kod zaten GitHub'da versiyonlu.

---

## 5. Frontend'in Değişmez Teknik Kuralları

1. Navbar her sayfada `position: sticky; top: 0; z-index: 20+` — kaybolmaz.
2. `overflow-x: hidden` **asla `html` elementine uygulanmaz** (mobil Safari'de
   sticky'yi kırar) — gerekirse yalnızca `body`'ye.
3. Görsel dosya adları **tireli** konvansiyonda.
4. Sepet: yalnızca `localStorage` (`aedria-cart`) — `sessionStorage` yok.
5. Mobile-first; dokunmatik etkileşimler (`-webkit-tap-highlight-color`,
   `@media (hover: hover)`, `btn.blur()`) her yeni sayfada uygulanır.

---

## 6. Karar Günlüğü

| Tarih | Karar | Gerekçe |
|---|---|---|
| 2026-07 | Backend = Netlify Functions | Sunucu bakımı yok, Netlify geçişiyle uyumlu, anahtarlar env'de |
| 2026-07 | Database + Auth = Supabase | Postgres + Auth + Storage tek pakette, RLS, ücretsiz katman |
| 2026-07 | Error tracking = Sentry, uptime = Better Stack/UptimeRobot | Ücretsiz, otomatik bildirim, kurulumu basit |
| 2026-07 | Supabase kurulumu Faz 2'ye çekildi | Sipariş kaydı gerektiği için altyapıyı iki kez kurmamak |

> Yeni bir mimari karar alındığında bu tabloya satır eklenir.
