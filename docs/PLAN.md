# Sosyal Paylaşım Paneli — Plan

## Amaç
Drive'daki hazır içerikleri Instagram, Facebook, TikTok ve YouTube'a
planlı olarak paylaşan, çok kullanıcılı web paneli.

## Kararlar
- Paylaşım: platform API'lerine doğrudan bağlantı.
- Drive düzeni: her gönderi bir klasör (medya + `metin.txt`).
- Giriş: e-posta + şifre.

## Mimari
- **Arayüz:** React + Vite. GitHub Pages üzerinde, GitHub Actions ile otomatik yayın.
- **Arka uç:** Supabase.
  - Auth: e-posta + şifre.
  - Postgres: kullanıcılar, bağlı hesaplar, gönderiler, plan.
  - Edge Functions: OAuth dönüşleri, Drive okuma, paylaşım.
  - pg_cron: her dakika zamanı gelen gönderileri paylaşır.
  - Vault: platform token'ları şifreli saklanır.
- Gizli anahtarlar sadece Supabase'de durur. Tarayıcıya hiç gitmez.

## Veri Modeli
- `profiles`: kullanıcı.
- `connected_accounts`: kullanıcının bağladığı hesaplar (platform, hesap adı, token ref).
- `drive_sources`: kullanıcının seçtiği Drive klasörleri.
- `posts`: Drive klasörü, metin, medya, hedef hesaplar, plan zamanı.
- `post_targets`: gönderi × hesap; durum (bekliyor, paylaşılıyor, paylaşıldı, hata), hata mesajı, platform linki.

Tüm tablolarda RLS: kullanıcı sadece kendi verisini görür.

## Kullanıcı Akışı
1. Kayıt ol / giriş yap.
2. Google bağla (Drive + YouTube).
3. Meta bağla (Instagram + Facebook).
4. TikTok bağla.
5. Drive ana klasörünü seç. Alt klasörler gönderi olarak listelenir.
6. Gönderi seç, hedef hesapları ve tarihi seç, planla.
7. Takvim ve liste görünümünde durumu izle.

## Platform Notları
- Instagram: Business/Creator hesap ve bağlı Facebook sayfası gerekir.
- Facebook: sayfa paylaşımı.
- TikTok: denetim onayı gelene kadar paylaşımlar gizli düşer.
- YouTube: günlük yükleme kotası var.

## Kullanıcının Yapması Gereken (kaçınılmaz)
Bunları sadece hesap sahibi yapabilir. Claude adım adım rehber hazırlar.
1. Google Cloud projesi + OAuth istemcisi (Drive, YouTube).
2. Meta geliştirici uygulaması (Instagram, Facebook).
3. TikTok geliştirici uygulaması.
4. Dış kullanıcılar için: her platformun uygulama incelemesi.

## Aşamalar
1. Supabase projesi, şema, RLS, giriş. Arayüz iskeleti, Pages yayını.
2. Google bağlantısı, Drive klasör okuma, gönderi oluşturma.
3. Planlama, pg_cron, YouTube paylaşımı.
4. Instagram + Facebook paylaşımı.
5. TikTok paylaşımı.
6. Takvim görünümü, hata bildirimleri, son rötuşlar.
